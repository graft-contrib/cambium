# cambium

[English](README.md) | 简体中文

面向 MoonBit 与 Graft 的按需增量计算库，支持字段级 early cutoff、durability 分级、cycle fixpoint、Accumulator、取消机制与 snapshot。

## Contents

- [Install](#install)
- [Packages](#packages)
- [Usage](#usage)
  - [Tracked Queries](#tracked-queries)
  - [Keyed Inputs](#keyed-inputs)
  - [Accumulators & Cycles](#accumulators--cycles)
  - [Snapshots](#snapshots)
- [Pure MoonBit](#pure-moonbit)

## Install

```bash
moon add graft-contrib/cambium
```

在 `moon.pkg` 中导入 `graft-contrib/cambium` 会通过 `export_macros = "./plugin"` 自动导出 `cambium/plugin` 宏（`#@cambium.input`、`#@cambium.tracked`、`#@cambium.interned`、`#@cambium.accumulator`、`#@cambium.enum_key`）。如需自定义别名，可在 `graft.pkg` 中声明：

```text
uses {
  "graft-contrib/cambium/plugin" @cambium,
}
```

## Packages

| Package | Targets | 说明 |
|---|---|---|
| `graft-contrib/cambium` | all | 纯 MoonBit 核心（`mbt_compat = "strict"`）：`Runtime`、`Input`、`Memo`、`EntityTable`、`Interner`、`Accumulator`、`CancelToken`、`RuntimeSnapshot` |
| `cambium/plugin` | all | 编译期属性宏：`#@cambium.input`、`#@cambium.tracked`、`#@cambium.interned`、`#@cambium.accumulator`、`#@cambium.enum_key` |
| `cambium/query` | all | 隐式 `using (rt : @cambium.Runtime)` 辅助函数与 `Query` / `FixpointQuery` / `RecoverableQuery` trait |
| `cambium/row` | all | 行类型 `QueryDb`、结构化键（`StructKey` / `StructMemo`）与多参数 `MultiMemo` |

## Usage

### Tracked Queries

输入、tracked struct 与 memoized query 按需惰性挂载到任意 `@cambium.Runtime` 上，不需要集中式 database struct，也没有全局可变状态。

```gmbt
#@cambium.input(high="path")
struct SourceFile {
  path : String
  text : String
}

#@cambium.tracked(id="path")
struct ParsedDoc {
  path : String
  title : String
  body : String
}

#@cambium.tracked
fn parse_doc(
  file : SourceFileId,
) using (rt : @cambium.Runtime) -> ParsedDocId raise @cambium.CambiumError {
  let raw = file.text()
  let (title, body) = match raw.find("|") {
    Some(i) =>
      (
        raw.clamped_view(start=0, end=i).to_owned(),
        raw.clamped_view(start=i + 1, end=raw.length()).to_owned(),
      )
    None => (raw, "")
  }
  ParsedDoc::new(path=file.path(), title~, body~)
}

#@cambium.tracked
fn doc_title(
  file : SourceFileId,
) using (rt : @cambium.Runtime) -> String raise @cambium.CambiumError {
  parse_doc(file).title()
}

#@cambium.tracked
fn doc_body_len(
  file : SourceFileId,
) using (rt : @cambium.Runtime) -> Int32 raise @cambium.CambiumError {
  parse_doc(file).body().length()
}
```

`#@cambium.tracked` struct 的每个字段各自存储在独立的 tracked slot 中：修改 `body` 只会重算 `doc_body_len`，`doc_title` 直接命中 early cutoff，不会重新执行：

```gmbt
given rt : @cambium.Runtime = @cambium.Runtime::new()

let file = SourceFile::new(path="intro.md", text="Hello|v1")
let title = doc_title(file)       // "Hello"
let len1 = doc_body_len(file)     // 2

let _ = file.set_text("Hello|version two")
let same = doc_title(file)        // "Hello"（命中 early cutoff，无需重算）
let len2 = doc_body_len(file)     // 11
```

### Keyed Inputs

当输入天然以业务 key（如文件路径）寻址、不需要分配 ID handle 时，使用 `key="<field>"`。按字段配置 durability（`high`、`medium`、`low`）后，稳定配置在高频源码改动时可直接跳过深层依赖校验。

```gmbt
#@cambium.input(key="path", high="config", low="source")
struct WorkspaceFiles {
  path : String
  config : String
  source : String
}

given _rt : @cambium.Runtime = @cambium.Runtime::new()

let _ = WorkspaceFiles::set_config("app.kdl", "strict=true")
let _ = WorkspaceFiles::set_source("app.kdl", "node 1")
let text = WorkspaceFiles::source_or("app.kdl", "")
```

### Accumulators & Cycles

- **`#@cambium.accumulator`**：在 query 执行过程中通过旁路推送诊断、警告或 trace，并沿依赖图传递收集。
- **`#@cambium.interned`**：在当前 `Runtime` 内对值去重并映射为紧凑的 `InternId` handle。
- **`#@cambium.tracked(...)` 选项**：支持 `lru`、`no_cutoff`、`fixpoint`、`max_iterations` 与 `recover`，并自动生成 `peek_*`、`explain_*`、`evict_*` 与 `*_memo()` 辅助函数。

```gmbt
#derive(Eq, Debug)
#@cambium.accumulator
struct Diagnostic {
  path : String
  message : String
}

#derive(Eq, Hash, Debug)
#@cambium.interned
struct Symbol {
  module_path : String
  name : String
}

#@cambium.tracked(lru=256)
fn check_file(
  file : SourceFileId,
) using (rt : @cambium.Runtime) -> SymbolId raise @cambium.CambiumError {
  if file.text().is_empty() {
    Diagnostic::{ path: file.path(), message: "empty file" }.push()
  }
  Symbol::new(module_path=file.path(), name=doc_title(file))
}

// 收集 `check_file` 及其传递依赖推送的全部诊断：
let diags = Diagnostic::accumulated(check_file_memo(), file)
```

面对含环依赖图，可指定 `fixpoint`（最小不动点迭代）或 `recover`（自定义 cycle fallback）：

```gmbt
fn initial_rank(_node : String) -> Int32 { 0 }

#@cambium.tracked(fixpoint="initial_rank", max_iterations=32)
fn node_rank(
  node : String,
) using (rt : @cambium.Runtime) -> Int32 raise @cambium.CambiumError {
  ...
}
```

### Snapshots

可将依赖图与 revision 水位导出为纯数据 snapshot，或用持久化的 input entries 恢复一个新的 `Runtime`：

```gmbt
let snap = rt.export_snapshot()
let entries = src.export_entries()

let rt2 = @cambium.Runtime::new()
rt2.seed_revision(snap.revision)
let src2 : @cambium.Input[String, String] = rt2.new_input()
let _ = src2.restore_entries(entries)
```

## Pure MoonBit

根包 `graft-contrib/cambium` 启用了 `mbt_compat = "strict"`，可直接在标准 `.mbt` 中使用，零 Graft 依赖：

```mbt
let rt = @cambium.Runtime::new()
let src : @cambium.Input[String, String] = rt.new_input()
let trimmed = rt.new_memo(k => src.get_or(k, "").trim().to_owned())
let upper = rt.new_memo(k => trimmed.get(k).to_upper())

let _ = src.set("a", "  hi  ")
let first = upper.get("a")   // "HI"

let _ = src.set("a", "hi")
let second = upper.get("a")  // "HI"（trimmed 未变化，命中 early cutoff）
let cutoffs = rt.stats().early_cutoffs
```

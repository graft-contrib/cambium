# cambium

English | [简体中文](README.zh-CN.md)

Demand-driven incremental computation for MoonBit and Graft — with per-field early cutoff, durability tiers, cycle fixpoints, accumulators, cancellation, and snapshots.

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

Importing `graft-contrib/cambium` in `moon.pkg` automatically exports `cambium/plugin` macros (`#@cambium.input`, `#@cambium.tracked`, `#@cambium.interned`, `#@cambium.accumulator`, `#@cambium.enum_key`) via `export_macros = "./plugin"`. To bind a custom alias in `graft.pkg`:

```text
uses {
  "graft-contrib/cambium/plugin" @cambium,
}
```

## Packages

| Package | Targets | Contents |
|---|---|---|
| `graft-contrib/cambium` | all | Pure MoonBit core (`mbt_compat = "strict"`): `Runtime`, `Input`, `Memo`, `EntityTable`, `Interner`, `Accumulator`, `CancelToken`, `RuntimeSnapshot` |
| `cambium/plugin` | all | Compile-time macros: `#@cambium.input`, `#@cambium.tracked`, `#@cambium.interned`, `#@cambium.accumulator`, `#@cambium.enum_key` |
| `cambium/query` | all | Ambient `using (rt : @cambium.Runtime)` helpers and `Query` / `FixpointQuery` / `RecoverableQuery` traits |
| `cambium/row` | all | Row-typed `QueryDb`, structural keys (`StructKey` / `StructMemo`), and multi-argument `MultiMemo` |

## Usage

### Tracked Queries

Inputs, tracked entities, and memoized functions attach lazily to any `@cambium.Runtime` — no central database struct and zero global mutable state.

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

Each field of a `#@cambium.tracked` struct lives in its own tracked slot, so editing `body` recomputes `doc_body_len` while `doc_title` hits early cutoff without re-running:

```gmbt
given rt : @cambium.Runtime = @cambium.Runtime::new()

let file = SourceFile::new(path="intro.md", text="Hello|v1")
let title = doc_title(file)       // "Hello"
let len1 = doc_body_len(file)     // 2

let _ = file.set_text("Hello|version two")
let same = doc_title(file)        // "Hello" (early cutoff — unchanged)
let len2 = doc_body_len(file)     // 11
```

### Keyed Inputs

Use `key="<field>"` when inputs are addressed directly by a natural key (such as a file path) rather than an allocated handle. Per-field durability (`high`, `medium`, `low`) lets stable config skip deep dependency walks when volatile source files change.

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

- **`#@cambium.accumulator`**: side-channel values (diagnostics, warnings, traces) pushed during query execution and collected transitively across dependencies.
- **`#@cambium.interned`**: deduplicated values mapped to compact `InternId` handles per runtime.
- **`#@cambium.tracked(...)` options**: `lru`, `no_cutoff`, `fixpoint`, `max_iterations`, and `recover` — plus generated `peek_*`, `explain_*`, `evict_*`, and `*_memo()` helpers.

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

// Collect all diagnostics emitted by `check_file` and its transitive callees:
let diags = Diagnostic::accumulated(check_file_memo(), file)
```

For cyclic graphs, pass `fixpoint` (least-fixpoint iteration) or `recover` (custom cycle fallback):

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

Export the dependency graph and revision watermarks as pure data, or hydrate a fresh runtime from persisted input entries:

```gmbt
let snap = rt.export_snapshot()
let entries = src.export_entries()

let rt2 = @cambium.Runtime::new()
rt2.seed_revision(snap.revision)
let src2 : @cambium.Input[String, String] = rt2.new_input()
let _ = src2.restore_entries(entries)
```

## Pure MoonBit

The root `graft-contrib/cambium` package enforces `mbt_compat = "strict"` and works directly in standard `.mbt` with zero Graft dependency:

```mbt nocheck
let rt = @cambium.Runtime::new()
let src : @cambium.Input[String, String] = rt.new_input()
let trimmed = rt.new_memo(k => src.get_or(k, "").trim().to_owned())
let upper = rt.new_memo(k => trimmed.get(k).to_upper())

let _ = src.set("a", "  hi  ")
let first = upper.get("a")   // "HI"

let _ = src.set("a", "hi")
let second = upper.get("a")  // "HI" (trimmed unchanged -> early cutoff)
let cutoffs = rt.stats().early_cutoffs
```

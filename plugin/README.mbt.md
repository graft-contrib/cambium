# cambium/plugin

Compile-time macros for incremental inputs, tracked structs and functions, interning, accumulators, and enum keys on top of `graft-contrib/cambium`.

## Contents

- [Setup](#setup)
- [Macros](#macros)
- [Inputs](#inputs)
- [Tracked Queries](#tracked-queries)
- [Interning & Accumulators](#interning--accumulators)

## Setup

Importing `graft-contrib/cambium` automatically activates `cambium/plugin` via `export_macros = "./plugin"`. To register it explicitly with a custom alias in `graft.pkg`:

```text
uses {
  "graft-contrib/cambium/plugin" @cambium,
}
```

## Macros

| Attribute | Target | Generates |
|---|---|---|
| `#@cambium.input(...)` | `struct` | Auto-ID handle (`<Name>Id`) or static keyed tables (`key="<field>"`) with per-field durability |
| `#@cambium.tracked(...)` | `struct` | Tracked handle (`<Name>Id`) backed by one `EntityTable` per field for independent early cutoff |
| `#@cambium.tracked(...)` | `fn` | Signature-preserving memoized query body + `peek_*`, `explain_*`, `evict_*`, `*_memo()` |
| `#@cambium.interned` | `struct` | Deduplicated `<Name>Id` handle backed by a lazy per-`Runtime` `Interner` |
| `#@cambium.accumulator(...)` | `struct` / `enum` / `type` | `push`, `push_all`, `accumulated`, `accumulated_direct`, `accumulator()` |
| `#@cambium.enum_key` | `enum` | `key_tag()`, `key_variant_name()`, `key_digest()` |

## Inputs

Handle mode allocates compact `<Name>Id` handles; keyed mode (`key="<field>"`) exposes static lookup and mutation methods directly on the struct:

```gmbt
#@cambium.input(high="path")
struct SourceFile {
  path : String
  text : String
}

#@cambium.input(key="path", high="config", low="source")
struct WorkspaceInputs {
  path : String
  config : String
  source : String
}
```

## Tracked Queries

Tracked structs support explicit identity keys (`id="<field>"`) or automatic per-query sequence disambiguation when `id` is omitted (for dynamically created chunks/blocks inside a query):

```gmbt
#@cambium.tracked(id="path")
struct ParsedDoc {
  path : String
  title : String
  body : String
}

#@cambium.tracked(lru=128)
fn parse_doc(
  file : SourceFileId,
) using (rt : @cambium.Runtime) -> ParsedDocId raise @cambium.CambiumError {
  ...
}
```

`#@cambium.tracked` on `fn` preserves the exact declared signature (including any `using` binding name) and accepts `lru`, `no_cutoff`, `fixpoint`, `max_iterations`, and `recover`. Every tracked function also exposes inspection helpers:

```gmbt
let cached = peek_parse_doc(file)
let report = explain_parse_doc(file)
let _ = evict_parse_doc(file)
let memo = parse_doc_memo()
```

## Interning & Accumulators

```gmbt
#derive(Eq, Hash, Debug)
#@cambium.interned
struct Symbol {
  module_path : String
  name : String
}

#derive(Eq, Debug)
#@cambium.accumulator
struct Diagnostic {
  message : String
}

#@cambium.enum_key
enum Stage {
  Parse
  Resolve
  Emit
}
```

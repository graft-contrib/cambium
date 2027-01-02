# cambium/row

Row-typed incremental databases, structural memo keys, and multi-argument memos on top of `graft-contrib/cambium/query`.

## Multi-Argument & Structural Keys

Memoize multi-argument functions or record structs without manually deriving `Eq` or `Hash`:

```gmbt
struct SpanKey {
  file : String
  offset : Int32
}

given _rt : @cambium.Runtime = @cambium.Runtime::new()

let token_at = @row.memo_struct_key("token_at", (k : SpanKey) => {
  src.get_or(k.file, "").clamped_view(start=k.offset).to_owned()
})

let slice = @row.memo_fn("slice", (path : String, start : Int32, end : Int32) => {
  src.get_or(path, "").clamped_view(start~, end~).to_owned()
})
let slice_fn = @row.as_fn(slice)
```

## Row-Typed `QueryDb`

Project input tables directly from a schema struct and bundle them with query memos for bulk sweeping and telemetry:

```gmbt
pub(all) struct WorkspaceSchema {
  sources : (String, String)
  flags : (String, Bool)
}

let rt = @cambium.Runtime::new()
let inputs = @row.build_inputs_from_struct[WorkspaceSchema](rt)
let trimmed = rt.new_memo(name="trimmed", file => {
  inputs.sources.get_or(file, "").trim().to_owned()
})
let db = @row.QueryDb::new(rt, inputs, #(trimmed = trimmed))

let _ = db.inputs().sources.set("a.mbt", "  graft  ")
let out = db.queries().trimmed.get("a.mbt")
let _ = @row.sweep_all(db)
```

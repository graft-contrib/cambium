# cambium/query

Ambient `using (rt : @cambium.Runtime)` helpers and associated-type query traits for `graft-contrib/cambium`.

## Ambient Runtime Helpers

Thread `@cambium.Runtime` implicitly through helper functions with `given` / `using`:

```gmbt
given _rt : @cambium.Runtime = @cambium.Runtime::new()

let src : @cambium.Input[String, String] = @query.input("src")
let trimmed = @query.memo("trimmed", k => src.get_or(k, "").trim().to_owned())

let _ = src.set("a", "  graft  ")
let out = trimmed.get("a")  // "graft"
```

## Query Traits

Implement `InputSpec`, `Query`, `FixpointQuery`, or `RecoverableQuery` when you want reusable, trait-parameterized query registrations:

```gmbt
struct TrimQuery {
  src : @cambium.Input[String, String]
}

impl @query.Query for TrimQuery {
  type Key = String
  type Output = String
  fn query_name(_self) { "trimmed" }
  fn lru_capacity(_self) { 0 }
  fn compute_fn(self) {
    k => self.src.get_or(k, "").trim().to_owned()
  }
}

given _rt : @cambium.Runtime = @cambium.Runtime::new()
let trimmed = @query.register_query(TrimQuery::{ src })
```

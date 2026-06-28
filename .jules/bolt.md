## 2026-06-28 - Avoid In-Memory Eloquent Aggregations
**Learning:** Using `->get()->avg()` or similar collection methods loads all rows into memory, causing a performance bottleneck on large datasets.
**Action:** Prefer using database-level aggregations like `->avg()` or `->selectRaw('AVG(...)')` directly on the query builder.

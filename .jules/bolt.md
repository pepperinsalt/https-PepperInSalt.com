## 2026-06-15 - Database level aggregation vs In-memory
**Learning:** Avoid using Eloquent collection methods like `->get()->avg()` as they fetch all records into memory before processing. This can cause severe memory issues and performance degradation with large datasets.
**Action:** Always prefer database-level aggregations using `->selectRaw('AVG(...)')` or `->avg()` directly on the query builder.

## 2024-05-27 - [Avoid in-memory aggregations]
**Learning:** Using `->get()->avg()` loads all Eloquent models into memory, scaling O(n) memory usage for what should be an O(1) operation.
**Action:** Always prefer database-level aggregations (`selectRaw('AVG(...)')`) over collection methods for metrics.

## 2026-07-05 - Avoid In-Memory Eloquent Aggregations
**Learning:** Calling `->get()->avg()` loads all models into memory to perform the aggregation, which causes unnecessary memory consumption and performance bottlenecks.
**Action:** Use database-level aggregations directly on the query builder (e.g., `->avg()`), and when chaining multiple aggregations on the same query instance, use `(clone $query)` to prevent mutating the base query instance.

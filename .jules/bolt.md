
## 2024-07-08 - Use Database-level Aggregations
**Learning:** In-memory Eloquent collection aggregations (e.g., `->get()->avg()`) can cause high memory usage for large datasets.
**Action:** Avoid in-memory Eloquent collection aggregations; prefer database-level aggregations (e.g., `->avg()`). When performing multiple database-level aggregations on the same Laravel Eloquent query builder instance, use `(clone $query)` to avoid mutating the base query instance.

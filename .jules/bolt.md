
## 2024-07-07 - Database-Level vs In-Memory Aggregations
**Learning:** Performing `->get()->avg()` loads all records into memory, creating a significant bottleneck for large datasets. Performing multiple database-level aggregations on the same query builder instance mutates it.
**Action:** Always prefer database-level aggregations (e.g. `->avg()`) without `->get()`. Use `(clone $query)` when applying multiple aggregations to a base query builder to prevent query mutation.

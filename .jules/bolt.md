## 2026-07-04 - [In-memory collection aggregation]
**Learning:** Using `->get()->avg()` pulls all records into memory to calculate averages, which causes performance and memory bottlenecks on large datasets.
**Action:** Use database-level aggregations like `->avg()` on the query builder (and `clone` the query if doing multiple aggregations on the same base query) to reduce memory usage.

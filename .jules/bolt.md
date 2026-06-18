## 2025-02-28 - Optimize Database Aggregations
**Learning:** In-memory Eloquent collection aggregations (e.g., `->get()->avg()`) can cause significant memory and performance bottlenecks on large datasets since they load all records into application memory first. Database-level aggregations are substantially more efficient.
**Action:** Replace `->get()->avg()` with `->selectRaw('AVG(...)')` or similar database-level aggregation methods whenever calculating sums, averages, or counts on potential larger datasets.

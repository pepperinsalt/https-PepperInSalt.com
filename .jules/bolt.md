
## 2024-06-27 - Eloquent In-Memory Aggregations
**Learning:** Fetching collections with `->get()` and then calling aggregations like `->avg()` calculates the average in-memory, leading to large database payloads and higher memory usage.
**Action:** Always prefer database-level aggregations (e.g., `->selectRaw('AVG(steps)')`) directly on the query builder to let the database handle calculations efficiently and minimize database queries.

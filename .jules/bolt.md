## 2026-06-25 - Avoid in-memory Eloquent collection aggregations
**Learning:** Using `->get()->avg(...)` fetches all records into memory, which can cause significant memory bloat and slow down page load times, especially as the number of records grows. This is an O(N) operation on the application side.
**Action:** Always prefer database-level aggregations like `->selectRaw('AVG(...)')->first()` or `->avg(...)` directly on the query builder. This delegates the computation to the database, resulting in an O(1) memory footprint and faster response times.

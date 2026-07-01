## 2024-05-24 - Database Aggregation over In-Memory Collection
**Learning:** The HealthStatsWidget was loading all health records into memory with `->get()` and computing averages via collection methods (`->avg()`). This can cause severe memory exhaustion and slow load times on the backend.
**Action:** Always prefer database-level aggregations (e.g., `->selectRaw('AVG(steps)')` or builder `->avg('steps')`) instead of fetching entire collections when calculating sums or averages.

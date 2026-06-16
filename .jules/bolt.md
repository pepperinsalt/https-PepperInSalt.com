## 2024-03-01 - Avoid in-memory Eloquent aggregations
**Learning:** In Laravel, fetching an entire collection and running `->avg()` on it (e.g., `HealthRecord::where(...)->get()->avg('steps')`) loads every individual record into PHP memory. This becomes an O(N) memory bottleneck, particularly as data tables grow.
**Action:** Prefer using database-level aggregations (`->selectRaw('AVG(steps) as avg_steps')->first()` or `->avg('steps')` directly on the query builder) to let the database handle computation, which provides near O(1) PHP memory usage and is much faster.

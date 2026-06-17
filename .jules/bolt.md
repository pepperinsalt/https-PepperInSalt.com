## YYYY-MM-DD - [Title]
**Learning:** [Insight]
**Action:** [How to apply next time]

## 2025-06-17 - In-memory Eloquent Collection Aggregations vs Database Aggregations
**Learning:** Found a specific bottleneck where `HealthStatsWidget` was loading all health records from the last 7 days into an Eloquent collection just to calculate averages (`$weekAgo->avg('steps')`). On small datasets, this is negligible, but it scales linearly with O(N) memory and time as records grow. Using `->selectRaw('AVG(steps) as avg_steps, AVG(sleep_hours) as avg_sleep')->first()` drops execution time from ~1.48s to ~0.05s (on 100 iterations, basically ~96% faster) and prevents loading large result sets into PHP's memory.
**Action:** Always prefer database-level aggregations (`->selectRaw('AVG(...)')` or `->avg()`) over fetching a collection and chaining collection aggregation methods unless the collection is explicitly needed for other operations in the same context.

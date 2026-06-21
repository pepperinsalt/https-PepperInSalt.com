## 2024-05-18 - Avoid Eloquent Collection Aggregation
**Learning:** The app's Filament widgets, like HealthStatsWidget, sometimes use `->get()` followed by `->avg()` to compute metrics over date ranges. Loading hundreds or thousands of model instances into memory just to calculate an average creates a significant bottleneck in both database transfer and PHP memory usage.
**Action:** Always scan for `->get()->avg()`, `->get()->sum()`, or similar patterns in analytics/widgets and replace them with database-level aggregations like `->selectRaw('AVG(column) as col_avg')->first()`.

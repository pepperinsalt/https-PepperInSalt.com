## 2024-05-27 - [Avoid in-memory Eloquent collection aggregations]
**Learning:** Found an in-memory collection aggregation in `app/Filament/Widgets/HealthStatsWidget.php` where `->get()` was called before `->avg()`. This loads all records into memory before calculating the average, which is highly inefficient for large datasets.
**Action:** Replace `->get()->avg()` with direct database-level aggregations like `->avg()` to improve performance and reduce memory usage.

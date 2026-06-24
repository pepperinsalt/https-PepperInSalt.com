## 2023-10-24 - Database-Level vs In-Memory Aggregations in Filament Widgets
**Learning:** Some Filament widgets in this application load large datasets into memory using `->get()` and perform aggregations using Eloquent collections (e.g., `->avg()`). This leads to unnecessary memory consumption and performance degradation.
**Action:** Always prefer database-level aggregations such as `->selectRaw('AVG(...)')` or `->avg()` directly on the query builder rather than loading the entire collection into memory.

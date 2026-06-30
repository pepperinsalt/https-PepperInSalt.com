## 2025-02-27 - [Avoid Eloquent Collection Aggregations for Performance]
**Learning:** Found instances where large sets of Eloquent records were being loaded into memory simply to compute averages (`->get()->avg(...)`). This bypasses the power of the database and drastically increases PHP memory usage.
**Action:** Next time, directly perform calculations at the database level using `selectRaw('AVG(col) as avg_col')->first()` or `->avg()` on the query builder.

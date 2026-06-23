## 2026-06-23 - Eloquent Memory Optimization
**Learning:** Using `->get()->avg()` on an Eloquent query hydrates full model instances into memory before computing the average, which scales poorly.
**Action:** Always prefer database-level aggregations like `->avg()` or `->selectRaw('AVG(...)')` instead of loading records into PHP collections.

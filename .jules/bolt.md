## 2024-05-24 - Database-Level Aggregations in Widgets
**Learning:** Fetching records into memory to calculate averages (e.g., `->get()->avg()`) can cause unnecessary memory overhead, especially in dashboard widgets loaded frequently.
**Action:** Always prefer database-level aggregations (e.g., `->selectRaw('AVG(...)')` or `->avg()`) for aggregate statistics.


## 2025-02-23 - Database Aggregations vs In-Memory Collection Methods
**Learning:** Using Eloquent collection methods like `->get()->avg()` fetches all matching records into memory, which is highly inefficient for large datasets and can cause out-of-memory errors. The database engine is significantly faster at calculating aggregations.
**Action:** Always prefer database-level aggregations (e.g., `->selectRaw('AVG(...)')` or `->avg()`) over pulling full collections into memory for calculations.

## 2024-06-25 - In-memory vs Database Aggregation Bottleneck
**Learning:** Performing Eloquent collection aggregations (e.g., `->get()->avg()`) causes critical memory bottlenecks. It fetches all matched records into the application's RAM before calculating the average.
**Action:** Always prefer database-level aggregations (e.g., `->selectRaw('AVG(...) as avg')` or `->avg()`) which delegates the calculation to the database engine.

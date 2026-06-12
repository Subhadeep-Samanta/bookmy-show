**Q1. Redis Down**
---

Answer:

"Redis failure impacts throughput, not correctness. If Redis is unavailable, seat locking requests fail immediately with 503. PostgreSQL constraints and version checks remain the final protection against double booking."

**Q2. Replica Lag**
---

Answer:

"Availability counts may be stale. Actual booking always verifies seat status against the primary database before confirmation."

**Q3. Seat Abuse**
---

Answer:

"Per-user Redis counters limit active holds to 8 seats and hold TTL drops to 3 minutes during active sales."

**Q4. SQS Failure**
---

Answer:

"CloudWatch detects queue publish failures. After 60 seconds the system enters degraded synchronous mode until SQS recovers."

**Q5. Budget**
---

Answer:

"The $2,000 budget covers steady state. Coldplay-sale spikes are event-specific costs and represent less than 1% of ticketing revenue."
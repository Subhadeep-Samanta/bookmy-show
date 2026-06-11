# Concurrency Strategy

## Option A — PostgreSQL SELECT FOR UPDATE

### Transaction

```sql
BEGIN;

SELECT *
FROM seats
WHERE id IN (...)
AND status='available'
FOR UPDATE;

UPDATE seats
SET status='held',
    held_until = NOW() + INTERVAL '10 minutes',
    held_by = :user_id,
    version = version + 1
WHERE id IN (...);

COMMIT;
```

### Why It Works

FOR UPDATE acquires row-level locks.

Only one transaction can hold the lock for a seat at a time.

Any competing transaction waits or fails.

Double-booking becomes impossible.

---

## Capacity Analysis

Formula:

Connections Held =
(% payment RPS × payment time)
+
(% normal RPS × query time)

Given:

- max_connections = 500
- payment traffic = 20%
- payment duration = 0.8s
- normal traffic = 80%
- query duration = 0.02s

Connections used per RPS:

= (0.2 × 0.8)
+ (0.8 × 0.02)

= 0.176

Pool Exhaustion:

500 / 0.176

= 2,840 RPS

Beyond ~2.8k RPS the pool saturates.

---

## Deadlock Risk

Example:

User A locks Seat 1 then Seat 2.

User B locks Seat 2 then Seat 1.

Deadlock occurs.

Mitigation:

Always sort seat IDs ascending before locking.

Every transaction acquires locks in identical order.

---

# Option B — Redis Distributed Lock

## Lock Key

seat_lock:{event_id}:{seat_id}

Example:

seat_lock:15:9201

---

## Lock Acquisition

```text
SET key bookingId NX PX 600000
```

TTL = 10 minutes.

---

## Release

Lua Script:

1. Verify lock owner
2. Delete key only if owner matches

Prevents accidental unlock.

---

## Failure Scenario

If Redis crashes after lock acquisition but before DB update:

Lock disappears.

Another user may obtain lock.

Redis alone cannot guarantee correctness.

Database constraints are still required.

---

# Chosen Strategy

## Hybrid

Redis Lock + PostgreSQL Constraint Enforcement

Flow:

1. Redis handles high-volume contention.
2. PostgreSQL remains source of truth.
3. booking_seats UNIQUE(seat_id) guarantees correctness.

### Why?

Expected launch traffic:

500,000 users

Database-only locking becomes bottleneck near ~2.8k RPS.

Redis can absorb massive lock traffic cheaply.

### Budget Impact

$2,000/month cannot support large Aurora clusters.

Redis + single RDS instance is significantly cheaper.

### Limitation

Hot seats can still create contention.

### When Would We Switch?

If traffic exceeds millions of lock attempts per minute and budget increases substantially, move to partitioned inventory services with dedicated seat allocation systems.
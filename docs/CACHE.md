# Cache Design

## Strategy

Pattern:

Cache Aside

Database remains source of truth.

Updates invalidate cache.

Reads repopulate cache.

---

# Event Details

Key:

event:{event_id}

Example:

event:123

TTL:

300 seconds

Reason:

Event metadata changes rarely.

Invalidation:

- event updated
- status changed
- event cancelled

---

# Seat Availability Counts

Key:

availability:{event_id}:{category}

Example:

availability:123:VIP

TTL:

30 seconds

Reason:

Frequently queried during ticket sales.

Must remain relatively fresh.

Invalidation Trigger:

Any seat status change:

available -> held
held -> booked
held -> available

Delete cache key immediately.

---

# Seat Map Layout

Key:

seatmap:{event_id}

TTL:

24 hours

Reason:

Seat geometry never changes after publication.

Invalidation:

Only if event seating plan changes.

---

# User Booking History

Key:

user_bookings:{user_id}

TTL:

60 seconds

Invalidation:

New booking created.

Booking status changes.

---

# What We Explicitly DO NOT Cache

## Individual Seat Status

Not cached.

Reason:

High write frequency.

Risk of stale reads.

Could display available seats that have already been booked.

Database remains source of truth.

---

# Invalidation Flow

When seat status changes:

1. Update PostgreSQL
2. Delete:

```text
availability:{event_id}:{category}
```

3. Next request misses cache
4. Query DB
5. Repopulate Redis

This avoids distributed cache consistency problems.
# Design Updates

## Update 1: Per User Seat Hold Limit

### Trigger

Panel Question:
Seat holding abuse.

### Change

Added Redis Counter:

user_hold_count:{user_id}

Limit:
8 seats

If exceeded:

429 Too Many Requests

### Why

Prevents users holding hundreds of seats.

### Cost

One Redis GET.

### Remaining Gap

Multiple fake accounts can still abuse system.

## Update 2: SQS Circuit Breaker

### Trigger

Panel Question:
SQS Outage

### Change

Added Circuit Breaker.

If SQS publish fails for 60 seconds:

API enters degraded mode.

Payments processed synchronously.

### Why

Avoid infinite pending bookings.

### Cost

Higher API latency during outage.

### Remaining Gap

Reduced throughput while degraded.

## Update 3: Dynamic Seat Hold TTL

### Trigger

Panel Question:
Peak sale abuse.

### Change

Normal Period:
10 minutes

Active Sale:
3 minutes

### Why

Releases abandoned inventory faster.

### Cost

Users have less checkout time.

### Remaining Gap

May frustrate slow users.
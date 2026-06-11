# Constraints

## Traffic

Expected:

500,000 users at sale opening.

Assume:

2 API requests/user/minute

Peak RPS:

(500,000 × 2) / 60

= 16,667 RPS

---

## Double Booking

Definition:

Two bookings successfully reserve the same seat.

Prevented using:

1. Redis distributed lock
2. PostgreSQL row lock
3. UNIQUE(seat_id) constraint in booking_seats

---

## Budget

Monthly Budget:

$2,000 AWS

Approximate Allocation:

- RDS PostgreSQL r6g.xlarge
- ElastiCache Redis cluster
- PgBouncer
- SQS
- Application EC2 fleet
- ALB

If budget drops to $500:

- Remove Redis replica
- Smaller RDS instance
- More aggressive caching
- Lower concurrency targets
# Async Payment Processing

## Why Async?

Synchronous payment processing keeps DB connections occupied.

Formula:

Connections Held =
(payment RPS × payment duration)

Example:

2000 payment RPS

Payment duration:

800ms

Connections:

2000 × 0.8

= 1600 connections

This exceeds pool capacity immediately.

Async processing prevents this.

---

# SQS Message Format

```json
{
  "bookingId": "uuid",
  "userId": "uuid",
  "eventId": 101,
  "seatIds": [1,2,3],
  "totalAmount": 15000,
  "paymentToken": "tok_xxx",
  "idempotencyKey": "booking_uuid"
}
```

## Fields

bookingId:
Primary booking reference.

userId:
Customer reference.

eventId:
Worker validation.

seatIds:
Inventory verification.

totalAmount:
Charge amount.

paymentToken:
Gateway authorization.

idempotencyKey:
Prevents duplicate charges.

---

# Worker Logic

## Success Path

1. Read SQS message.
2. Verify booking still pending.
3. Verify seats remain held.
4. Call payment gateway.
5. Receive success.
6. Update booking → confirmed.
7. Update seats → booked.
8. Insert booking_seats records.
9. Acknowledge SQS message.

---

## Failure Path

1. Read message.
2. Call gateway.
3. Gateway returns failure.
4. Mark booking failed.
5. Release seats.
6. Delete SQS message.

---

## Retry Path

1. Timeout occurs.
2. Worker throws exception.
3. Message becomes visible again.
4. Retry until max receive count.
5. Route to DLQ.

---

# Edge Cases

## Server crashes after SQS publish before API response

User may see error.

Booking still exists.

Client retries.

API returns booking status using idempotency key.

No duplicate booking created.

---

## Payment Timeout

Worker queries gateway transaction status.

If unknown:

Retry.

If confirmed:

Mark booking confirmed.

If failed:

Mark booking failed.

---

# SQS Configuration

## Visibility Timeout

120 seconds

Reason:

Payment gateway usually completes within 5–20 seconds.

120 seconds prevents duplicate processing.

---

## Max Receive Count

5

Reason:

Transient network failures often recover within a few retries.

After 5 attempts route to DLQ.

---

# Dead Letter Queue

Messages exceeding retry threshold move to DLQ.

Operations team investigates.

No message loss.
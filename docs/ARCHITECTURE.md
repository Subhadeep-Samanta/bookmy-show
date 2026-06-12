# ShowTime Full Architecture

## Architecture Diagram

```text
Mobile App / Browser
        │
        ▼
+-------------------+
|   CloudFront CDN  |
+-------------------+
Static Assets:
- JS/CSS
- Images
- Event Pages

Dynamic API Traffic
        │
        ▼
+-------------------------+
| Application LoadBalancer|
| SSL Termination         |
| Health Checks           |
+-------------------------+
        │
        ▼
+----------------------------------+
| Node.js API Cluster (4-20 nodes) |
+----------------------------------+
        │
        ├───────────────────────┐
        │                       │
        ▼                       ▼
+----------------+     +--------------------+
| Redis Cluster  |     | PostgreSQL Primary |
| Cache          |     | Source of Truth    |
| Seat Locks     |     +--------------------+
+----------------+              │
                                │
                                ▼
                      +-------------------+
                      | Read Replica #1   |
                      +-------------------+

                      +-------------------+
                      | Read Replica #2   |
                      +-------------------+

        │
        ▼
+----------------------+
|  SQS Payment Queue   |
+----------------------+
        │
        ▼
+----------------------+
| ECS Payment Workers  |
+----------------------+
        │
        ├──────────────► Razorpay
        │
        ▼
+----------------------+
| PostgreSQL Primary   |
+----------------------+
        │
        ▼
+----------------------+
| AWS SNS              |
+----------------------+
        │
        ├────► SES Email
        │
        └────► SMS
```

---

## Data Flow

### Browse Event

Client
→ CloudFront

Cache Hit:
CloudFront → User

Cache Miss:
CloudFront → API

API
→ Redis

Miss:
→ Read Replica

Response
→ Redis
→ User

---

### Seat Hold

User
→ API

API
→ Redis SETNX Lock

Success:
→ PostgreSQL Primary

Seat Status:
available → held

Response:
Hold Successful

---

### Payment

User
→ API

API
→ Create Booking(Pending)

API
→ Publish SQS Message

API Response:
202 Accepted

---

### Worker

Worker
→ SQS

Worker
→ Razorpay

Success:
Booking → Confirmed
Seat → Booked

Failure:
Booking → Failed
Seat → Available

Worker
→ SNS

SNS
→ Email
SNS
→ SMS
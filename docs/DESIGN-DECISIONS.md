# Design Decisions

## Decision: Hybrid Locking Strategy

### Context

500,000 users expected at launch.

Zero double-booking requirement.

### Options Considered

#### Option A

PostgreSQL SELECT FOR UPDATE

Pros:
- Simple
- Strong consistency

Cons:
- Pool exhaustion around 2.8k RPS

---

#### Option B

Redis Only

Pros:
- High throughput

Cons:
- Redis failure risk

---

#### Option C (Chosen)

Redis Lock + PostgreSQL Constraints

Pros:
- High throughput
- Strong correctness

Chosen because it satisfies scale and correctness simultaneously.

### Tradeoffs Accepted

Redis outage reduces booking throughput.

### Revision Trigger

Traffic exceeds 50k RPS.

## Decision: Cache Aside Pattern

### Context

Heavy read traffic.

### Options Considered

#### Write Through

Updates cache and DB simultaneously.

Rejected:
Complex consistency management.

#### Cache Aside (Chosen)

Invalidate on write.

Rebuild on next read.

### Why Chosen

Simple and reliable.

### Tradeoffs

Temporary cache miss spikes.

### Revision Trigger

Cache miss ratio >20%.

## Decision: Asynchronous Payments

### Context

Payment APIs take 500ms-2s.

### Options Considered

#### Synchronous

Rejected.

Blocks DB resources.

#### Async SQS Queue (Chosen)

API remains responsive.

### Why Chosen

Prevents connection pool exhaustion.

### Tradeoffs

Eventual consistency.

### Revision Trigger

Need real-time payment guarantees.
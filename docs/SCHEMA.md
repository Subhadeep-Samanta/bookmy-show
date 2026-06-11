# PostgreSQL Schema

## Extensions

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
```

---

## venues

```sql
CREATE TABLE venues (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    city VARCHAR(100) NOT NULL,
    capacity INTEGER NOT NULL CHECK (capacity > 0),
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_venues_city
ON venues(city);
```

---

## events

```sql
CREATE TABLE events (
    id BIGSERIAL PRIMARY KEY,
    venue_id BIGINT NOT NULL,
    name VARCHAR(255) NOT NULL,
    start_time TIMESTAMP NOT NULL,
    status VARCHAR(20) NOT NULL
        CHECK (status IN (
            'upcoming',
            'on_sale',
            'sold_out',
            'cancelled'
        )),
    total_seat_count INTEGER NOT NULL CHECK (total_seat_count > 0),
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_event_venue
        FOREIGN KEY (venue_id)
        REFERENCES venues(id)
        ON DELETE RESTRICT
);

CREATE INDEX idx_events_status
ON events(status);

CREATE INDEX idx_events_start_time
ON events(start_time);
```

---

## users

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL UNIQUE,
    phone VARCHAR(20) NOT NULL UNIQUE,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_email
ON users(email);
```

---

## seats

```sql
CREATE TABLE seats (
    id BIGSERIAL PRIMARY KEY,

    event_id BIGINT NOT NULL,

    section VARCHAR(50) NOT NULL,
    row_name VARCHAR(20) NOT NULL,
    seat_number INTEGER NOT NULL,

    category VARCHAR(20) NOT NULL
        CHECK (category IN (
            'VIP',
            'Premium',
            'General'
        )),

    price NUMERIC(10,2) NOT NULL
        CHECK (price > 0),

    status VARCHAR(20) NOT NULL
        CHECK (status IN (
            'available',
            'held',
            'booked'
        )),

    held_until TIMESTAMP NULL,

    held_by UUID NULL,

    version INTEGER NOT NULL DEFAULT 1,

    created_at TIMESTAMP NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_seat_event
        FOREIGN KEY (event_id)
        REFERENCES events(id)
        ON DELETE CASCADE,

    CONSTRAINT fk_seat_holder
        FOREIGN KEY (held_by)
        REFERENCES users(id)
        ON DELETE SET NULL,

    CONSTRAINT uq_seat
        UNIQUE (
            event_id,
            section,
            row_name,
            seat_number
        )
);

CREATE INDEX idx_seats_event_status
ON seats(event_id, status);

CREATE INDEX idx_seats_event_category
ON seats(event_id, category);

CREATE INDEX idx_seats_held_until
ON seats(held_until);
```

---

## bookings

```sql
CREATE TABLE bookings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    user_id UUID NOT NULL,

    event_id BIGINT NOT NULL,

    status VARCHAR(20) NOT NULL
        CHECK (status IN (
            'pending',
            'confirmed',
            'failed',
            'refunded'
        )),

    total_amount NUMERIC(10,2) NOT NULL
        CHECK (total_amount > 0),

    payment_reference VARCHAR(255),

    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_booking_user
        FOREIGN KEY (user_id)
        REFERENCES users(id)
        ON DELETE RESTRICT,

    CONSTRAINT fk_booking_event
        FOREIGN KEY (event_id)
        REFERENCES events(id)
        ON DELETE RESTRICT
);

CREATE INDEX idx_bookings_user
ON bookings(user_id, created_at DESC);

CREATE INDEX idx_bookings_event
ON bookings(event_id);

CREATE INDEX idx_bookings_pending
ON bookings(created_at)
WHERE status IN ('pending');
```

---

## booking_seats

```sql
CREATE TABLE booking_seats (
    booking_id UUID NOT NULL,
    seat_id BIGINT NOT NULL,

    PRIMARY KEY (booking_id, seat_id),

    CONSTRAINT fk_bs_booking
        FOREIGN KEY (booking_id)
        REFERENCES bookings(id)
        ON DELETE CASCADE,

    CONSTRAINT fk_bs_seat
        FOREIGN KEY (seat_id)
        REFERENCES seats(id)
        ON DELETE RESTRICT,

    CONSTRAINT uq_booked_seat
        UNIQUE (seat_id)
);

CREATE INDEX idx_booking_seats_booking
ON booking_seats(booking_id);

CREATE INDEX idx_booking_seats_seat
ON booking_seats(seat_id);
```

---

# Design Decisions

## Why UUID for bookings.id?

Booking identifiers may be generated across multiple API servers and workers. UUIDs avoid sequence contention and prevent predictable order IDs.

## Why does seats have a version column?

The version column enables optimistic locking and conflict detection. Any update increments the version number. If another transaction modified the seat first, the update fails.

## Why held_until?

Application memory is not reliable during crashes or deployments. Persisting hold expiration in PostgreSQL allows automatic seat release even if application servers fail.

## Why partial index on bookings?

Most bookings become confirmed and are rarely queried. Operations teams mostly investigate unresolved bookings. The partial index remains small and highly selective.
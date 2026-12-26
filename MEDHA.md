# Medha — Engineering Overview (Mar 2026 – Nov 2026)

Medha was a **two-member bootstrapped startup** built for **ceremony discovery and booking** — connecting families with verified pandits while masking family contact details until confirmation. We closed Medha in November 2026 because customer acquisition cost was too high relative to revenue per booking.

As Co-founder and Engineer, I owned the **Go (`Chi`, `pgx`)** backend, **React / TypeScript** web and admin applications, and container deployment setup.

---

## Architecture & Booking Flow

Medha was built as a **modular monolith** so a small team could share a single PostgreSQL transaction across booking state changes without distributed-transaction overhead.

```mermaid
flowchart TD
    A["Family posts a ceremony"] --> B["Admin reviews the event"]
    B --> C["Find and shortlist eligible pandits"]
    C --> D["Masked leads and expressions of interest"]
    D --> E["Confirm lead in PostgreSQL (WithTx)"]
    E --> F["Match, fee status, event & conversation"]
    F --> G["Persist chat messages in PostgreSQL"]
    G --> H["Redis Pub/Sub to WebSocket hubs"]
```

### Package Layout

The public Go reference repository has **21 top-level `internal/` packages**:
- **17 product & support packages:** `admin`, `auth`, `city`, `event`, `festivallogos`, `interest`, `location`, `matching`, `messaging`, `notification`, `panchanga`, `push`, `social`, `storage`, `story`, `systempublisher`, `user`
- **4 shared packages:** `config`, `infra`, `platform`, `server`

### Geospatial Matching & Dispatch

- Uses **PostgreSQL/PostGIS** (`ST_DWithin` and `ST_Distance` on indexed geography) to shortlist candidates within 50 km or registered for the nearest active city, widening to 100 km when fewer than three candidates qualify.
- Scores candidates across distance (30%), ceremony expertise (25%), availability (15%), regional fit (10%), service radius (10%), and trust badge (10%), selecting up to five.
- **Dispatch boundary:** the event creation path in the public reference leaves automatic assignment disabled so an admin triggers dispatch explicitly.

### Transaction & Uniqueness Boundaries

- `WithTx` coordinates lead acceptance, fee status update, match creation, event update, and conversation creation inside a single PostgreSQL transaction.
- **Double-booking note:** the match table index in `migrations/00005_events_interests_matches.sql` enforces uniqueness on `(pandit_id, event_id)`, preventing duplicate provider-event pairs. Guaranteeing a single winner across *different* providers would require a conditional event status update (`WHERE status = 'open'`) combined with a partial unique index on active bookings per event.

### Real-Time Chat

- Messages are persisted in **PostgreSQL** and published via **Redis Pub/Sub** (`chat:{conversationID}`) to subscribed server instances, which forward frames to local WebSocket hubs using single-writer socket loops and bounded worker queues.
- **Delivery note:** Redis Pub/Sub provides live at-most-once fan-out. Reconnect backfill from persisted history and durable outbox delivery for side effects are separate concerns.

### Infrastructure

- Two-node Linux operations baseline documented in [`medha-platform-infra`](https://github.com/vi-nayKR/medha-platform-infra) using systemd, Docker, Nginx TLS termination, nftables firewalling, PostgreSQL, Redis, SeaweedFS, and daily backup routines.

---

## Public Reference Repositories & Key Files

- **[`vi-nayKR/medha-platform-api`](https://github.com/vi-nayKR/medha-platform-api)** — Modular Go reference:
  - [`internal/admin/assignment/engine.go`](https://github.com/vi-nayKR/medha-platform-api/blob/main/internal/admin/assignment/engine.go)
  - [`internal/infra/database/tx.go`](https://github.com/vi-nayKR/medha-platform-api/blob/main/internal/infra/database/tx.go)
  - [`internal/event/service/event_service.go`](https://github.com/vi-nayKR/medha-platform-api/blob/main/internal/event/service/event_service.go)
  - [`internal/platform/ws`](https://github.com/vi-nayKR/medha-platform-api/tree/main/internal/platform/ws)
  - [`migrations/00005_events_interests_matches.sql`](https://github.com/vi-nayKR/medha-platform-api/blob/main/migrations/00005_events_interests_matches.sql)
- **[`vi-nayKR/medha-platform-infra`](https://github.com/vi-nayKR/medha-platform-infra)** — Two-node Linux deployment baseline, systemd units, and runbooks.
- **[Medha Innovations GitHub Organization](https://github.com/medha-innovations)**

---

[← Back to Profile](README.md)

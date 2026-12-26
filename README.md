# Vinay K R

**Backend & Distributed Systems Engineer** — Go (Golang) · PostgreSQL · Redis · Node.js · TypeScript  
Bengaluru, India · **Immediate joiner** · [Portfolio](https://portfolio.vinaykr.workers.dev/) · [LinkedIn](https://linkedin.com/in/vi-naykr) · [Email](mailto:vinayravindranatha@gmail.com)

I build backend services for workflows where retries, concurrency, and failure matter. I have **~2 years 4 months** in salaried full-time roles, a **16-week internship**, and **~9 months** co-founding and building Medha (**3+ years** of hands-on engineering including internship and founder work).

I started at **Light & Wonder** building Go telemetry ingestion and C#/.NET Core APIs for casino operations. At **Liminal Custody** I worked on transaction screening, signing workflows, and multi-tenant access controls in Node.js and TypeScript. Most recently I co-founded **Medha** and built its Go booking, geospatial matching, and chat backend; we closed it in November 2026 because customer acquisition cost was too high relative to revenue per booking. I am looking for a long-term backend role in Bengaluru where I can own services through production.

---

### Tech Stack

- **Backend & Distributed Systems:** `Go (Chi, pgx, Goroutines, Channels, gRPC)` · `Node.js (Express.js)` · `TypeScript` · `C# / ASP.NET Core Web API` · `REST APIs` · `WebSockets` · `NATS JetStream`
- **Databases, Caching & Security:** `PostgreSQL (PostGIS, Row-Level Locking, ACID, Keyset Pagination)` · `SQL Server` · `Redis (Pub/Sub, Caching, Session Coordination)` · `Auth0 (JWT, Multi-Tenant RBAC, Step-Up Verification)` · `Azure Key Vault`
- **Cloud, CI/CD & Observability:** `Docker` · `Linux` · `GitHub Actions` · `GitLab CI/CD` · `Kubernetes (app-level)` · `AWS (S3, IAM, CloudWatch, ECS)` · `OpenTelemetry` · `Prometheus` · `Grafana`
- **Frontend (supporting experience):** `React` · `Angular (2+)` · `RxJS` · `JavaScript (ES6+)` · `HTML5` · `CSS3`

---

<table>
<tr>
<th width="55%" align="left">Experience</th>
<th width="45%" align="left">Featured Projects</th>
</tr>
<tr>
<td width="55%" valign="top">

#### **[Medha — Ceremony Discovery & Booking Platform](MEDHA.md)**
*Co-founder · 2-Member Bootstrapped Startup (Mar 2026 – Nov 2026)*  
Closed in Nov 2026 — customer acquisition cost was too high relative to revenue per booking. Built the Go (`Chi`, `pgx`) modular monolith (21 top-level `internal/` packages: 17 product/support + 4 shared), PostgreSQL/PostGIS matching, Redis Pub/Sub + WebSocket chat, and React/TypeScript web & admin apps.  
[Overview](MEDHA.md) · [medha-platform-api](https://github.com/vi-nayKR/medha-platform-api) · [medha-platform-infra](https://github.com/vi-nayKR/medha-platform-infra)

#### **Liminal Custody**
*Software Engineer (Nov 2025 – early Mar 2026 · ~4 months)*  
Node.js & TypeScript transaction controls, signing session workflows, Auth0 multi-tenant RBAC, `AsyncLocalStorage` tenant isolation, step-up verification, TRM Labs screening & firewall policy checks, Azure Key Vault, and Redis coordination.

#### **Light & Wonder**
*Senior Associate Software Engineer (last title) · Full-time (Aug 2023 – Jul 2025)*  
Go telemetry ingestion (`CONNEXUS`), C#/.NET Core APIs (`Engage`), two separate client rewrites (AngularJS → Angular and Angular → React), and an `iVIEW` RxJS WebSocket memory leak fix on constrained 2 GB terminals (restoring multi-day uptime).

*Software Engineering Intern (Mar 2023 – Jul 2023)* — 16-week internship converted to Associate Software Engineer.

</td>
<td width="45%" valign="top">

#### **[Distributed Payments & Ledger Engine](https://github.com/vi-nayKR/payments)**
*Personal Go project — Go, PostgreSQL, Redis, mTLS gRPC, NATS JetStream, Docker*  
6 services (`gateway`, `auth`, `transfer`, `wallet`, `notification`, `webhook`), double-entry ledger, transactional outbox, capture-retry recovery after lost replies (`TestSagaResumesAfterCrash`), and 5 reconciliation checks.  
[`saga.go`](https://github.com/vi-nayKR/payments/blob/main/internal/transfer/saga.go) · [`holds.go`](https://github.com/vi-nayKR/payments/blob/main/internal/wallet/holds.go) · [`reconcile.go`](https://github.com/vi-nayKR/payments/blob/main/internal/wallet/reconcile.go)

#### **[Medha Platform API](https://github.com/vi-nayKR/medha-platform-api)**
*Go (`Chi`, `pgx`), PostgreSQL/PostGIS, Redis Pub/Sub, WebSockets*  
Public Go reference for Medha's ceremony matching, booking workflow, and live chat. See [MEDHA.md](MEDHA.md) for the booking flow and design boundaries.

#### **[Market-Data Terminal & ML Research](https://github.com/vi-nayKR/Data-Visualization-Of-Time-Tradable-Assets-Using-ML)**
*IEEE NMITCON 2023 — Angular, Plotly, Python FastAPI*  
Historical asset visualisation and comparative ML forecasting workflows.

</td>
</tr>
</table>

---

### Selected System Flows

**Medha Booking & Chat Flow** (details and design boundaries in [MEDHA.md](MEDHA.md)):

```mermaid
flowchart LR
    A["Family posts ceremony"] --> B["Admin review & shortlist"]
    B --> C["Masked leads & interest"]
    C --> D["Confirm lead (PostgreSQL tx)"]
    D --> E["Match, fee status, event & chat"]
    E --> F["Redis Pub/Sub → WebSocket hubs"]
```

**Payments Lost-Capture-Reply Recovery** ([`vi-nayKR/payments`](https://github.com/vi-nayKR/payments)):

If `wallet` commits a capture and the gRPC reply is lost, `transfer` leaves the saga uncertain instead of releasing funds or opening a new transfer, then retries the same idempotent capture with the same hold ID and destination. See [`TestSagaResumesAfterCrash`](https://github.com/vi-nayKR/payments/blob/main/internal/transfer/saga_test.go) and [`internal/platform/outbox/relay.go`](https://github.com/vi-nayKR/payments/blob/main/internal/platform/outbox/relay.go).

---

### Education & Publication

- **B.E. in Computer Science & Engineering** — Siddaganga Institute of Technology (SIT), Tumakuru (2019 – 2023) · CGPA: **8.65 / 10**
- **Publication:** Co-author, *"Data Visualisation of Time Tradable Assets Using Machine Learning,"* **IEEE NMITCON 2023** ([DOI: 10.1109/NMITCON58196.2023.10275962](https://doi.org/10.1109/NMITCON58196.2023.10275962))

---

<details>
<summary>Visual Profile Card</summary>

<img src="assets/hud.svg?v=6" alt="Vinay K R — Backend & Distributed Systems Engineer" width="100%">

</details>

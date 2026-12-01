# Vinay K R

**Full Stack Engineer** — Go (Golang) · Node.js · C# / .NET · React · Angular · PostgreSQL · Redis · Kubernetes · AWS  
Bengaluru, India · [Portfolio](https://portfolio.vinaykr.workers.dev/) · [LinkedIn](https://linkedin.com/in/vi-naykr) · [Email](mailto:vinayravindranatha@gmail.com)

Full Stack Engineer with **3.5+ years** of experience building high-concurrency **Go (Golang)**, **Node.js**, and **.NET** backends, distributed systems, and enterprise **React** and **Angular (2+)** web applications across fintech, regulated gaming, and SaaS.

---

### Tech Stack

- **Frontend:** `React` · `Angular (2+)` · `TypeScript` · `JavaScript (ES6+)` · `RxJS` · `Reactive Forms` · `Route Guards & Interceptors` · `HTML5` · `CSS3`
- **Backend & Distributed Systems:** `Go (Chi, pgx, Goroutines, Channels, gRPC)` · `Node.js (Express.js)` · `C# / ASP.NET Core Web API` · `REST APIs` · `WebSockets` · `NATS JetStream` · `Microservices`
- **Databases, Caching & Security:** `PostgreSQL (PostGIS, Row-Level Locking, ACID, Keyset Pagination)` · `SQL Server (SSMS)` · `Redis (Pub/Sub, Caching, Session Locks, Nonce Protection)` · `Auth0 (JWT, Step-Up 2FA, Multi-Tenant RBAC)` · `Azure Key Vault`
- **Cloud, DevOps & Observability:** `AWS (S3, IAM, CloudWatch, ECS, ALB)` · `Docker` · `Kubernetes (k3s)` · `Argo CD (GitOps)` · `GitHub Actions` · `GitLab CI/CD` · `Kustomize` · `OpenTelemetry` · `Prometheus` · `Grafana` · `Linux`

---

<table>
<tr>
<th width="52%" align="left">Professional Experience</th>
<th width="48%" align="left">Projects</th>
</tr>
<tr>
<td width="52%" valign="top">

#### **Medha Innovations**
*Founding Full-Stack Engineer (Mar 2026 – Nov 2026) · Bengaluru, India*
* Architected a 21-domain Go modular monolith (`Chi`, `pgx`, ~49.5K LOC) and Angular / TypeScript interfaces across ~50 SQL migrations with domain interfaces, `slog` logging, RFC 7807 errors, and RS256 JWT RBAC.
* Built a context-propagated PostgreSQL transaction executor with row-level locking preventing double bookings, plus PostGIS (`GIST`) spatial discovery and keyset pagination sustaining `<300 ms` p95 REST latency.
* Engineered a scalable WebSocket chat gateway using Go goroutines, bounded worker pools, graceful shutdown, and Redis Pub/Sub fan-out across pods, paired with Angular Reactive Forms & RxJS streams.
* Automated multi-environment CI/CD & GitOps via GitHub Actions, Docker, Kustomize, and Argo CD on Kubernetes (`k3s`), Sealed Secrets, default-deny NetworkPolicies, and Traefik.

#### **Liminal Custody**
*Software Engineer - Full Stack (Nov 2025 – Mar 2026) · Bengaluru, India*
* Engineered distributed MPC threshold signing across Node.js (`liminal-node-api`), LiminalJs, and `@lmnl/cloudsigner` with Azure Key Vault (ECDSA EVM/BTC, EdDSA Solana/Stellar), using Redis TTL session locks and idempotent rounds to prevent stuck sessions or double-signing.
* Built a short-circuiting Firewall Policy Engine (Node.js + Angular) evaluating per-org/wallet rules (allow/blocklists, velocity limits, IP/time/geo rules, FATF Travel Rule, async TRM Labs risk screening with fallback timeouts) with Redis caching and an Angular policy module.
* Implemented layered multi-tenant Auth0 JWT middleware (`AsyncLocalStorage` context, composable RBAC & IP allowlist guards) with Redis nonce replay protection for step-up 2FA, plus Angular guards, interceptors, and RxJS `BehaviorSubject` org switching.

#### **Light & Wonder**
*Senior Associate Software Engineer (Mar 2023 – Jul 2025) · Bengaluru, India*  
*(Promoted from Associate Software Engineer & Full-Stack Intern)*
* Built high-throughput Go (Golang) telemetry-ingestion services and C# / .NET Core APIs for **CONNEXUS**, a real-time slot-machine tracking platform collecting status and usage events across casino floor hardware.
* Developed C# / ASP.NET Core Web APIs for **Engage**, a cross-platform player management application powering onboarding, profile management, and unified workflows across slot machines and table games.
* Led frontend modernization migrating legacy Angular applications to React for 2 enterprise clients, rebuilding modular reusable UI components, routing, state management, and REST API integrations.
* Diagnosed and resolved a critical Angular / RxJS WebSocket subscription memory leak causing slot-machine terminals to hang after ~1 hour of operation, restoring multi-day hardware uptime.

</td>
<td width="48%" valign="top">

#### **[Distributed Payments & Ledger Engine](https://github.com/vi-nayKR/payments)**
`Go` · `PostgreSQL` · `Redis` · `gRPC` · `NATS JetStream` · `Docker`  
Engineered a double-entry ledger microservice in Go using gRPC protobuf contracts, PostgreSQL row-locked ACID transactions, transactional outbox streaming over NATS JetStream, and Redis idempotency keys in Docker.  
*Repo:* [vi-nayKR/payments](https://github.com/vi-nayKR/payments)

#### **[Cloud-Native Kubernetes Resilience Suite](https://github.com/vi-nayKR/k8s-resilience)**
`Go` · `Kubernetes` · `Docker` · `Kustomize` · `Conftest/Rego` · `Bash`  
Built a cloud-native reliability suite in Go & Bash enforcing Conftest/Rego admission/manifest guardrails on Kustomize overlays, 99.5% SLO health probes, and 7 automated Kubernetes chaos/failure recovery playbooks.  
*Repo:* [vi-nayKR/k8s-resilience](https://github.com/vi-nayKR/k8s-resilience)

#### **[Medha Platform & Infrastructure](https://github.com/vi-nayKR/medha-platform-api)**
`Go` · `Angular` · `PostgreSQL/PostGIS` · `Redis` · `k3s` · `Argo CD`  
Public reference snapshot of the 21-domain Go modular monolith (`Chi`, `pgx`), ~50 SQL migrations, PostGIS spatial discovery, Redis Pub/Sub WebSocket gateway, and deployment baseline.  
*Repos:* [medha-platform-api](https://github.com/vi-nayKR/medha-platform-api) · [medha-platform-infra](https://github.com/vi-nayKR/medha-platform-infra)

#### **[Market-Data Terminal & ML Research](https://github.com/vi-nayKR/Data-Visualization-Of-Time-Tradable-Assets-Using-ML)**
`Angular` · `FastAPI` · `Plotly` · `ML`  
Interactive market-data terminal and comparative forecasting workflows linked to published IEEE NMITCON 2023 research.  
*Repo:* [Data-Visualization-Of-Time-Tradable-Assets-Using-ML](https://github.com/vi-nayKR/Data-Visualization-Of-Time-Tradable-Assets-Using-ML)

</td>
</tr>
</table>

---

### Education & Publication

- **B.E. in Computer Science & Engineering** — Siddaganga Institute of Technology (SIT), Tumakuru (2019 – 2023) · CGPA: **8.65 / 10.0**
- **Publication:** Co-author, *"Data Visualisation of Time Tradable Assets Using Machine Learning,"* **IEEE NMITCON, 2023** ([DOI: 10.1109/NMITCON58196.2023.10275962](https://doi.org/10.1109/NMITCON58196.2023.10275962))

---

<details>
<summary>Visual Profile Card</summary>

<img src="assets/hud.svg?v=5" alt="Vinay K R — Full Stack Engineer" width="100%">

</details>

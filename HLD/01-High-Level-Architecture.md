# ValueX High Level Design (HLD)

# Part 1 – Executive Summary, System Overview, High-Level Architecture & Technology Decisions

> **Update (2026-10-25, category taxonomy):** The marketplace now has a 3-level category taxonomy (39 L1, 157 L2, 907 L3) with category-specific metadata, covering physical goods and Real Estate (Real Estate has no cart, payment or delivery; its flow ends at price negotiation). Search is OpenSearch plus metadata. For MVP, photo search uses the Vision AI service (valuex-ai) to extract category and attributes and then OpenSearch; **image embeddings and pgvector are deferred** (mentions of pgvector below describe the later phase). Shiprocket is the shipping partner. See `Documents/Category_Taxonomy_Review_Drafts.md` and the stories US-006 and US-118 to US-122.

> **Revision 1.1 (2026-12-06), full HLD refresh.** All HLD parts were reconciled with the code built through Sprint 6 and the photo-search stories (US-039 to US-041), with the Sprint 1 to 6 and 13 LLDs, and with the approved observability design (new Part 8). Rules applied: the built code wins where it exists; the observability design wins over the older HLD text; payment gateway and escrow provider are not yet decided. Earlier dated "Update" banners are kept where they are still true and folded into the text where the section was rewritten. Product name: **ValueX** is the project, repository and package name; **JustQlic** is the app and business name shown to users.

**Document Version:** 1.1
**Product:** ValueX (user-facing brand: JustQlic)
**Company:** ValueQuo Solutions Pvt. Ltd.
**Architecture Version:** MVP + Scale Ready
**Date:** June 2026 (revised 2026-12-06)

**Reference Documents:**

* PRD v1.3
* User Stories v2.0 (plus OBS-US-001 and OBS-US-002)
* Sprint Plan v2.0
* User Flow Diagram v0.2
* Sprint LLDs (`Documents/LLD/`): Sprint 0 to 6, 13 and 14
* Category taxonomy design (`Documents/ValueX_Category_Taxonomy_MVP_Design.md`)
* Observability design source (`JustQlic_Observability_HLD_v2.2.md`), adopted as Part 8
* Coding Standards (`Documents/CODING_STANDARDS.md`)

---

# 1. Executive Summary

## 1.1 Purpose

ValueX is a pan-India AI-enabled recommerce marketplace platform that enables buyers and sellers to safely transact used goods through a secure and trusted ecosystem.

The platform combines:

* Aadhaar-backed identity verification
* AI-assisted listing creation
* AI-powered visual search
* Escrow-protected payments
* Integrated logistics
* Dispute management
* Fraud prevention
* Premium monetization plans

The objective is to provide Amazon-level transaction confidence while maintaining the simplicity of a C2C marketplace.

---

## 1.2 Scope

### In Scope

#### User Management

* Aadhaar verification
* Mobile OTP verification
* One user one account enforcement
* User profile management

#### Marketplace

* Listing creation
* Listing plans
* AI-assisted listing generation
* Search and discovery
* Visual search

#### Communication

* Chat
* Voice calls
* Video calls

#### Commerce

* Negotiation
* Buy Now
* Cart
* Checkout
* Escrow

#### Logistics

* Pickup scheduling
* Shipment tracking
* Reverse logistics

#### Payments

* Escrow
* Refunds
* Seller payouts

#### Trust & Safety

* Fraud detection
* Content moderation
* Restricted item detection
* Image authenticity validation

#### Support

* AI support bot
* Human support
* Ticket management

#### Premium Features

* Buyer subscriptions
* Seller listing plans
* AI visual search

---

### Out of Scope

#### Phase 1

* International marketplace
* Warehousing
* Inventory ownership
* Auction system
* BNPL
* Insurance products
* Real-time AI dispute resolution
* AR commerce experiences

---

## 1.3 Stakeholders

### Business Stakeholders

| Role                | Responsibility                    |
| ------------------- | --------------------------------- |
| Product Owner       | Product vision and prioritization |
| Founder             | Business strategy                 |
| Operations Team     | Marketplace operations            |
| Customer Support    | User assistance                   |
| Trust & Safety Team | Moderation and fraud control      |

---

### Technical Stakeholders

| Role               | Responsibility                |
| ------------------ | ----------------------------- |
| Solution Architect | Architecture governance       |
| Backend Team       | Spring Boot services          |
| Mobile Team        | Flutter application           |
| Web Team           | React applications            |
| AI Team            | Python AI services            |
| DevOps Team        | Infrastructure and deployment |
| QA Team            | Testing and quality assurance |

---

### End Users

#### Buyers

Need:

* Trustworthy sellers
* Delivery assurance
* Fraud protection
* Easy discovery

---

#### Sellers

Need:

* Easy listing creation
* Payment assurance
* Fraud protection
* Visibility management

---

#### Admins

Need:

* Moderation controls
* Analytics
* Fraud investigation tools
* Operational visibility

---

## 1.4 Success Criteria

### Business

* ≥ 90% successful transactions
* Fraud rate < 1%
* Dispute rate < 5%
* Buyer retention > 60%
* Premium conversion > 5%

---

### Technical

* API latency < 300ms
* Search latency < 1 second
* Photo search latency: p95 < 4 seconds from upload to first page, and p95 < 800 ms for chip edits, filters and paging (two-part target agreed in Sprint 13 LLD D10, because the Vision AI call alone takes 1 to 3 seconds)
* Availability > 99.9%

---

# 2. System Overview

## 2.1 High-Level Architecture

```mermaid
graph TB

Buyer[Buyer]
Seller[Seller]
Admin[Admin]

Buyer --> Mobile
Seller --> Mobile

Buyer --> Web
Seller --> Web

Admin --> AdminPortal

subgraph Client Layer

Mobile[Flutter Mobile App]
Web[React Web App]
AdminPortal[React Admin Portal]

end

Mobile --> Edge
Web --> Edge
AdminPortal --> Edge

subgraph Backend Platform - valuex-backend, one Spring Boot modular monolith

Edge[Backend edge: security filters, rate limits, versioned /api/v1]

Auth[auth + user]
Listing[listing + taxonomy]
Search[search + saved listings]
Media[media]
Communication[communication + realtime]
Negotiation[negotiation]
Cart[cart + checkout]
Order[order]
Payment[payment + escrow]
Shipping[shipping]
Notification[notification]
Plans[plans]
Planned[returns, dispute, rating, support, moderation, admin: planned]

end

Edge --> Auth
Edge --> Listing
Edge --> Search
Edge --> Media
Edge --> Communication
Edge --> Negotiation
Edge --> Cart
Edge --> Order
Edge --> Payment
Edge --> Shipping
Edge --> Notification
Edge --> Plans

subgraph AI Platform - valuex-ai, FastAPI

AIListing[Listing suggestion: model cascade]
AIPhoto[Photo analysis for buyer search]

end

Listing --> AIListing
Search --> AIPhoto

subgraph Data Layer

Postgres[(PostgreSQL)]
Redis[(Redis)]
OpenSearch[(OpenSearch)]
ObjectStorage[(Amazon S3 + CloudFront)]

end

subgraph External Services

Aadhaar[Aadhaar provider port: sandbox built]
Payments[Payment gateway and escrow provider: not decided]
Shiprocket[Shiprocket]
LiveKit[LiveKit]
MSG91[MSG91 OTP]
FCM[Firebase Cloud Messaging]
GoogleOAuth[Google Sign-In]
Vision[Vision model provider via valuex-ai]
WhatsApp[WhatsApp: planned]
Email[Email provider: planned]

end

subgraph Observability - Part 8

OTel[OpenTelemetry to CloudWatch, X-Ray]
PostHog[PostHog]
Crashlytics[Firebase Crashlytics]

end
```

Not in the MVP diagram: **pgvector** (image embeddings are deferred; photo search is Vision AI plus OpenSearch) and separate fraud-detection and moderation AI services (restricted-item checks are rule based inside the backend; the fraud, image-authenticity and support-bot AI are planned for Sprint 9 and 11).

---

# 2.2 System Context

ValueX consists of four major platforms:

### 1. Mobile Platform

Primary marketplace interface.

Technology:

* Flutter

Used by:

* Buyers
* Sellers

---

### 2. Web Platform

Secondary marketplace interface. **Not started**: `valuex-web` holds only a README.

Technology:

* React

Used by:

* Buyers
* Sellers

---

### 3. Admin Platform

Internal operations portal. **Not started.** It will also host the Support Console (Part 8 §14).

Technology:

* React

Used by:

* Moderators
* Support
* Operations
* Fraud Team

---

### 4. AI Platform

Independent AI service layer (`valuex-ai`, built).

Technology:

* Python, FastAPI

Used for (built):

* Listing suggestion (category, attributes, title, condition, price range) through a model cascade
* Buyer photo analysis for photo search

Planned: fraud scoring, image authenticity, support bot (Part 4).

---

## 2.4 Implementation Status (2026-12-06)

| Area | Status |
|---|---|
| Identity: mobile OTP (MSG91 widget), Google Sign-In, Aadhaar (sandbox provider), profile, sessions, account security | Built (Sprint 1). Apple Sign-In not built |
| Seller listings: taxonomy, AI-assisted creation, restricted-item checks, Trust & Safety review, plans (seller), media variants, edit, close, preview | Built (Sprint 2) |
| Discovery: OpenSearch search, filters, saved searches, saved listings, Home, voice search, seller listings and reviews | Built (Sprint 3) |
| Photo search (Vision AI + OpenSearch): analysis, ranking, filters, quota | Built (US-039, US-040, US-041); buyer entitlement uses a development stub until Sprint 12 |
| Communication: chat, block and report, WebSocket gateway, push, offers, counter-offers, price agreements, Buy Now, voice and video on LiveKit | Built (Sprint 4); calls are off until `CALLS_ENABLED` and LiveKit are configured |
| Cart, checkout, payment, escrow ledger, Pay at Pickup, order details and history, seller Incoming Orders | Built (Sprint 5 and 6) against a mock payment gateway; real gateway and escrow provider not decided |
| Shipping on Shiprocket: delivery options, booking, pickup scheduling, tracking, failed delivery, buyer receipt, auto-confirmation | Built (Sprint 6); the Shiprocket sandbox is not yet exercised; `mock` and `stub` providers are used until credentials are set |
| Payment release to seller (US-024), payout accounts (US-072, US-133), order cancellation, returns, disputes, ratings, fraud, admin tools, support, subscriptions, localization, compliance | Not built (Sprints 7 to 15); US-024 has a design branch |
| Observability (Part 8): OpenTelemetry, canonical logs, `valuex.` metrics, PostHog, Crashlytics, Support Console | Designed; built today only Micrometer/Prometheus, JSON logs and FCM push. Stories OBS-US-001, OBS-US-002 |
| `valuex-web` (React web and Admin) | Not started |
| `valuex-infra` (Terraform, deployment) | Docs only; CI runs in GitHub Actions per repository |

---

# 2.3 Core Business Domains

The platform is divided into the following business domains.

---

## Identity Domain

Responsible for:

* Aadhaar verification
* Mobile verification
* User lifecycle
* Account restrictions

---

## Marketplace Domain

Responsible for:

* Listings
* Categories
* Search
* Discovery
* Saved items

---

## Commerce Domain

Responsible for:

* Negotiation
* Orders
* Cart
* Checkout

---

## Financial Domain

Responsible for:

* Escrow
* Payments
* Refunds
* Payouts

---

## Logistics Domain

Responsible for:

* Pickup
* Delivery
* Reverse logistics

---

## Trust & Safety Domain

Responsible for:

* Moderation
* Fraud scoring
* Violations
* Investigations

---

## Support Domain

Responsible for:

* Tickets
* AI support
* Human support

---

## Subscription Domain

Responsible for:

* Buyer plans
* Seller plans
* Entitlements

---

# 3. Technology Stack

## 3.1 Frontend Technologies

| Layer                   | Technology | Status |
| ----------------------- | ---------- | ------ |
| Mobile App              | Flutter (>= 3.22, Dart >= 3.4) | Built, in active development |
| Mobile State Management | Riverpod 3 (with code generation) | Built |
| Mobile Navigation       | go_router 14 | Built |
| Mobile HTTP / realtime  | Dio 5; `web_socket_channel` for `/ws/v1` | Built |
| Mobile services         | Firebase Messaging (push), LiveKit client, Google Sign-In, MSG91 OTP widget SDK, speech-to-text, secure storage | Built |
| Web App                 | React, TypeScript | Not started |
| Admin Portal            | React, TypeScript | Not started |

---

## 3.2 Backend Technologies

| Layer             | Technology      |
| ----------------- | --------------- |
| Backend Framework | Spring Boot 4.2 (Maven) |
| Language          | Java 21         |
| API Style         | REST (`/api/v1`), WebSocket (`/ws/v1`), webhooks |
| Authentication    | JWT (jjwt) with single-use refresh tokens and session revocation |
| Persistence       | Spring Data JPA, Flyway migrations (V1 to V59 so far) |
| Resilience        | Resilience4j circuit breakers on AI calls |
| Documentation     | OpenAPI (springdoc) |
| Quality gates     | Checkstyle (Google style), JaCoCo, SonarQube, Testcontainers |

---

## 3.3 AI Technologies

| Layer           | Technology      |
| --------------- | --------------- |
| AI Services     | Python 3.11+    |
| Framework       | FastAPI, Pydantic v2, httpx |
| Listing AI      | Built: OpenAI-compatible vision model cascade (tiers, retries, shadow comparison) with taxonomy-driven output |
| Visual Search   | MVP: Vision AI (valuex-ai) + OpenSearch; embeddings + pgvector deferred |
| Fraud Detection | Planned (Sprint 9); rule engine first, ML later |
| Observability   | Part 8: OpenTelemetry, Langfuse behind a flag |

---

## 3.4 Data Technologies

| Layer            | Technology            |
| ---------------- | --------------------- |
| Primary Database | PostgreSQL 16         |
| Cache, rate limits, realtime fan-out, presence | Redis 7 |
| Search           | OpenSearch 2.x (indexed from a PostgreSQL outbox) |
| Vector Search    | pgvector: deferred, not in MVP |
| Object Storage   | Amazon S3 behind CloudFront, via the S3-compatible abstraction (decided 2026-12-07; the built adapter is still configured for Cloudflare R2 until US-135). RustFS S3-compatible store in local development |

---

## 3.5 Infrastructure

| Layer            | Technology     |
| ---------------- | -------------- |
| Containerization | Docker (backend Dockerfile and `docker-compose.yml` for local PostgreSQL, Redis, object storage, OpenSearch) |
| Cloud            | AWS, ECS with Fargate, defined in Terraform (decided 2026-12-07; not provisioned, Sprint 6A) |
| CI/CD            | GitHub Actions (backend and mobile CI built: build, test, Sonar scan, Docker image; deployment not yet built) |
| IaC              | Terraform (planned) |
| Telemetry        | OpenTelemetry / ADOT to CloudWatch, Application Signals and X-Ray |
| Product analytics and client diagnostics | PostHog, Firebase Crashlytics and Performance |
| AI observability | Langfuse (selective) |
| Load testing     | Grafana k6 |

Prometheus, Logstash encoder output and Grafana were the earlier monitoring stack. They are current state in code only (a Prometheus endpoint, a JSON log encoder, Prometheus metrics in valuex-ai) and are replaced by Part 8 through story OBS-US-002.

---

# 4. Architecture Style

## 4.1 Selected Architecture

### Modular Monolith + AI Services

For MVP:

```text
Spring Boot Modular Monolith
+
Independent Python AI Services
```

---

## Why Not Full Microservices?

At MVP stage:

* Team size is small
* Complexity already high
* Faster delivery needed
* Easier debugging

Full microservices would introduce:

* Service discovery
* Distributed tracing
* Distributed transactions
* Operational overhead

without immediate business value.

---

## Evolution Strategy

### Phase 1

```text
Flutter
React
Spring Boot Modular Monolith
Python AI Services
```

---

### Phase 2

Extract:

```text
Search Service
Notification Service
Payment Service
```

---

### Phase 3

Move toward:

```text
Event Driven Microservices
```

if scale requires.

---

# 5. Key Architecture Decisions

| Decision       | Chosen Option | Rationale                        |
| -------------- | ------------- | -------------------------------- |
| Mobile         | Flutter       | Single codebase, faster delivery |
| Web            | React         | Mature ecosystem                 |
| Backend        | Spring Boot   | Strong transactional support     |
| AI             | Python        | ML ecosystem                     |
| Database       | PostgreSQL    | ACID compliance                  |
| Search         | OpenSearch    | Marketplace search               |
| Vector Search  | Deferred (pgvector later if needed) | MVP photo search uses Vision AI + OpenSearch |
| Storage        | Amazon S3 + CloudFront | Active media, private evidence; the buyer's search photo is held in memory and never stored |
| Messaging      | Spring application events + transactional outbox for search indexing; Kafka or RabbitMQ only at scale | Async processing |
| Authentication | JWT (access 1 h, single-use refresh 7 d, session rows in PostgreSQL) | Stateless access, revocable sessions |
| Deployment     | AWS ECS with Fargate, Terraform | Dev, Staging and Prod (Sprint 6A) |
| Observability  | OpenTelemetry, CloudWatch, X-Ray, PostHog, Crashlytics, Langfuse, k6 | Part 8 (approved 2026-12-06) |
| Payment gateway and escrow provider | Not decided; port-and-adapter boundary built with a mock | Avoids vendor coupling |
| Shipping       | Shiprocket (partner-neutral port) | US-122 |
| Calls          | LiveKit, in-app only, nothing recorded | Sprint 4 LLD D4, D5, D24 |
| OTP            | MSG91 OTP Widget for SMS and email | Backend verifies the access token |
| Push           | Firebase Cloud Messaging | US-131 |

---

# 6. Major System Characteristics

## Reliability

Target:

```text
99.9% uptime
```

---

## Scalability

Target:

```text
10M+
users
```

---

## Security

Target:

```text
Zero Trust Architecture
```

Principles:

* Aadhaar verification
* JWT security
* Encryption at rest
* Encryption in transit

---

## Observability

Designed in Part 8 (built today: Micrometer metrics, JSON logs, audit table):

* Metrics (`valuex.*`, Micrometer to OpenTelemetry to CloudWatch)
* Canonical structured logs with a machine-queryable `event_name`
* Distributed traces (OpenTelemetry) with one correlation id from client to provider
* Product analytics and session replay (PostHog), crash reporting (Crashlytics)
* Audit trails kept in the application audit store, separate from logs
* A Support Console for correlated troubleshooting

---

## AI Readiness

Native support for:

* Visual search
* Fraud detection
* Listing assistance
* Recommendations

---

# Part 1 Deliverables Completed

✔ Executive Summary

✔ System Overview

✔ High-Level Architecture

✔ Technology Stack

✔ Architecture Style

✔ Key Architecture Decisions

Next Document:

**Part 2 – Backend Architecture, Service Decomposition, API Gateway, Event-Driven Design**

Document set: 01 High-Level Architecture, 02 Backend, 03 Data, 04 AI, 05 Frontend, 06 Security, Deployment and DevOps, 07 API, Integrations, Release and Risk, **08 Observability, Supportability and Support Console (new, 2026-12-06)**.

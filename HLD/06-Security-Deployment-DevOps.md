# ValueX High Level Design (HLD)

# Part 6 – Security Architecture, Deployment Architecture, DevOps, CI/CD, Monitoring & Disaster Recovery

> **Revision 1.1 (2026-12-06).** Security sections 1 to 11 are reconciled with the built code (JWT sessions, rate limiting, account states, screenshot protection; items not built are marked **Planned**). **Sections 21 to 25 (monitoring, metrics, tracing, logging, alerting) are replaced by the approved observability design in Part 8** (AWS CloudWatch, Application Signals, X-Ray, OpenTelemetry, PostHog, Firebase Crashlytics and Performance, Langfuse, k6); Prometheus, Grafana and the ELK stack are no longer the target. Infrastructure sections 12 to 20 describe what is built (Docker images, GitHub Actions CI) and the AWS target decided on 2026-12-07 (ECS with Fargate, Terraform, S3 and CloudFront; no Kubernetes). Deployment, Terraform and CD are not built; they are Sprint 6A.
>
> Earlier note (2026-10-25): deployment adds an OpenSearch cluster (hosting to be decided in US-120) and a Shiprocket integration whose credentials live in the secret manager, with the bearer token cached securely and never stored in plaintext tables (US-122). Addresses, phone numbers and the seller pincode are never indexed in OpenSearch. The buyer's photo sent to the Vision AI service is never stored (US-039); seller photos follow US-005.

**Document Version:** 1.1
**Product:** ValueX
**Cloud Strategy:** Cloud Native on AWS (ECS with Fargate)
**Infrastructure:** Docker (built); AWS ECS with Fargate and Terraform (Sprint 6A, not built)
**CI/CD:** GitHub Actions (CI built, CD not built)
**Observability:** Part 8 (OpenTelemetry, CloudWatch, X-Ray, PostHog, Crashlytics, k6)

---

# 1. Security Architecture Overview

ValueX handles:

* Aadhaar verification
* Buyer/Seller identities
* Escrow payments
* Bank account details
* UPI information
* Disputes
* Communication records
* AI-generated decisions

Therefore security is a core platform capability.

---

# 2. Security Principles

## Zero Trust Architecture

```text
Never Trust
Always Verify
Least Privilege
```

Every request must be:

* authenticated
* authorized
* audited

---

## Defense In Depth

Security layers:

```text
User
 ↓
Device Security
 ↓
Application Security
 ↓
API Security
 ↓
Network Security
 ↓
Infrastructure Security
 ↓
Data Security
```

---

# 3. Authentication Architecture

## Authentication Method

### Users

```text
Primary:
  Mobile OTP → JWT

Optional Convenience:
  Google Sign-In → (mobile verify on first use) → JWT
  Apple Sign-In  → (mobile verify on first use) → JWT
```

All methods produce the same JWT upon completion. Mobile number is always the account anchor — social login on first use must still collect and verify a mobile number via OTP.

**As built:** the mobile OTP is sent and verified by the **MSG91 OTP Widget** in the app; the backend verifies the access token the widget returns (one-time use, 15-minute marker in Redis) and never sees the OTP. Email verification uses the same widget. A `mock` provider (backend-generated OTP) is used in dev and CI. Google Sign-In validates the ID token on the server. **Apple Sign-In is not built.** Aadhaar verification runs behind a provider port (sandbox adapter built; no production provider chosen).

---

### Admin Users

```text
Password
+
MFA
+
JWT
```

**Planned** with the admin stories (Sprint 10); no admin login exists yet. Admin and support roles are described in section 4 and in Part 8 §14.3.

---

## JWT Strategy

### Access Token

```text
Validity: 1 Hour
```

---

### Refresh Token

```text
Validity: 7 Days, single use
```

Stored:

```text
PostgreSQL (user_sessions): only a hash of the current token, replaced at every refresh;
a session can be revoked at any time (US-104, US-105). Not in Redis.
```

---

## JWT Claims (as built)

```json
{
  "sub": "user uuid",
  "jti": "session id",
  "type": "access",
  "role": "USER",
  "aadhaarVerified": false,
  "authProvider": "MOBILE_OTP"
}
```

`authProvider` values: `MOBILE_OTP`, `GOOGLE` (`APPLE` when built). The account status and the buyer plan are **not** in the token: the server checks the account state on each request, and the plan comes from the entitlement lookup (Sprint 12). The first design's `status`, `subscription` and `BUYER` role claims were not adopted.

---

# 4. Authorization Architecture

## RBAC

### Roles

Built: ordinary users carry the role `USER` (buying and selling are not separate roles; both are available to an `ACTIVE` account). `ADMIN` and `SUPER_ADMIN` guard `/api/v1/admin/**`; `ADMIN` guards `/actuator/**`.

Defined for the admin stories (Planned):

```text
SUPPORT_AGENT         (tickets)
MODERATOR
ADMIN
SUPER_ADMIN
LOGISTICS_PARTNER
```

Added by the observability design (Part 8 §14.3, story OBS-US-001):

```text
SUPPORT_L1
SUPPORT_L2
ENGINEERING_SUPPORT
SUPPORT_ADMIN
```

The support roles grant read-only diagnostics through the Support Console; `ADMIN` and `SUPER_ADMIN` hold all support permissions; `SUPPORT_AGENT` and `MODERATOR` gain none. Authorization is always enforced on the server for every API.

---

## Example Permissions

### Buyer

```text
Search Listings
Create Orders
Create Returns
Create Disputes
```

---

### Seller

```text
Create Listings
Accept Offers
Receive Payments
```

---

### Moderator

```text
Review Listings
Review Users
Moderate Content
```

---

### Admin

```text
All Permissions
```

---

# 5. Account Status Enforcement

All APIs must validate account state.

| Status       | Login | Browse  | Buy | Sell |
| ------------ | ----- | ------- | --- | ---- |
| ACTIVE       | Yes   | Yes     | Yes | Yes  |
| UNDER_REVIEW | Yes   | Yes     | No  | No   |
| RESTRICTED   | Yes   | Limited | No  | No   |
| SUSPENDED    | No    | No      | No  | No   |
| BANNED       | No    | No      | No  | No   |

Other built states: the sign-up states `NEW`, `OTP_PENDING`, `EMAIL_VERIFICATION_PENDING`, `IDENTITY_VERIFICATION_PENDING`, `SIGNUP_PENDING` (only the sign-up steps) and `CLOSED` (nothing). A suspension lifts automatically after its period (`SuspendedAccountAutoLiftJob`).

---

# 6. Aadhaar Security

## Storage Rule

Never store:

```text
Raw Aadhaar Number
```

Store:

```text
Hashed Aadhaar Reference
```

Built:

```text
SHA-256 hash (64 hex characters) on users.aadhaar_hash, unique across all account states
```

The hash is a one-way value and is not additionally encrypted. Aadhaar numbers, images and raw verification payloads are never logged (Part 8 §18.3).

---

## Encryption

Sensitive fields to encrypt at rest with AES-256 (**Planned** with payout accounts, US-072):

```text
bank_account
upi_details
```

Refresh tokens are stored as hashes, not encrypted values. Provider secrets (MSG91, Shiprocket, FCM service account, LiveKit, AI gateway and internal API keys, JWT secret) come from environment variables or the secret manager and are never committed.

---

# 7. API Security

## TLS

All traffic:

```text
TLS 1.3
```

Mandatory.

---

## Rate Limiting

Built: limits are enforced in Redis per feature (`rate:{feature}:*`) and most limits are Admin-managed settings (`platform_settings`), not fixed constants. The first design's fixed numbers are replaced by the built ones where they exist.

### OTP

```text
Send: 3 per 10-minute window; verify: 5 attempts per 10-minute window (valuex.otp settings; also limits for email and for email or mobile change)
```

---

### Login, Search and other features

```text
Per-feature Admin-managed limits: search, suggestions, saved search, saved listing, offers, Buy Now, chat message, new chat, contact, call heartbeat, report, device token, WebSocket ticket
```


---

### Photo Search

```text
Plan controlled (daily quota reserved before the Vision call) plus a per-user rate limit
```

---

## Backend Edge Security

Responsibilities (Part 2 §6 lists the filter chains):

* JWT validation
* Rate limiting (Redis)
* Request size limits and input allow-lists
* Internal API key for service-to-service calls (`/internal/v1/**`), single-use tickets for WebSocket, provider signature or token checks for webhooks
* WAF integration and IP blocking: **Planned** (with the AWS edge)
* Request tracing and correlation: Part 8

---

# 8. Mobile Security

## Storage

Use:

```text
Flutter Secure Storage (built)
```

Store:

* JWT access token
* Refresh token (single use, rotated)
* Device identifier

---

## Security Controls

### Screen Protection (built)

Sensitive screens block screenshots and hide content in the app switcher (`screen_protector`, reference counted). Aadhaar screens use it today; payment, escrow and bank-detail screens will as they are built.

### SSL Pinning, Root Detection, Jailbreak Detection (Planned, US-109, Sprint 9)

Prevent MITM attacks and detect rooted Android devices and jailbroken iPhones. **Not built.**

### Store Compliance (built)

A static store-compliance check runs in the mobile CI.

### Session Controls (built)

Users can list their sessions and revoke the others (US-105); the access token is short lived and refresh tokens are single use.

---

# 9. Web Security

> Planned with `valuex-web` (not started). The backend already restricts CORS to the configured web and admin origins.

## Protection

### CSP

```text
Content Security Policy
```

---

### CSRF Protection

Admin portal:

```text
Mandatory
```

---

### Secure Cookies

```text
HttpOnly
Secure
SameSite
```

---

# 10. File Upload Security

## Allowed Formats

Images (built):

```text
jpg / jpeg
png
heic / heif
```

---

## Validation (built)

Validate:

* mime type
* extension
* content (decoded image, size limits, photo-count limits per section)

Uploads go to short-lived pre-signed URLs and are completed through the Media API; private evidence is never publicly readable; the listing photo copies (variants) strip metadata and never expose EXIF location. The buyer's photo-search image is size-capped while it is read and held in memory only.

---

## Virus Scanning (Planned)

All uploads are intended to pass through:

```text
ClamAV
```

or a cloud equivalent. **Not built.**

---

# 11. Fraud Protection Layer

> **Planned (Sprint 9).** No fraud scoring is built. Built controls that already limit abuse: Redis rate limits, one-account-per-Aadhaar, contact-attempt limits, block and report, rule-based restricted-item checks, Trust & Safety review before publication, and account states. The score bands below and in Part 4 §6.3 differ and are reconciled by the Sprint 9 stories.

## Fraud Signals

### Listing Fraud

Monitor:

```text
Duplicate Images
Restricted Items
Fake Pricing
```

---

### Buyer Fraud

Monitor:

```text
Spam Messaging
Mass Negotiations
Return Abuse
```

---

### Seller Fraud

Monitor:

```text
Frequent Cancellations
Wrong Item Reports
Disputes
```

---

## Fraud Score

Range:

```text
0 - 100
```

---

### Actions

| Score | Action    |
| ----- | --------- |
| <50   | No Action |
| 50-70 | Monitor   |
| 70-85 | Restrict  |
| >85   | Suspend   |

---

# 12. Infrastructure Architecture

> **Status:** built today are the Dockerfiles, `docker-compose.yml` for local development and GitHub Actions CI. The cloud layout below is the AWS target (ECS with Fargate, Terraform; decided 2026-12-07) and is not provisioned. It is built in Sprint 6A (US-134 to US-137). **The detailed design is the AWS Deployment Plan ([JustQlic_AWS_Deployment_Plan_v1.0.md](JustQlic_AWS_Deployment_Plan_v1.0.md)):** region `ap-south-1`; one AWS Organization with `nonprod` and `prod` accounts; DNS stays at Hostinger (`justqlic.com`); Amazon SES for notification email; Secrets Manager; lowest cost first, single-AZ at launch. Its open decisions (section 17 there, including the Prod budget) are not settled by this document.

## Cloud Layout (target)

```mermaid
graph TB

Users --> CDN[CloudFront: media]
Users --> Edge[AWS edge: load balancer, WAF]

Edge --> Runtime

subgraph Runtime[AWS ECS with Fargate]

Backend[valuex-backend: Spring Boot, scheduled jobs inside]
AI[valuex-ai: FastAPI]
Collector[ADOT collector]

end

Backend --> PostgreSQL[(PostgreSQL / RDS)]
Backend --> Redis[(Redis / ElastiCache)]
Backend --> OpenSearch[(OpenSearch)]
Backend --> Storage[(Amazon S3)]
Backend --> AI

Backend --> Collector
AI --> Collector
Collector --> CloudWatch
Collector --> XRay[X-Ray / Application Signals]
```

pgvector is not in the MVP layout. There are no separate worker deployments: the 35 scheduled methods (34 classes, counted 2026-12-09) run inside `valuex-backend` and no job lock library is used. Some jobs are written to be safe on several replicas (for example the cart and checkout expiry jobs use `SKIP LOCKED`); every job must be checked for multi-replica safety before the backend runs with more than one instance (US-137; Sprint 6A LLD section 4.4).

---

# 13. Environment Strategy

## Development

```text
dev
```

Purpose:

```text
Developer Testing (local docker-compose: PostgreSQL 16, Redis 7, RustFS S3-compatible store, OpenSearch 2.17)
```

---

## Staging

```text
staging
```

Purpose:

```text
Production Replica (not provisioned)
```

---

## Production

```text
prod
```

Purpose:

```text
Live Users (not provisioned)
```

Spring profiles `dev`, `staging` and `prod` exist. In `dev` and `test`, providers are mock or no-op adapters (payment, OTP, shipping, RTC, push); elsewhere real provider configuration is required, and an unset payment provider fails safely (`UnconfiguredPaymentGateway`). Dev-only endpoints (`/api/v1/dev/**`) exist only in the dev and test profiles (the payment simulation only with the mock gateway); Swagger UI is off in production. Environments are isolated in telemetry as well (Part 8 §21).

---

# 14. Infrastructure as Code

## Technology

```text
Terraform (decided; not built, US-134)
```

---

## Managed Resources (target)

```text
VPC
ECS cluster and Fargate services, ECR repositories
PostgreSQL (RDS)
Redis-compatible cache (ElastiCache, Valkey engine)
OpenSearch
S3 buckets, CORS, lifecycle rules and CloudFront distributions
Load Balancer, WAF (DNS records are added by hand at Hostinger)
CloudWatch log groups, dashboards, alarms, SNS topics
ADOT collector, IAM roles, CloudTrail
Secrets Manager
SES (notification email)
```

`valuex-infra` holds docs only today (for example `docs/calls.md` for LiveKit setup).

---

# 15. Docker Strategy

## Containers

### Backend (built)

```dockerfile
Spring Boot (Dockerfile in valuex-backend; image built in CI)
```

---

### AI (built)

```dockerfile
Python FastAPI (Dockerfile in valuex-ai)
```

---

### Web and Admin (Planned)

```dockerfile
React web app and React admin app, each its own container image (they run on servers; decided 2026-12-09, replaces static hosting)
```

The React framework and its server are not chosen yet. The deployment contract is `GET /healthz` on a configurable port (Sprint 6A LLD section 6).

---

### Workers

Not used: background jobs run inside the backend (section 12).

---

# 16. Deployment Topology (replaces "Kubernetes Strategy")

Fargate task counts for production at launch (proposed in the AWS Deployment Plan):

```text
valuex-backend: 1 task, autoscaling to 2
valuex-ai: 1 task, autoscaling to 2 (stateless)
web, admin: 1 task each, autoscaling to 2 (when the apps exist)
```

The backend stays at 1 task until every scheduled job is confirmed safe with more than one instance (US-137). Each task of the backend and AI service has an ADOT sidecar. CloudWatch log groups are `/justqlic/<env>/backend`, `/justqlic/<env>/ai`, `/justqlic/<env>/web` and `/justqlic/<env>/admin`. Prod tasks run in private subnets behind one NAT gateway; Dev and Staging tasks run in public subnets with locked-down security groups. Detail: [Sprint 6A LLD](../LLD/Sprint-6A-Deployment-Observability-LLD.md).

The first design listed Kubernetes deployments and a `valuex-workers` deployment; neither is adopted (ECS with Fargate, no separate workers).

---

# 17. CI/CD Architecture

## GitHub Repositories

```text
valuex-mobile
valuex-web
valuex-backend
valuex-ai
valuex-infra
Documents (HLD, LLD, stories, testing guides)
```

---

## Branch Strategy (as practised)

```text
main                    integration and release branch
feature/US-nnn-...      one branch per user story, rebased on main, merged by pull request
fix/*, chore/*, docs/*  smaller changes; docs/US-nnn-... for documentation of a story
```

A `develop` branch does not exist. Each story is built on its own branch, must pass build, tests, Checkstyle and SonarQube before it is pushed, and is merged by pull request. A develop-to-staging and main-to-production gate is decided together with deployment.

---

# 18. CI Pipeline (built)

## Trigger

```text
Pull Request and push to main
```

---

## Backend (`backend-ci.yml`)

```text
Checkout -> JDK 21 -> mvn clean verify (compile, unit and Testcontainers integration tests, Checkstyle, JaCoCo gate)
 -> SonarQube scan (when SONAR_TOKEN is set) -> upload JAR and coverage -> build Docker image (no push or deploy)
```

## Mobile (`mobile-ci.yml`)

```text
flutter analyze --fatal-infos -> generated-code check -> flutter test --coverage (coverage gate)
 -> store-compliance check -> Android and iOS debug builds (path filtered)
```

## AI (`ai-ci.yml`)

```text
Ruff lint, Ruff format check, pytest with coverage (floor 90%), coverage report upload
```

Dependabot is enabled for Maven, Flutter and GitHub Actions. Security scanning beyond Sonar and Dependabot, and a k6 performance step, are Planned (Part 8 §23).

---

# 19. CD Pipeline (Planned)

Built in US-136 (reusable workflows in `valuex-infra`, thin callers in each service repository; see Sprint 6A LLD section 8.3 and `US-136-Testing-Guide.md`): a merge to `main` builds the image once and deploys Dev automatically; Staging and Prod are reached by promoting the same image digest, and **both need approval** (GitHub Team environments). Terraform changes also need approval before apply in Dev, Staging and Prod. A deployment annotation is written to the monitoring system (Part 8 §26).

---

# 20. Quality Gates

## Backend

Build gate today: **65% line coverage of the bundle** (JaCoCo, framework classes excluded), plus Checkstyle (Google style) and SonarQube. The project standard for each story is more than 90% coverage of the story's code, all Checkstyle and SonarQube issues fixed before push, and an acceptance-criteria tally. The first design's 80% is superseded by these.

---

## Mobile

Build gate: **85% line coverage** of hand-written code (`tool/check_coverage.sh`), `flutter analyze --fatal-infos`.

---

## Web

Not started; intended minimum 70%.

---

## AI

Build gate: **90% coverage** (`fail_under = 90`), plus model validation for model or prompt changes.

---

# 21. Monitoring, Metrics, Tracing, Logging and Alerting

> **Replaced by Part 8 – Observability, Supportability, Telemetry Contract and Support Console (approved 2026-12-06).** Sections 21 to 25 of the first design (Prometheus, Grafana, the ELK stack, PagerDuty-first alerting, a simple request-id log) are no longer the target. Built today and kept until story OBS-US-002 moves it: Micrometer metrics with a Prometheus endpoint (`/actuator/prometheus`, ADMIN only), Logstash JSON logs in staging and prod, `prometheus_client` metrics in valuex-ai, and the `audit_logs` table.

| Concern | Design (Part 8) |
|---|---|
| Metrics and alarms | CloudWatch; Micrometer through OpenTelemetry; names `valuex.*`; low-cardinality dimensions only (§9.7, §9.8) |
| Service health and SLOs | CloudWatch Application Signals for `valuex-backend` and `valuex-ai` (§11.3, §16) |
| Distributed tracing | OpenTelemetry (ADOT) to X-Ray; W3C `traceparent`; manual business spans (§9.3) |
| Logs | Canonical JSON schema with `event_name`, `trace_id`, `correlation_id`, `journey_session_id`, `user_id`; CloudWatch Logs groups per deployable and environment (§11.2, §19) |
| Correlation | `x-correlation-id` generated or echoed on every request and returned in the response header and `metadata.requestId` (§7, §9.10) |
| Product analytics, funnels, replay | PostHog (§8) |
| Mobile crash and performance | Firebase Crashlytics and Performance (§8.1) |
| AI workflows | OpenTelemetry plus Langfuse behind a flag (§10) |
| Load testing | Grafana k6 with release gates (§23) |
| Alerting | CloudWatch alarms and SNS; P1, P2, P3 severities with alert context and runbook links; PagerDuty or Grafana IRM later (§16.2, §16.3) |
| Audit | Application audit store, separate from logs; CloudTrail for AWS (§19.2) |
| Support troubleshooting | Support Console in the React Admin portal with presence, sanitized timeline and deep links (§14) |

## Critical alerts (kept from the first design, now defined in Part 8 §16.2)

```text
Backend down                P1
Database failure            P1
Payment failure spike       P1 (checkout or payment unavailable) / P2 (provider failure spike)
Escrow failure              P1 / P2 by impact
```

## Business metrics to track (built counters and the Part 8 catalogue)

```text
Orders, checkouts, payments, GMV, fraud rate, returns, subscriptions
```

Many are built as counters today (`cart.*`, `checkout.*`, `payment.*`, `order.line_failed`, `search.latency`, `shipping.*`, `photo.search.*`) and are renamed with the `valuex.` prefix by OBS-US-002.

---

# 26. Disaster Recovery

Production targets (AWS Deployment Plan ([JustQlic_AWS_Deployment_Plan_v1.0.md](JustQlic_AWS_Deployment_Plan_v1.0.md))). Recovery from a regional outage is not in scope.

## RPO

Recovery Point Objective

```text
24 Hours
```

---

## RTO

Recovery Time Objective

```text
4 Hours
```

---

# 27. Backup Strategy

> A manual backup script exists for local use (`valuex-backend/scripts/backup_database.sh`). The schedule below is the production target and is not provisioned.

## PostgreSQL

### Full Backup

```text
Daily
```

---

### Before a Release

```text
Manual snapshot when the release has a migration; restore test each quarter
```

---

## Object Storage

### Protection

```text
Amazon S3 environment-isolated buckets (justqlic-{env}-*) with versioning and lifecycle rules; no cross-region copy
```

Object storage is private by default. Active listing derivatives are delivered through CloudFront using controlled, versioned variant URLs. Transaction, return, support, dispute, and photo-search input objects require authorization and short-lived signed access.

Infrastructure as code must manage S3 buckets, CloudFront distributions, access policies, CORS, lifecycle rules, custom media delivery domain, secret references, monitoring, and cache configuration for dev/staging/prod. No Flutter or React client receives permanent storage credentials.

---

# 28. High Availability

> Launch design from the AWS Deployment Plan ([JustQlic_AWS_Deployment_Plan_v1.0.md](JustQlic_AWS_Deployment_Plan_v1.0.md)): lowest cost first, Multi-AZ added later. Nothing is provisioned yet.

## Backend

```text
1 task, autoscaling to 2 (proposed)
```

---

## PostgreSQL

```text
Single-AZ instance, no read replica
```

---

## Redis

```text
Single node, no replica
```

---

# 29. Deployment Strategies

## Rolling Update

Default.

```text
No Downtime
```

---

## Blue/Green

Major releases.

---

## Canary

High risk releases.

```text
10%
25%
50%
100%
```

---

# 30. Incident Response

## Severity 1

Examples:

```text
Payment Failure
Data Loss
Production Down
```

Response:

```text
Immediate
```

---

## Severity 2

Examples:

```text
Search Failure
Notifications Failure
```

Response:

```text
Within 1 Hour
```

---

## Severity 3

Examples:

```text
Reporting Errors
Analytics Delays
```

Response:

```text
Within 24 Hours
```

---

# 31. Compliance Controls

## Aadhaar Compliance

* No raw Aadhaar storage
* Consent tracking
* Audit logs

---

## Payment Compliance

* PCI DSS
* Gateway tokenization

---

## Privacy Compliance

Supports:

```text
Data Export
Data Deletion
```

---

# 32. Security Audit Strategy

## Automated

Monthly:

```text
Dependency Scan
Container Scan
SAST
```

---

## Manual

Quarterly:

```text
Penetration Testing
```

---

# 33. Business Continuity

## Critical Services

Must survive:

```text
Single Node Failure
Single AZ Failure
```

---

## Graceful Degradation

If AI unavailable (built: circuit breaker on the AI calls):

```text
Manual Listing Entry
Keyword Search Only (photo search shows its unavailable message)
```

---

If Notification Service fails:

```text
Retry Queue
```

---

# 34. Part 6 Completed

Deliverables:

* Security Architecture
* Authentication & Authorization
* Aadhaar Security Controls
* Fraud Protection
* Infrastructure Architecture
* Docker Strategy and Deployment Topology (AWS ECS with Fargate)
* CI/CD Strategy
* Monitoring & Logging
* Distributed Tracing
* Disaster Recovery
* Backup Strategy
* Compliance Controls
* Incident Management

---

## Next Document

```text
Part 7 – API Catalog, External Integrations, Release Architecture, Rollout Strategy & Risk Analysis
```

Observability, supportability and the Support Console (replacing sections 21 to 25 above) are in **Part 8**.

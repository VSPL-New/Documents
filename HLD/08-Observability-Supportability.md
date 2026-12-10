# ValueX High Level Design (HLD)

# Part 8 – Observability, Supportability, Telemetry Contract & Support Console

**Document Version:** 1.0
**Product:** ValueX (user-facing brand: JustQlic)
**Date:** 2026-12-06
**Status:** Approved design baseline. Not yet implemented (see §4, "Current state and gaps").

**Source:** `JustQlic_Observability_HLD_v2.2.md` (prepared outside the project, approved by the product owner on 2026-12-06 as the observability design). This part is the ValueX version of that design. It keeps every design component of the source and applies the product owner's rules for conflicts:

1. **The built code wins** where code already exists.
2. **This observability design wins** over the older HLD parts 01 to 07 (monitoring, metrics, tracing, logging, alerting and support tooling there are replaced; each of those parts now points here).
3. Payment gateway and escrow provider are **not yet decided**; nothing here names a vendor for them.

Where the source document and the built code disagree, §3 lists each case and what this part says. The source document is kept unchanged as the original reference; this part is the one to follow.

**Naming.** *ValueX* is the project, repository and package name (`valuex-backend`, `com.valuex`, metric prefix `valuex.`). *JustQlic* is the app and business name shown to users. Telemetry, configuration and code use `valuex`; the source document's `justqlic` prefix is replaced.

---

# 1. Executive Summary

This part defines production observability, user-experience monitoring, distributed tracing, logging, crash monitoring, product analytics, AI observability, auditability and support tooling.

The design is AWS-first and low-overlap: AWS-native services for infrastructure and application observability, and a specialist tool only where it is clearly better.

| Capability | Selected tool |
|---|---|
| Infrastructure metrics, logs and alarms | AWS CloudWatch |
| Application service health / APM | CloudWatch Application Signals |
| Distributed tracing | OpenTelemetry (ADOT) to AWS X-Ray / CloudWatch |
| AWS audit trail | AWS CloudTrail |
| Product analytics, funnels, journeys, session replay | PostHog |
| Mobile crash / ANR diagnostics | Firebase Crashlytics |
| Mobile performance diagnostics | Firebase Performance Monitoring (CloudWatch RUM optional later) |
| Mobile and email OTP delivery and verification | MSG91 (widget flow, see §12.1) |
| Push notifications | Firebase Cloud Messaging (built, US-131) |
| Payment gateway and escrow execution | Not decided; observability stays provider-neutral behind ports |
| Load and performance testing | Grafana k6 |
| AI / LLM / vision workflow observability | Langfuse when applicable |
| Current logged-in user screen and presence | Redis presence (existing realtime presence plus a screen-context key, §13) |
| Support troubleshooting | ValueX Support Console in the React Admin portal |

A single correlation model runs across mobile, web, backend, AI and external providers. Support can move from a user or session to the exact API transaction, trace, logs and provider reference without searching each tool on its own.

---

# 2. Goals and Non-Goals

## 2.1 Goals

1. End-to-end observability from client action to backend, AI and external provider.
2. Real user-journey visibility: screen transitions, duration, funnel drop-off.
3. Session replay for diagnosis, with sensitive information masked.
4. Mobile crash, ANR and non-fatal error diagnostics.
5. Central structured logging for Spring Boot and Python services.
6. Distributed tracing across synchronous and asynchronous calls.
7. Infrastructure, database, cache and search monitoring on AWS.
8. Proactive alerting on service-level indicators, not only infrastructure thresholds.
9. Support tooling that shows a user's current screen and links to the relevant replay, trace and logs.
10. Business-critical monitoring of listing, search, payment, escrow, shipping, communication and AI flows.
11. Auditable administrative and security activity.
12. Performance and load validation before production releases.
13. Cost control through sampling, retention, filtering and no duplicate telemetry.

## 2.2 Non-Goals

- Replacing the application's business and audit records with observability data.
- Storing card details, Aadhaar values, passwords, OTPs, authorization tokens or secrets in telemetry.
- Recording unmasked sensitive screens or fields in session replay.
- Adding Datadog, New Relic, Dynatrace or Grafana Cloud at MVP without a documented gap.
- Collecting the same behavioural data in both CloudWatch RUM and PostHog.
- Building a standalone support application: the Support Console is a module of the React Admin portal.

---

# 3. Reconciliation with the Source Document and the Built Code

| # | Topic | Source document says | Built code / decision | What this part says |
|---|---|---|---|---|
| 1 | Telemetry stack | AWS CloudWatch, X-Ray, OpenTelemetry | Micrometer with Prometheus endpoint (`/actuator/prometheus`), Logstash JSON encoder, `prometheus_client` in valuex-ai; no OpenTelemetry | The source design is the target. The Prometheus, Logstash and Grafana-style pieces are current state and are replaced by story OBS-US-002 |
| 2 | Service names | One service per module (`listing-service`, `payment-service`...) | One deployable `valuex-backend` (modular monolith, Sprint LLDs) and one `valuex-ai` | `service` = deployable (`valuex-backend`, `valuex-ai`). A bounded `module` field (and span attribute) carries the business module. The source names become the module names and the future service names (§7.3) |
| 3 | Metric prefix | `justqlic.` | Unprefixed names today (`cart.added`, `search.latency`, `shipping.partner.call`, `ai_listing_*`) | Prefix `valuex.` (product owner decision). Today's names are listed in §9.7 and are renamed by OBS-US-002 |
| 4 | API error body | `{ "error": { "code": "PAYMENT_PROVIDER_TIMEOUT", "message", "correlationId" } }` | `{ "success": false, "error": { "code": "ERROR_...", "message", "details" }, "metadata": { "requestId", "timestamp" } }` | The built envelope and `ERROR_*` codes stay. The correlation id is carried in `metadata.requestId` (today a random UUID per response; it becomes the request's correlation id) and in the `X-Correlation-Id` response header (§9.8) |
| 5 | OTP provider flow | Backend calls MSG91 send / resend / verify | MSG91 **OTP Widget**: the app sends and verifies the OTP with MSG91, and the backend verifies the MSG91 access token (`Msg91AccessTokenAdapter`); a `mock` provider is the default in dev | §12.1 follows the built widget flow: client events for send and verify, backend metrics for token verification |
| 6 | Presence | New Redis key `presence:user:{userId}` | Built (US-130): `rt:presence:{userId}`, a sorted set of live sessions, 120 s TTL, online / offline only | Existing key unchanged. The Obs key `presence:user:{userId}` is added for screen context (§13) |
| 7 | Support roles | `SUPPORT_L1`, `SUPPORT_L2`, `ENGINEERING_SUPPORT`, `SUPPORT_ADMIN` | Built: JWT role claim `USER`; `ADMIN` and `SUPER_ADMIN` guard `/api/v1/admin/**` | The four new roles are added (new design). `SUPPORT_AGENT` and `MODERATOR` in Part 6 are superseded for support work |
| 8 | Support API path | `/internal/support/v1/**` | `/internal/v1/**` is the built API-key chain for service-to-service calls (valuex-ai) | `/internal/support/v1/**` is defined as its own chain: JWT + RBAC, never the API-key chain (§14.8) |
| 9 | Payment and escrow | Provider TBD behind adapters | A payment-gateway port with a `mock` adapter and `UnconfiguredPaymentGateway`; escrow is the internal ledger behind `EscrowProviderPort` | Provider TBD (product owner). Telemetry is provider-neutral |
| 10 | Context in logs | `user_id` from security context in MDC | No MDC, no correlation filter; `X-Correlation-Id` is only echoed by `AuditInterceptor` | Target in §9.6; gap listed in §4 |
| 11 | Photo search latency | "< 2 s" | Agreed in Sprint 13 LLD D10: p95 < 4 s for a new photo, p95 < 800 ms for chip edits, filters and paging | The agreed two-part target is used (§16.1) |
| 12 | Log groups per service | One per module and per integration | One backend process | Log groups per deployable and environment; module and provider are fields (§11.2) |

---

# 4. Current State and Gaps (as of 2026-12-06)

| Area | Built today | Gap to this design |
|---|---|---|
| Backend logs | Logstash JSON encoder in `staging`/`prod` (`service`, `env`, `timestamp`, `message`, `logger`, `thread`); text pattern in `dev`; `com.valuex` at DEBUG in `dev` | Canonical schema (§19), `event_name`, trace and correlation ids, MDC, level policy |
| Correlation | `X-Correlation-Id` echoed if sent; `metadata.requestId` random per response | `CorrelationFilter`, generated ids, W3C `traceparent`, `x-journey-session-id`, MDC, async propagation |
| Metrics | Micrometer + Actuator, Prometheus export enabled (`health,info,metrics,prometheus`, `/actuator/**` needs ADMIN); counters and timers in cart, checkout, listing, payment, search, shipping, photo search | `valuex.` names, OTel export to CloudWatch, the catalogue in §9.7 |
| Tracing | None (an `opentelemetry.version` property exists in the POM but no OTel dependency is used) | OTel auto-instrumentation, manual business spans, ADOT |
| AI service | JSON formatter (`app/core/logging.py`), `prometheus_client` metrics served at `/metrics` (`ai_listing_*` tier, token, cost, image and shadow metrics), `/health` | OTel traces, canonical logs, OTel metrics, Langfuse switch |
| Audit | `audit_logs` table (V1), async `AuditLogger`; `communication_access_log`; domain history tables | Support-access audit events; separation rules (§19.5) |
| Presence | `rt:presence:{userId}` (US-130) | Screen-context key and heartbeat (§13) |
| Error handling | `GlobalExceptionHandler`, `ErrorCodes`, one envelope | One exception workflow: log + span + metric + response (§26) |
| Mobile | `firebase_core` and `firebase_messaging` (push only), `logger`, Dio interceptors (`api_log_interceptor`), `screen_protector` | PostHog, Crashlytics, Performance, correlation interceptor, screen events, replay masking |
| Web / Admin | Not started (`valuex-web` holds a README) | PostHog, correlation, Support Console |
| Infra | `docker-compose.yml` (PostgreSQL 16, Redis 7, RustFS object storage, OpenSearch 2.17); CI in GitHub Actions; no Terraform or Kubernetes code yet (`valuex-infra` holds docs) | Everything in §24.5 |
| Load tests | None | k6 suites |

Gaps are closed by OBS-US-001 (Support Console) and OBS-US-002 (telemetry alignment); see §28 and `Documents/user-stories.md`.

---

# 5. Architecture Principles

1. **One telemetry contract.** All repositories use the same names, correlation and event conventions.
2. **OpenTelemetry first.** New instrumentation uses OpenTelemetry. The legacy AWS X-Ray SDK is not added. X-Ray and CloudWatch are the AWS backend.
3. **Structured logs only.** Production logs are JSON on stdout.
4. **No PII as telemetry identity.** Use internal UUIDs. No email, mobile number, Aadhaar or bank account as a PostHog id, log key, trace attribute or metric dimension.
5. **Observability is not an audit database.** CloudTrail covers AWS control-plane activity. Business and admin audit events stay in the application audit store (`audit_logs` and the domain history tables).
6. **Cost-aware telemetry.** High-cardinality values are never metric dimensions; they live in logs and traces and are linked by correlation id.
7. **Code wins; the design wins over older HLDs** (see the top of this part).

---

# 6. High-Level Architecture

```mermaid
flowchart TB
    U[Buyer / Seller / Support User]

    subgraph Clients
      FL[Flutter App valuex-mobile]
      WEB[React Web / Admin valuex-web - not started]
    end

    subgraph ClientObs[Client Observability]
      PH[PostHog: analytics, funnels, replay]
      FB[Firebase Crashlytics + Performance]
    end

    subgraph AWS[AWS]
      EDGE[Load balancer / edge]
      JAVA[valuex-backend: Spring Boot modular monolith]
      AI[valuex-ai: Python FastAPI]
      REDIS[(Redis)]
      RDS[(PostgreSQL)]
      OS[(OpenSearch)]
      ADOT[ADOT / OTel Collector]
      CW[CloudWatch Logs + Metrics]
      APP[CloudWatch Application Signals]
      XR[X-Ray]
      CT[CloudTrail]
    end

    subgraph External[External providers]
      PAY[Payment gateway / escrow provider - not decided]
      M91[MSG91 OTP]
      SR[Shiprocket]
      LK[LiveKit]
      FCM[Firebase Cloud Messaging]
      S3[Amazon S3 + CloudFront]
    end

    LF[Langfuse]
    SC[Support Console - React Admin]

    U --> FL
    U --> WEB
    FL --> PH
    WEB --> PH
    FL --> FB
    FL --> EDGE
    WEB --> EDGE
    EDGE --> JAVA
    JAVA --> AI
    JAVA --> REDIS
    JAVA --> RDS
    JAVA --> OS
    JAVA --> PAY
    JAVA --> M91
    JAVA --> SR
    JAVA --> LK
    JAVA --> FCM
    JAVA --> S3
    AI --> LF
    JAVA --> ADOT
    AI --> ADOT
    ADOT --> CW
    ADOT --> APP
    ADOT --> XR
    AWS --> CT
    SC --> JAVA
```

Hosting (decided 2026-12-07): ECS with Fargate, defined in Terraform; media on Amazon S3 behind CloudFront; PostHog Cloud.. See §29 for decisions and open items.

---

# 7. Correlation and Context Propagation

## 7.1 Identifiers

| Field | Purpose | Generated by | Persistence |
|---|---|---|---|
| `user_id` | Internal user UUID | Identity module | Durable |
| `device_id` | Anonymous installation UUID | Client | Until reset |
| `journey_session_id` | One app or web usage session | Client | Session |
| `correlation_id` | One request / workflow | Edge or client | Request or workflow |
| `trace_id`, `span_id` | Distributed trace | OpenTelemetry | Trace / span |
| `listing_id`, `order_id`, `payment_id`, `shipment_id`, `call_id` | Business correlation | Application | Business |
| `provider_reference` | External provider reference | Integration adapter | Business |

## 7.2 HTTP headers

```text
traceparent: <W3C value>
x-correlation-id: <UUID>
x-journey-session-id: <UUID>
x-client-platform: android|ios|web
x-client-version: <app version>
```

`user_id` is taken from the authenticated security context, never from a client header. The server always returns `x-correlation-id` (the existing `X-Correlation-Id` echo becomes unconditional). Part 2 §6 listed `X-App-Version`; `x-client-version` replaces it.

## 7.3 Service and module names

- OTel `service.name` and the log field `service`: `valuex-backend`, `valuex-ai`.
- `module`: the business module in the process (`auth`, `user`, `listing`, `taxonomy`, `search`, `media`, `plans`, `communication`, `realtime`, `negotiation`, `cart`, `order`, `payment`, `escrow`, `shipping`, `notification`, `savedlisting`, `admin`, ...). It is a bounded log field, span attribute and (where useful) metric tag.
- The source document's per-service names map to modules: `identity-service` = `auth`/`user`; `listing-service` = `listing`/`taxonomy`; `search-service` = `search`; `order-service` = `order`/`cart`; `payment-service` = `payment`/`escrow`; `shipping-service` = `shipping`; `communication-service` = `communication`/`realtime`; `notification-service` = `notification`; `support-service` = `support`/`admin`; `ai-listing-service` and `ai-search-service` = the two `valuex-ai` routers. When a module is extracted into its own service (Part 1 §4), it keeps its name.

## 7.4 Logging context (MDC)

Spring MDC and Python log context carry, where available: `trace_id`, `span_id`, `correlation_id`, `journey_session_id`, `user_id`, `service`, `module`, `environment`, `service_version`, `listing_id`, `order_id`.

## 7.5 Context propagation requirements

Correlation context must survive:

- synchronous HTTP calls (backend to valuex-ai and to providers);
- Spring `@Async` work (the `taskExecutor` bean in `AsyncConfig`; `AuditLogger` is `@Async`);
- `CompletableFuture` and custom executors;
- the 27 scheduled jobs (expiry, reconciliation, retention, tracking, search worker and others), which have no inbound request: each run creates a `correlation_id` and a span;
- Spring application events (35 `@TransactionalEventListener` classes) and the search-index outbox worker;
- WebSocket handlers (`/ws/v1`);
- Python async tasks;
- calls to external providers.

For Java: OpenTelemetry context propagation plus an MDC-aware task decorator for executors; MDC is always cleared in `finally`. Where there is no inbound request, create a `correlation_id` and keep the upstream trace context in message or outbox metadata where supported.

## 7.6 `event_name` convention

Every structured log that represents a business or system event carries a machine-queryable `event_name`: lowercase, dot-separated, from constants or an enum, never built from free text. Examples:

```text
listing.photo_uploaded         listing.ai_analysis_completed   listing.published
search.completed               search.zero_result              photo_search.completed
cart.added                     checkout.started                checkout.paid
payment.created                payment.settled                 payment.failed
escrow.held                    escrow.released
shipment.booked                shipment.pickup_failed          shipment.delivered
call.started                   call.failed                     call.ended
otp.token_verified             otp.token_rejected
```

## 7.7 PostHog linkage

After login, identify with the internal `user_id`. Add `journey_session_id`, app version, platform and environment as event properties. Never use email or mobile as the identity.

## 7.8 Provider linkage and current provider decisions

Each integration adapter logs or stores: internal transaction id, provider name, provider request or reference id, status, duration, sanitized error code, retry count, trace and correlation ids.

```text
Mobile application:  Flutter (built)
Web / Admin:         React (not started)
OTP:                 MSG91 (mobile and email OTP, widget flow, built)
Push:                Firebase Cloud Messaging (built)
Payment gateway:     not decided (port + mock built)
Escrow provider:     not decided (internal ledger built behind EscrowProviderPort)
Shipping:            Shiprocket (built behind LogisticsPartnerPort)
Voice / video:       LiveKit (built behind the RTC provider port)
Address validation:  provider port; offline provider built, Google check optional
Aadhaar:             provider port; sandbox adapter built
Object storage:      Amazon S3 + CloudFront
```

No payment or escrow provider name may appear in a shared telemetry contract until the provider is approved.

---

# 8. Client-Side Instrumentation

## 8.1 Flutter mobile app

Tools: `posthog_flutter` and PostHog Flutter session replay, Firebase Crashlytics, Firebase Performance Monitoring, and a client correlation interceptor. Instrumentation lives behind abstractions and is wired through the Dio layer (`lib/core/network`) and the go_router observer, never inside widgets.

Core event taxonomy (stable business events, not screen-specific names):

```text
app_started
user_login_started / succeeded / failed
otp_send_requested / succeeded / failed      otp_resend_requested
otp_verify_succeeded / failed
screen_viewed
sell_photo_capture_started   sell_photo_uploaded
ai_listing_analysis_started / completed / failed
listing_draft_created   listing_publish_started   listing_published
search_started   search_results_viewed   listing_viewed
photo_search_started   photo_search_completed
seller_contact_started   chat_started   voice_call_started   video_call_started
offer_submitted   offer_accepted
cart_item_added   checkout_started
payment_started   payment_succeeded   payment_failed
shipment_quote_requested   shipment_created   delivery_confirmed
support_opened   support_contact_started
```

Properties: only non-sensitive ones (category id, L1/L2/L3 ids, feature name, app version, platform, timing buckets).

`screen_viewed`:

```json
{ "event": "screen_viewed", "screen_name": "listing_details",
  "journey_session_id": "...", "previous_screen": "search_results", "app_version": "..." }
```

Session replay privacy: sensitive text inputs and images are masked by default. Explicitly masked or paused: login and OTP screens, Aadhaar and identity screens, addresses where policy requires, bank or payout details, payment screens, support evidence, any screen showing IDs or financial details. These are the same screens the app already protects with `screen_protector` (Aadhaar today; payment and bank details later). No request or response bodies in replay.

Crashlytics captures fatal crashes, Android ANRs and actionable non-fatal errors with app version and build, current screen, `journey_session_id` and the active `correlation_id`. No PII in custom keys.

Firebase Performance traces: cold start, login, home feed, listing image upload, AI listing generation, search results, photo search, listing details, checkout, payment confirmation, shipment tracking.

## 8.2 React web and admin

PostHog for page views, funnels, replay, feature adoption and drop-off, with masked inputs and DOM elements by default. The Admin and Support application uses a separate PostHog project (or strict segmentation) so employee activity does not distort consumer analytics.

---

# 9. Backend Instrumentation (Spring Boot)

## 9.1 Approach

OpenTelemetry Java auto-instrumentation (ADOT) where possible, plus manual spans only for business operations that auto-instrumentation cannot see. No legacy X-Ray SDK.

## 9.2 Auto-instrumented

Inbound and outbound HTTP, JDBC, Redis, OpenSearch, supported messaging and async, thread and context propagation.

## 9.3 Manual business spans

```text
listing.create          listing.publish         listing.ai_suggest
search.execute          photo_search.execute
checkout.start          payment.create          payment.webhook_process
escrow.release          shipment.quote          shipment.book
shipment.webhook_process
rtc.room_create         notification.send       support.lookup
```

## 9.4 Span attributes

Safe: `app.feature`, `module`, `listing.category_id`, `listing.condition`, `payment.provider`, `payment.status`, `shipment.provider`, `shipment.status`, `ai.model`, `ai.operation`, `integration.retry_count`, `http.route`. Avoid raw prompts, full addresses, phone numbers and free-text descriptions.

## 9.5 Logs

Logback JSON encoder (the existing `LogstashEncoder` configuration is the starting point), stdout only, collected by the AWS runtime into CloudWatch Logs. Every service emits the canonical schema in §19.2. Never log authorization headers, tokens, OTPs, Aadhaar, payment credentials or raw sensitive bodies.

## 9.6 Request filter and MDC pattern

One filter (`CorrelationFilter`) owns correlation and logging context, running before `JwtAuthenticationFilter` populates the user:

```text
Inbound request
  -> read or generate x-correlation-id
  -> read x-journey-session-id
  -> take trace_id / span_id from the active OTel span
  -> (after authentication) take user_id from the security context
  -> populate MDC
  -> controller / service / repository / integration flow
  -> return x-correlation-id on the response
  -> clear MDC in finally
```

`AuditInterceptor` keeps its request timing but no longer owns the correlation header.

## 9.7 Metrics standard

Micrometer is the application metrics API, exported through OpenTelemetry to CloudWatch. Names use the prefix `valuex.` (product owner decision). Prefer framework metrics, then low-cardinality custom business metrics. Counter for occurrences, Timer / histogram for latency, Gauge only for current values (queue depth, active workers).

Technical metrics: `http.server.requests`, `http.client.requests`, `valuex.api.request.duration`, `valuex.api.error.count`, `valuex.db.query.duration`, `valuex.external.api.duration`, `valuex.external.api.error`, `valuex.queue.processing.duration`.

Business metrics (target names):

```text
valuex.listing.created        valuex.listing.published     valuex.listing.rejected
valuex.search.executed        valuex.search.zero_result
valuex.photo_search.executed  valuex.photo_search.failed
valuex.cart.added             valuex.checkout.started      valuex.checkout.paid
valuex.payment.started        valuex.payment.success       valuex.payment.failed
valuex.escrow.held            valuex.escrow.released
valuex.shipment.created       valuex.shipment.failed
valuex.order.completed        valuex.order.cancelled
valuex.ai.analysis.success    valuex.ai.analysis.failure
```

Current names to rename (OBS-US-002): `cart.added`, `cart.expired`, `cart.refused`, `cart.delivery.chosen`, `checkout.started|paid|confirmed|expired|payment_failed|line_dropped|line_refunded|late_refunded`, `payment.created|settled|reconciled|late.success|amount.mismatch|callback.rejected|refund.failed|late.refund.review|to.publish.latency`, `order.line_failed`, `listing.publish.failure`, `listing.recovery.exhausted`, `listing.review.handover.failure`, `search.latency`, `shipping.partner.call`, `shipping.booking`, `photo.search.*` (Sprint 13 LLD), `chat.*`, `negotiation.*` and `realtime.*` (Sprint 4: for example `chat.send.latency`, `realtime.sessions.active`, `realtime.events.sent.total`), and the Python `ai_listing_*` family. Each gains the `valuex.` prefix; Prometheus-style `_total` suffixes are dropped (OTel instruments carry their type).

## 9.8 Cardinality rules

Prohibited as metric tags: `user_id`, `journey_session_id`, `correlation_id`, `trace_id`, `listing_id`, `order_id`, `payment_id`, `shipment_id`, `call_id`, `provider_reference`, free-form error messages, URLs with raw ids. Allowed: `environment`, `service`, `module`, `provider`, `operation`, `status`, `http.method`, normalised `http.route`, `category_group`, bounded error classes. As built (OBS-US-002), the allowed list also holds the small fixed sets the existing meters use (for example `reason`, `outcome`, `action`; full list in Sprint 6A LLD section 4.3.1), and `TelemetryMeterFilter` refuses a `valuex.*` meter with any other tag.

## 9.9 Telemetry separation

| Type | Answers | Example for an escrow release |
|---|---|---|
| Log | What happened, with searchable context | `escrow.released`, order id |
| Trace / span | Where time went | order -> `escrow.release` -> provider call |
| Metric | How often / how much | `valuex.escrow.released` +1 |
| Audit event | Who did a sensitive action | actor, order id, old and new state, reason (persisted separately) |

## 9.10 Error contract and exception telemetry

The API error body is the built envelope (decision 4 in §3):

```json
{
  "success": false,
  "error": { "code": "ERROR_PAYMENT_PROVIDER_TIMEOUT", "message": "…", "details": { } },
  "metadata": { "requestId": "<correlation id>", "timestamp": "…" }
}
```

`metadata.requestId` equals the request's `correlation_id`, which is also returned in the `X-Correlation-Id` header, so support can find the trace and logs from what the user reports. Error codes stay `ERROR_*` (the catalogue is `ErrorCodes`); the source document's names (for example `PAYMENT_PROVIDER_TIMEOUT`) are written as `ERROR_PAYMENT_PROVIDER_TIMEOUT` when needed. No stack traces or provider secrets in responses.

Required workflow at every application boundary (`GlobalExceptionHandler` is the owner):

```text
Exception
  -> GlobalExceptionHandler
  -> classify to a stable error code and bounded error class
  -> structured ERROR or WARN log (event_name, error_code, exception_type)
  -> record the exception and ERROR status on the active span
  -> increment the low-cardinality error metric
  -> return the sanitized envelope with the correlation id
```

One ownership boundary per failure: lower layers enrich the span or rethrow typed exceptions without a second ERROR log or metric. Error classes (bounded): `validation`, `authentication`, `authorization`, `rate_limit`, `timeout`, `provider_4xx`, `provider_5xx`, `database`, `search`, `ai_model`, `network`, `internal`.

---

# 10. AI Service Instrumentation (valuex-ai)

## 10.1 OpenTelemetry

OTel auto-instrumentation for FastAPI and outbound `httpx`, plus a W3C `traceparent` extracted from the backend call so one trace spans backend and AI. The existing `prometheus_client` metrics and `/metrics` mount are replaced by OTel metrics under the `valuex.ai.` prefix (OBS-US-002).

## 10.2 AI spans

```text
image.preprocess    image.classify      metadata.extract
condition.estimate  description.generate  price.suggest
restriction.check   search.query_extract
```

Built operations map as: listing suggest (`/ai/v1/listings/suggest`, model cascade with tiers, retries and shadow comparison) and buyer photo analysis (`/ai/v1/search/photo/analyze`). Record: model and provider name, model version, operation, latency, success or failure, confidence where meaningful, token counts and cost, fallback tier used, retry count. No raw user images in traces.

## 10.3 Langfuse

Behind a feature flag (`LANGFUSE_ENABLED`) for workflows with LLM calls or multi-step orchestration. Treated as AI observability, not infrastructure monitoring. Minimum metadata: correlation or trace id, operation, model, model version, latency, input and output tokens, estimated cost, status, confidence or evaluation result, fallback or retry. Prompts and responses are redacted or disabled for sensitive workflows. The existing cost and shadow-agreement metrics (Sprint 2 LLD Part B) feed the AI dashboard.

## 10.4 Python logging and metrics

The same canonical JSON fields as Spring Boot. `contextvars` carry `trace_id`, `correlation_id`, `journey_session_id` and `user_id` across async code. The existing `JsonFormatter` is extended to the canonical schema. Same cardinality rules: no prompt text, image URLs, user ids or descriptions in labels.

---

# 11. AWS Telemetry Pipeline

## 11.1 Collector (ADOT)

Receives OTLP traces and metrics from `valuex-backend` and `valuex-ai` and exports to AWS.

| Runtime | Collector pattern |
|---|---|
| ECS with Fargate (decided) | ADOT sidecar in each task; a shared collector service only if sampling needs it |

The runtime is ECS with Fargate (decided 2026-12-07), so there is no node-level or DaemonSet collector.

## 11.2 CloudWatch Logs

One log group per deployable per environment, with retention set; `module` and `provider` are fields queried in Logs Insights:

```text
/justqlic/prod/backend
/justqlic/prod/ai
/justqlic/prod/web         /justqlic/prod/admin
/justqlic/staging/backend  /justqlic/staging/ai  /justqlic/staging/web  /justqlic/staging/admin
/justqlic/dev/...
```

The prefix `/justqlic/` follows the AWS resource naming `justqlic-<env>-<component>` (decision 2026-12-09, AWS Deployment Plan section 10 Phase 8). Retention: 7 days Dev, 14 days Staging, 30 days Prod. The service field inside the log lines stays `valuex-backend` or `valuex-ai`.

No log group per pod, task or instance.

## 11.3 Application Signals

Service topology, latency, faults, operations and SLO evaluation for `valuex-backend` and `valuex-ai`; module-level views use the `module` attribute.

## 11.4 X-Ray

The AWS trace backend for OpenTelemetry traces. No direct X-Ray SDK instrumentation.

## 11.5 CloudTrail

Organisation or account trails per the security standard. CloudTrail does not replace the application audit store.

## 11.6 Data stores

Enable CloudWatch monitoring for PostgreSQL (CPU, connections, storage, IOPS, latency, deadlocks, slow queries), Redis (CPU, memory, evictions, connections, hit ratio, replication) and OpenSearch (cluster status, CPU and JVM, storage, indexing and search latency, rejected tasks, shards).

---

# 12. External Integration Observability

Every outbound call uses one shared telemetry pattern (`IntegrationTelemetry`): operation, provider, sanitized provider reference, outcome, provider error code, latency, retry count, trace and correlation ids, and the application's final outcome. Never log credentials, OTP values, tokens, full mobile numbers, email addresses, payment credentials or unsanitized payloads. Built resilience (Resilience4j circuit breakers on the AI gateway and photo gateway) emits breaker state as a gauge.

## 12.1 MSG91 (mobile and email OTP), as built

The OTP Widget flow: the Flutter app (`sendotp_flutter_sdk`) sends and verifies the OTP with MSG91; the backend verifies the **access token** the widget returns (`Msg91AccessTokenAdapter`, `valuex.msg91.verify-token-url`, `used-token-ttl-seconds`, a one-time-use marker in Redis `otp_token:`); email OTP uses the same widget (`Msg91WidgetEmailOtpAdapter`). `OTP_SMS_PROVIDER` and `OTP_EMAIL_PROVIDER` select `mock` (backend generates the OTP; dev and CI) or `msg91-widget`. Redis also holds `otp:*`, `otp_rate:*` and `otp_fail:*` for the mock flow and for limits.

Because send and verify happen in the app, telemetry is split:

| Where | Events |
|---|---|
| Client (PostHog) | `otp_send_requested`, `otp_send_succeeded`, `otp_send_failed`, `otp_resend_requested`, `otp_verify_succeeded`, `otp_verify_failed` (result and error class only) |
| Backend | `otp.token_verified`, `otp.token_rejected`, `otp.token_reused`, provider call to MSG91 `verifyAccessToken` with latency and outcome |

Metrics: `valuex.otp.verify.total{channel,result}`, `valuex.otp.provider.error{operation,error_class}`, `valuex.otp.provider.latency{operation,channel}`, `valuex.otp.rate_limited.total{channel}`. `valuex.otp.send.*` and `valuex.otp.resend.*` exist only for the `mock` flow, and would apply to a backend-driven flow if the design ever changes.

Rules:

1. The OTP value is never logged at any level.
2. Full mobile numbers and email addresses are not logged; if a display is needed, a masked form is used outside metric dimensions.
3. The MSG91 auth key stays on the backend (`MSG91_AUTH_KEY`, secret store). The widget id and token the widget needs on the client are the provider's client-safe values; no server auth key is in the app.
4. Record the MSG91 request reference in logs and traces when returned.
5. Classify token verification from the provider's result payload, not the HTTP status alone.
6. Separate user-input failures (invalid or expired OTP) from provider availability failures, so wrong OTPs do not raise provider-outage alerts.
7. Alert on sustained verify-call failure rate and provider latency, not on normal wrong-OTP behaviour, unless fraud or velocity thresholds are crossed.

## 12.2 Payment gateway and escrow provider (not decided)

No metric, log schema, dashboard or support workflow may depend on a named vendor (Razorpay, Cashfree, PayU or any other) until the provider is formally approved. The built boundaries are the payment-gateway port (with the `mock` adapter and `UnconfiguredPaymentGateway`), the payment webhook endpoint (`POST /api/v1/webhooks/payment`), and `EscrowProviderPort` (internal ledger today).

Common contract the future provider plugs into: operation, provider, internal payment id, internal order id, internal escrow id where applicable, provider reference, HTTP or provider status, provider error code, latency, retry count, webhook event type, webhook signature valid, final status, correlation and trace ids.

Provider-neutral metrics (extending the built `payment.*` and `checkout.*` counters):

```text
valuex.payment.started        valuex.payment.success     valuex.payment.failed
valuex.payment.provider.latency{operation,provider}
valuex.payment.provider.error{operation,provider,error_class}
valuex.payment.webhook.failed{provider,event_type,error_class}
valuex.payment.webhook.duplicate{provider,event_type}
valuex.payment.reconciled     valuex.payment.late_success     valuex.payment.amount_mismatch
valuex.escrow.held            valuex.escrow.released     valuex.escrow.release_failed{provider,error_class}
valuex.payment_to_escrow.duration   valuex.payment.to_publish.latency
```

`provider` is a bounded configured value from an approved list. Provider-specific fields are mapped to the common model inside the adapter. Raw payloads are never logged unless sanitized; never log card data, bank credentials, secrets, signatures or tokens.

## 12.3 Shiprocket

Built behind `LogisticsPartnerPort` (`stub`, `mock`, `shiprocket`). Capture: serviceability and quote latency and failures, shipment creation and pickup scheduling success and failure, webhook lag (event received to processed), tracking poll results, delivery success or failure, RTO and return status, provider error code, AWB (provider shipment reference). Built signals to keep: `shipping.partner.call`, `shipping.booking`, the `shipment_events` store (`partner`, `source`, `outcome`, `attempts`, `received_at`, `processed_at`).

## 12.4 LiveKit

Built behind the RTC provider port (`mock` or `livekit`; calls behind `CALLS_ENABLED`). Capture: room created, participant joined or left, connection time, call duration, reconnect count, disconnect reason, audio and video state, provider room id, client network quality where the SDK supports it. Server-side sources: `call_sessions`, `call_events`, the signed webhook `POST /api/v1/webhooks/rtc`. No audio, video or text of a call is recorded or transcribed (Sprint 4 LLD D5, D24).

## 12.5 Other providers

Firebase Cloud Messaging (push send result, invalid-token cleanup count), Google OAuth (token validation outcome), Aadhaar verification provider (outcome and latency only, no Aadhaar value), Vision AI provider (through valuex-ai), OpenSearch (query and index latency, outbox lag from `search_index_outbox`), Amazon S3 and CloudFront (upload authorization and variant job outcomes, CloudFront errors and cache hit rate).

---

# 13. User Presence

PostHog answers history, not "where is this user right now". Two Redis keys exist, for two purposes:

| Key | Status | Purpose |
|---|---|---|
| `rt:presence:{userId}` | **Built (US-130)**: a sorted set of live session ids; a session counts as online while heard from in the last 90 s; key TTL 120 s | Realtime routing: decide push versus WebSocket |
| `presence:user:{user_id}` | New (this design) | Support: current and previous screen, context |

Value of the new key:

```json
{
  "journey_session_id": "...",
  "platform": "android",
  "app_version": "1.0.0",
  "current_screen": "checkout",
  "previous_screen": "cart",
  "listing_id": "optional",
  "order_id": "optional",
  "last_seen_at": "ISO-8601",
  "network_status": "online"
}
```

TTL: 120 s after the last update (`PRESENCE_TTL_SECONDS=120`). Updated on app foreground, screen navigation, major workflow transition, a periodic heartbeat while foregrounded, and background or close where reliable. Presence is never used to keep history; PostHog does that. A failed presence write is logged at WARN and never fails the user action (matching the built `PresenceService`).

---

# 14. Support Console

The ValueX Support Console is an internal module of the React Admin application (`valuex-web`, not started). It is not an observability vendor and is never exposed to buyers or sellers. Its purpose: answer *what was this customer doing, what failed, what is the current business state, and where is the technical evidence?*

## 14.1 Goals

1. Find a customer or transaction by an approved business identifier.
2. Show account state and the current or last known screen.
3. Show recent business events and errors in time order.
4. Show listing, order, payment, escrow, shipment and communication context.
5. Open the matching PostHog session, CloudWatch logs and X-Ray trace through safe deep links or backend-proxied queries.
6. Show provider references (MSG91, Shiprocket, LiveKit, the future payment and escrow provider).
7. Troubleshoot without exposing OTPs, secrets, payment credentials, Aadhaar data or other restricted PII.
8. Audit every lookup and privileged diagnostic action.

## 14.2 Non-goals

No replacement for CloudWatch, PostHog, Firebase or X-Ray; no editing of logs, traces or provider data; no raw OTPs, passwords, tokens, Aadhaar values, card or bank credentials or secrets; no unrestricted CloudWatch access for L1; no privileged AWS, PostHog, Firebase, MSG91, Shiprocket, LiveKit or payment credentials in the browser; no consequential actions (payment release, escrow release, refund, suspension) unless separately designed, authorized and audited by the owning domain module. The built `/api/v1/admin/shipments/{id}/found|report-lost` and `/api/v1/admin/communications/**` endpoints are domain admin tools and are not part of this module.

## 14.3 Roles and RBAC

New roles (the built JWT carries role `USER`; `ADMIN` and `SUPER_ADMIN` guard `/api/v1/admin/**`):

| Role | Intended access |
|---|---|
| `SUPPORT_L1` | User and account summary, current or last screen, sanitized timeline, order, shipment and payment status, sanitized error code, replay link if approved |
| `SUPPORT_L2` | L1 plus correlation ids, trace ids, provider references, sanitized diagnostic detail, approved log and trace links |
| `ENGINEERING_SUPPORT` | Detailed trace and log access through existing engineering IAM / SSO, never through embedded browser credentials |
| `SUPPORT_ADMIN` | Role management, audit review, configuration of allowed diagnostic views; no automatic right to sensitive business actions |

Permissions: `support:lookup`, `support:timeline:read`, `support:presence:read`, `support:business-state:read`, `support:diagnostics:read`, `support:replay-link:read`, `support:trace-link:read`, `support:log-link:read`, `support:audit:read`. `ADMIN` and `SUPER_ADMIN` hold all of them. `SUPPORT_AGENT` and `MODERATOR` (Part 6 §4) remain for ticket and moderation work and gain no diagnostic permission. The backend enforces authorization on every API; hiding in the UI is not authorization.

## 14.4 Search inputs

Internal `user_id`, support ticket or case id, `order_id` (and the public order number), `listing_id`, internal `payment_id`, internal `shipment_id`, `call_id`, and masked or authorized mobile or email lookup where operationally required. A mobile or email lookup is resolved by the backend to `user_id`; raw PII is never forwarded to PostHog, CloudWatch, X-Ray or metric dimensions.

## 14.5 Architecture

```mermaid
flowchart LR
    SA[Support Agent] --> UI[React Admin: Support Console]
    UI --> API[Support Diagnostics API: valuex-backend]
    API --> AUTH[JWT + RBAC]
    API --> DB[(PostgreSQL)]
    API --> REDIS[(Redis presence)]
    API --> AUDIT[(audit_logs)]
    API --> TL[Sanitized timeline aggregator]
    TL --> PH[PostHog: deep link]
    TL --> CW[CloudWatch: query link]
    TL --> XR[X-Ray: trace link]
    API --> EXT[Provider references]
```

The browser never holds privileged provider credentials. Privileged lookups run in the backend, or the user is sent to the provider's own console under their own SSO / IAM rights. Support endpoints run on a separate bounded thread pool and database statement timeout so a slow diagnostic query cannot degrade buyer or seller APIs.

## 14.6 Workflow

```text
Search user / order / case
  -> resolve internal user_id and business ids
  -> load account and business state (PostgreSQL)
  -> load presence (Redis, both keys)
  -> load sanitized recent timeline
  -> show recent error and correlation ids
  -> show related orders, payments, shipments, calls
  -> provide approved replay / trace / log deep links
  -> record the support-access audit event
```

Example: *"Payment screen was stuck"* -> search the order -> last screen `checkout_payment` -> latest event `payment.failed` -> error code, `correlation_id`, `trace_id`, provider reference if any -> open the approved replay, trace or log query.

## 14.7 Screen design

- **A. Search and case context:** search input, ticket or case id, reason for lookup (required for sensitive access), lookup time.
- **B. User and account summary:** `user_id`, account status, verification summary, platform, app version and build, last active, current or last screen, `journey_session_id`. Never Aadhaar values, OTPs, tokens, bank or payment credentials.
- **C. Current presence:** the §13 value; transient only.
- **D. Sanitized timeline** (newest first): timestamp, `event_name`, source (`client`, `spring`, `python`, `provider`, `system`), sanitized status or error code, `correlation_id`, `trace_id`, related business ids. No raw payloads by default.
- **E. Business state:** active and recent listings, negotiations and offers, orders, payment and escrow state, shipment state, support or dispute state, call state. The database is the source of truth; observability data never overrides it.
- **F. Technical diagnostics (L2 and above):** stable `error_code`, `correlation_id`, `trace_id`, service and module, endpoint or operation, latency bucket, retry count, provider name and reference. No stack traces for L1.
- **G. Observability links:** PostHog replay, CloudWatch Logs Insights query, X-Ray trace or Application Signals, Firebase crash issue where a crash id is known. Links are server-built from approved templates and carry no secrets or raw PII.

## 14.8 Backend API

A dedicated internal group on its own security chain (JWT + RBAC; not the API-key chain of `/internal/v1/**`, which only valuex-ai uses):

```text
GET /internal/support/v1/search
GET /internal/support/v1/users/{userId}/summary
GET /internal/support/v1/users/{userId}/presence
GET /internal/support/v1/users/{userId}/timeline
GET /internal/support/v1/users/{userId}/diagnostics
GET /internal/support/v1/orders/{orderId}/diagnostics
GET /internal/support/v1/traces/{traceId}/link
GET /internal/support/v1/logs/query-link
GET /internal/support/v1/sessions/{journeySessionId}/replay-link
GET /internal/support/v1/cases/{lookupType}/{lookupValue}/snapshot
```

These are not part of the public consumer API surface (CORS allows only the admin origin, `CORS_ORIGIN_ADMIN`).

## 14.9 Snapshot contract

```json
{
  "subject": { "user_id": "uuid", "account_status": "ACTIVE", "platform": "android",
               "app_version": "2.1.0", "last_seen_at": "2026-12-06T12:00:00Z" },
  "presence": { "current_screen": "checkout_payment", "previous_screen": "checkout_review",
                "journey_session_id": "uuid", "network_status": "online" },
  "business_context": { "listing_id": "uuid", "order_id": "uuid", "payment_id": "uuid",
                        "shipment_id": null, "payment_status": "PENDING" },
  "latest_diagnostic": { "event_name": "payment.failed", "error_code": "ERROR_PAYMENT_PROVIDER_TIMEOUT",
                         "correlation_id": "uuid", "trace_id": "hex", "service": "valuex-backend",
                         "module": "payment", "provider_reference": "masked-or-safe-reference" },
  "links": { "session_replay": "authorized-link-or-null", "trace": "authorized-link-or-null",
             "logs": "authorized-link-or-null" }
}
```

Each section carries its own state (`OK`, `NO_DATA`, `UNAVAILABLE`, `ACCESS_DENIED`, `DEPENDENCY_UNAVAILABLE`) so degraded sections are never shown as empty.

## 14.10 Timeline aggregation

The console does not scrape every observability system on each page load.

- **MVP:** account and business state from PostgreSQL; presence from Redis; recent diagnostic events from structured logs or a small support projection; server-generated deep links.
- **Later, if latency or cost needs it:** a short-retention `support_diagnostic_event` projection filled from selected application events (id, `occurred_at`, `user_id`, `journey_session_id`, `correlation_id`, `trace_id`, `event_name`, `error_code`, `service`, `module`, business ids, provider name and reference, severity, `expires_at`). It never holds request bodies, OTPs, tokens or sensitive PII, and it is not a replacement for source logs or traces.

## 14.11 Deep-link rules

PostHog: by `user_id`, `journey_session_id` or session id, never raw email or mobile. CloudWatch: a Logs Insights query on `correlation_id`, `trace_id`, `order_id`, `payment_id` or `shipment_id`, no raw PII. X-Ray / Application Signals: by `trace_id` or service and operation. Firebase: an issue link only, no broad administrative access. Every link relies on the destination system's own SSO and authorization.

## 14.12 Security and privacy

1. All APIs need an authenticated internal user and explicit RBAC.
2. Every lookup is audited: support user, subject user, lookup type, reason, time, result.
3. Sensitive fields are masked in the backend, not only in React.
4. L1 never receives stack traces or unrestricted log search.
5. OTPs, passwords, tokens, Aadhaar values, card details, bank credentials and secrets are never returned.
6. Support sessions use admin session timeout and MFA (Part 6 §3).
7. Export of diagnostic data is off by default and designed separately if needed.
8. Production support never queries staging, and the reverse.
9. Replay access follows the PostHog privacy policy and masking rules.

## 14.13 Support-access audit event

Written to `audit_logs` (`actor_id`, `action`, `entity_type`, `entity_id`, `metadata` JSON, `created_at`; append-only, 7-year retention, Part 3 §4.16) by the existing audit writer:

```json
{
  "event_name": "support.diagnostic_lookup",
  "support_user_id": "internal-employee-uuid",
  "subject_user_id": "customer-uuid",
  "lookup_type": "order_id",
  "lookup_value_hash": "…",
  "reason_code": "PAYMENT_SUPPORT",
  "result": "SUCCESS",
  "occurred_at": "2026-12-06T12:00:00Z"
}
```

The raw lookup value is never stored when it contains PII.

## 14.14 Degraded mode

Redis down: "presence unavailable", business state still shown. PostHog down: replay link disabled, case still works. CloudWatch or X-Ray link generation down: show the identifiers so L2 or engineering can search manually. Provider status down: show last internal state and the provider reference. The four states `No data`, `Data unavailable`, `Access denied`, `Dependency unavailable` are never collapsed into an empty result.

## 14.15 Non-functional requirements

| Requirement | Target |
|---|---|
| Support snapshot API p95 | < 2 s when core dependencies are healthy |
| Presence freshness | <= 120 s (Redis TTL) |
| Authorization | 100% server-side |
| Audit coverage | 100% of lookups and privileged drill-downs |
| Availability | Console failure never affects buyer or seller APIs |
| Data exposure | No secrets, OTPs, Aadhaar or payment credentials in responses |
| Environment isolation | Production and non-production support data fully separate |

## 14.16 User story

The coding story is **OBS-US-001: Support Console, Correlated User Troubleshooting**, added to `Documents/user-stories.md` and `Documents/Sprint-plan.md` with acceptance criteria, edge cases, dependencies and definition of done as in the source design (12 acceptance criteria). Implementation tasks are split by workstream: backend support diagnostics API, React Admin UI, RBAC, Redis presence integration, timeline and diagnostic aggregation, deep-link generation, support-access audit logging, automated tests including security and redaction tests. Provider-specific payment and escrow work stays abstract until a provider is chosen. Consequential support actions are out of scope.

---

# 15. Dashboards

| Dashboard | Content |
|---|---|
| Platform health | Request rate, error rate, p50/p95/p99 latency, availability, CPU and memory, PostgreSQL, Redis, OpenSearch health, scheduled-job and queue backlog (`search_index_outbox`, shipment events, reconciliation jobs) |
| Seller listing funnel | Sell started -> photo uploaded -> AI analysis completed -> details confirmed -> plan selected -> payment completed (if applicable) -> listing published; by app version, platform, category |
| Buyer discovery funnel | Search started -> results viewed -> listing viewed -> seller contacted / Buy Now -> offer accepted -> checkout started -> payment success |
| Payment and escrow | Attempts, success and failure rate, error-code distribution, webhook delay and failure, stuck pending payments, reconciliation results, escrow and release duration, refund and payout failures |
| Shipping | Serviceability success, quote latency, booking success, pickup delay, in-transit time, delivery success, RTO ratio, webhook lag, stale tracking |
| Communication | Chats started, call initiation, connection success, setup time, drop and reconnect rate, median duration, push delivery |
| AI | Invocations, provider error rate, p95 latency, fallback tier count, confidence distribution, price-suggestion coverage, category correction rate, token and cost, photo-search quota and relaxation |
| Support | Active users and sessions by app version, top current screens, top client and backend errors, crash-free users and sessions, tickets linked to error codes |

---

# 16. SLOs, SLIs and Alerting

Initial thresholds are configurable and tuned from production baselines.

## 16.1 Starting SLOs

| Indicator | Target |
|---|---:|
| Core API availability | 99.9% |
| Core API p95 latency | < 300 ms where the operation permits |
| Search API p95 | < 1 s |
| Photo search, new photo, upload to first page, p95 | < 4 s (Sprint 13 LLD D10; Vision p95 < 3 s) |
| Photo search chip edit, filter, paging, p95 | < 800 ms |
| Listing AI suggestion | < 5 s when the cheapest model tier is accepted; hard limit 20 s |
| Payment webhook successful processing | >= 99.9% |
| Critical workflow server-error rate | < 1% |

## 16.2 Alert severity

- **P1 / Critical:** checkout or payment unavailable; authentication broadly unavailable; listing publication broadly unavailable; data-loss or corruption signal; sustained high 5xx on critical APIs; PostgreSQL unavailable.
- **P2 / High:** p95 materially above SLO; MSG91, payment provider or Shiprocket failure spike; OpenSearch degraded; Redis unavailable with customer impact; crash or ANR spike after a release.
- **P3 / Warning:** moderate latency rise; higher retry rate; capacity trend; AI fallback increase.

CloudWatch alarms and SNS initially. PagerDuty or Grafana IRM only when a formal 24x7 on-call rotation needs it.

## 16.3 Alert context

Each actionable alert carries or links to: environment, affected service and module, metric or SLO breached, start time, current value and threshold, recent deployment version, dashboard, trace or log query link where possible, runbook link.

---

# 17. Session Replay Strategy

Sampled replay for ordinary sessions; more for critical flows (sell, checkout, payment) where policy permits; replay triggered by errors where supported; all sensitive inputs and regions masked; no payment or KYC secret material; retention only for the approved period. Starting values (cost control, not compliance): normal sessions 5-10%, critical funnels 25-50%, sessions with actionable errors 100% where trigger capture and policy allow.

---

# 18. Logging Levels and Policy

## 18.1 Production defaults

`ERROR`, `WARN` and `INFO` on (INFO structured and meaningful); `DEBUG` off by default; `TRACE` off. The built `dev` profile logs `com.valuex` at DEBUG and Hibernate SQL at DEBUG; `staging` and `prod` use INFO. Temporary DEBUG may be switched on for a narrow service or correlation id by controlled configuration with automatic expiry; never broad DEBUG in production.

| Level | Rule | Examples |
|---|---|---|
| ERROR | Operation failed and needs investigation, or an unhandled exception | Payment provider failed after retries; database failure |
| WARN | Abnormal but recoverable: fallback, retry, degraded mode, suspicious behaviour | Shiprocket retry; AI fallback to manual entry; presence write failed |
| INFO | Important business or system lifecycle event, no method-entry chatter | `order.created`, `listing.published`, `checkout.paid`, `escrow.released` |
| DEBUG | Sanitized internal decision state during troubleshooting | |
| TRACE | Very detailed; disabled in all production environments | |

## 18.2 Message quality

Prefer stable `event_name` plus fields over parsing text. Keep `message` short. Do not log the same success at several layers. No entire request or response bodies by default. Sanitize provider errors. One stack trace, at the boundary that handles the failure.

## 18.3 Do not log

Passwords, OTPs, authorization headers, access and refresh tokens, Aadhaar numbers or images, bank account or UPI credentials, payment provider secrets, card information, raw KYC payloads, sensitive session-replay content, private call or video content, full AI prompts or responses containing PII unless redacted and approved. Existing rule kept: PII masking such as `98XXXX1234` (Part 3 §13).

---

# 19. Canonical Log Schema and Audit Separation

## 19.1 Schema

All Spring Boot and Python services use the same logical contract; optional fields may be omitted, names never vary:

```json
{
  "timestamp": "2026-12-06T09:12:45.327Z",
  "level": "INFO",
  "service": "valuex-backend",
  "module": "payment",
  "environment": "prod",
  "service_version": "1.4.3",
  "event_name": "payment.settled",
  "logger": "…",
  "message": "Payment settled",
  "trace_id": "5af61…", "span_id": "81cc…",
  "correlation_id": "ba841…", "journey_session_id": "7e238…",
  "user_id": "internal-uuid",
  "listing_id": null, "order_id": "internal-uuid", "payment_id": "internal-uuid",
  "shipment_id": null, "call_id": null,
  "provider": "<configured-provider>", "provider_reference": "…",
  "duration_ms": 432, "status": "SUCCESS", "error_code": null, "exception_type": null
}
```

No aliases (`corrId`, `traceId`, `customerId`). The built encoder's `env` field becomes `environment`; its `thread` field may stay.

## 19.2 Audit events are separate

Application INFO logs are not the audit trail. Security and business-sensitive actions are written to the application audit store (`audit_logs`, the domain history tables such as `order_status_history`, `escrow_ledger`, `account_status_history`, `communication_access_log`) with actor, action, target, old and new state where applicable, time, reason, source and correlation or trace reference. Examples: `admin.user_suspended`, `admin.listing_removed`, `admin.dispute_resolved`, `payout.bank_details_changed`, `escrow.manual_release`, `refund.manual_override`, `policy.restriction_override`, `support.diagnostic_lookup`. CloudTrail is the source for AWS control-plane activity; the application audit store is the source for ValueX business and admin activity.

---

# 20. Retention Baseline

Operational starting values, to be validated with security, privacy and legal before production. Business retention in Part 3 §9 and §14 is unchanged.

| Telemetry | Initial retention |
|---|---:|
| CloudWatch application logs | 30 days hot |
| High-value security and audit export | 90-365 days as approved |
| Distributed traces | Provider default, cost reviewed |
| PostHog analytics | Product policy |
| Session replay | 7-30 days by support need and cost |
| Redis presence (`presence:user:*`, `rt:presence:*`) | 120 s TTL |
| k6 test output | Release baselines kept |
| Business audit (`audit_logs`) | 7 years, separate policy |

Telemetry is not kept indefinitely by default.

---

# 21. Security and Privacy Controls

TLS for telemetry transport; encryption at rest; IAM least privilege; separate production and non-production data; no production customer data in developer-local telemetry; replay masking on by default; secrets from AWS Secrets Manager or SSM, never hard-coded (consistent with the built rule that provider credentials come from environment or secret manager); CloudWatch and KMS permissions scoped by service and environment; support-console access logged; observability links shown only to authorized roles. Environments `dev`, `staging` and `prod` never share PostHog, Firebase or CloudWatch datasets without explicit separation.

---

# 22. Cost Controls

Sample traces, keep 100% of error traces where practical; short retention for noisy log groups; never use `user_id`, `order_id`, `listing_id` or `correlation_id` as a metric dimension; PostHog replay sampling and trigger rules; DEBUG off in production; exclude static and health-check noise (`/api/v1/health`, `/actuator/health`) from tracing and logs; review telemetry spend monthly by service and environment.

---

# 23. k6 Load and Performance Testing

Against staging or pre-production, with limited production smoke endpoints if needed. Scenarios: login, home and search, photo search (with the dev quota stub), listing details, seller photo and listing flow without destructive actions, AI analysis, offer and negotiation, cart and checkout pre-payment, payment API mock or sandbox, shipment quote and serviceability sandbox (the `mock` and `stub` providers). A release fails performance validation when agreed SLOs regress materially from the baseline. Each run stores: build version, commit SHA, date, scenario, virtual users or arrival rate, p50/p95/p99, error rate, throughput, pass or fail. This adds a performance step to the CI pipeline in Part 6 §18.

---

# 24. Repository-Level Implementation

## 24.1 Mobile (`valuex-mobile`)

```text
lib/observability/
  analytics.dart  crash.dart  performance.dart
  correlation.dart  presence.dart  events.dart  privacy.dart
```

Analytics, crash and performance abstractions around PostHog, Crashlytics and Firebase Performance; `journey_session_id`; a Dio interceptor beside the existing ones adding correlation, session and client headers; a go_router observer emitting `screen_viewed`; replay masking configuration; presence heartbeat and navigation updates. No coupling to widgets.

## 24.2 Web (`valuex-web`)

```text
src/observability/
  posthog.ts  analytics.ts  correlation.ts  events.ts  privacy.ts
```

Route-change tracking and replay masking; the Support Console module.

## 24.3 Backend (`valuex-backend`)

```text
com.valuex.common.observability/
  CorrelationFilter  LoggingContext  BusinessMetrics
  TelemetryAttributes  IntegrationTelemetry  EventNames
```

Add: OTel / ADOT configuration; Logback JSON implementing the canonical schema; `CorrelationFilter`; W3C `traceparent`; `journey_session_id`; user enrichment from the security context; MDC propagation for `@Async`, `CompletableFuture`, executors, schedulers and events; Micrometer technical and business metrics with the `valuex.` catalogue; the `GlobalExceptionHandler` workflow of §9.10; manual business spans; `event_name` constants; the separate audit writer (not CloudWatch-only); the presence-context API; the `/internal/support/v1/**` group and its security chain. Remove: Prometheus exporter configuration and the Prometheus scrape assumption once CloudWatch export is live.

## 24.4 AI (`valuex-ai`)

```text
app/observability/
  tracing.py  logging.py  metrics.py  langfuse_adapter.py  redaction.py
```

OTel instrumentation, Langfuse behind a flag, canonical JSON logging, `contextvars` correlation, error classification, and low-cardinality metrics matching the backend contract.

## 24.5 Infrastructure (`valuex-infra`)

Provision and configure: CloudWatch log groups and retention; Application Signals prerequisites; ADOT collector deployment; IAM roles and policies; dashboards; alarms; SNS topics; CloudTrail per the security standard; PostgreSQL, Redis and OpenSearch monitoring; secrets and parameters for observability endpoints and tokens; environment-specific configuration. No secret values in Git.

---

# 25. Configuration Contract

```text
APP_ENV=prod
SERVICE_NAME=valuex-backend
OTEL_SERVICE_NAME=valuex-backend
OTEL_EXPORTER_OTLP_ENDPOINT=<collector endpoint>
OTEL_TRACES_SAMPLER=<policy>
POSTHOG_HOST=<host>
POSTHOG_PROJECT_KEY=<secret or config reference>
FIREBASE_PROJECT_ID=<project>
LANGFUSE_ENABLED=false|true
LANGFUSE_HOST=<host>
PRESENCE_TTL_SECONDS=120
LOG_LEVEL=INFO
```

Existing variables are unchanged (for example `PUSH_PROVIDER`, `FCM_SERVICE_ACCOUNT_JSON`, `OTP_SMS_PROVIDER`, `MSG91_AUTH_KEY`, `SHIPPING_PROVIDER`, `RTC_PROVIDER`, `PAYMENT_PROVIDER`, `ESCROW_PROVIDER`, `AI_GATEWAY_BASE_URL`). Secret material comes from secure runtime configuration.

---

# 26. Release Correlation

Backend logs and traces and client analytics and crash reports carry `app_version`, `build_number`, `service_version`, `commit_sha`, `release_id`, so regressions show immediately after a deployment. A deployment annotation is created in the monitoring system where supported (a step in the GitHub Actions deploy workflow, Part 6 §19).

---

# 27. Impact on Other HLD Parts

| Part | What changed because of this design |
|---|---|
| 01 | Technology and infrastructure tables, observability characteristic, key decisions |
| 02 | Gateway and correlation (§6), API standards (§7), audit module, deployment units |
| 03 | Audit and retention notes; presence keys |
| 04 | AI observability (§12) and AI logging rules |
| 05 | Frontend analytics (§18), error handling, replay masking |
| 06 | Sections 21 to 25 (monitoring, metrics, tracing, logging, alerting), CI/CD quality gates, infrastructure layout, roles |
| 07 | External integrations (OTP, payment, logistics, communication), release and risk |

---

# 28. Implementation Phases and Stories

| Phase | Scope |
|---|---|
| 1 Foundation | Shared event and schema constants; `journey_session_id`, `correlation_id`; W3C trace propagation; OTel / ADOT in backend; CloudWatch structured logs; Application Signals and X-Ray; baseline dashboards and alarms |
| 2 Client experience | PostHog on Flutter and React; replay with strict masking; Crashlytics and Performance; standard screen events; session and correlation headers to APIs |
| 3 Business-critical integrations | MSG91 OTP; provider-neutral payment and escrow telemetry contract; Shiprocket; LiveKit; OTP, payment, escrow, shipping and communication dashboards and alarms |
| 4 Supportability | Presence context; **OBS-US-001**; support diagnostics APIs and snapshot; RBAC roles; Support Console in React Admin; timeline and business-state aggregation; deep links; audit; tests; L1/L2 runbook |
| 5 AI observability | AI spans and metrics; Langfuse; AI dashboards; prompt and response redaction |
| 6 Operational maturity | k6 suites; release gates; sampling tuning; SLO review; PagerDuty or Grafana IRM when on-call needs it |

Stories created from this design (in `Documents/user-stories.md`; scheduled in `Documents/Sprint-plan.md`):

- **OBS-US-001** Support Console, Correlated User Troubleshooting (phase 4): Sprint 10, with the admin console it depends on.
- **OBS-US-002** Telemetry Alignment: replace the Prometheus, Logstash and Prometheus-client based setup with the OpenTelemetry, canonical-log and `valuex.` metrics design (phases 1 and 3): Sprint 6A.
- **OBS-US-003** Mobile analytics, crash and performance telemetry (phase 2, mobile): Sprint 6A. Web is OBS-US-006.
- **OBS-US-004** AI observability with Langfuse (phase 5): not scheduled; Langfuse is disabled at launch.
- **OBS-US-005** k6 performance tests and release gates (phase 6): Sprint 6A.
- **OBS-US-006** Web and Admin analytics (phase 2, web): not scheduled.

Infrastructure provisioning and deployment are US-134 to US-137, also in Sprint 6A.

## 28.1 Coding order

```text
1 Telemetry naming and event contract          2 Correlation and session ids
3 Spring Boot OTel + structured logging        4 Python OTel + structured logging
5 ADOT collector and AWS export                6 CloudWatch, Application Signals, X-Ray dashboards
7 Flutter PostHog, Crashlytics, Performance    8 React PostHog
9 MSG91 OTP instrumentation                    10 Payment and escrow telemetry adapters
11 Shiprocket and LiveKit instrumentation      12 Presence context
13 OBS-US-001                                  14 Langfuse
15 k6 suites                                   16 Security and privacy validation
17 End-to-end observability acceptance tests
```

One repository or workstream at a time; configuration externalized; automated tests for correlation propagation, redaction and event emission.

## 28.2 Guardrails

1. No new observability vendor without a documented gap.
2. No legacy X-Ray SDK.
3. No PII or secrets in analytics, logs, traces or crash tools.
4. No recording of payment or KYC screens without approved masking.
5. No high-cardinality business ids as metric dimensions.
6. No vendor keys in mobile or web bundles unless the provider defines them as client-safe.
7. The support UI never calls AWS, PostHog or Firebase administrative APIs with privileged credentials.
8. Privileged lookups go through backend APIs or safe deep links.
9. New external calls produce standard latency, status and retry telemetry.
10. Payment and escrow telemetry stays provider-neutral until a vendor is approved.
11. MSG91 secrets stay backend-only; OTP values and raw identifiers never reach telemetry.
12. Telemetry changes need staging evidence before production.
13. The Support Console is read-only diagnostics by default.
14. The Support Console does not query every vendor on each page load.

---

# 29. Acceptance Criteria and Open Items

## 29.1 Acceptance

Production-ready when all pass:

- **Correlation:** a mobile or web transaction can be followed from the UI event to the backend trace and log; `X-Correlation-Id` and `metadata.requestId` are returned on every response and error; trace context flows backend -> valuex-ai -> outbound integrations where supported.
- **Mobile and web:** standardized events reach PostHog; funnels exist for seller listing and buyer checkout; replay works on approved screens with sensitive screens masked; Crashlytics receives a test crash and non-fatal errors; app version and build appear in crash and analytics data.
- **Backend:** CloudWatch receives canonical JSON logs from `valuex-backend` and `valuex-ai`; Application Signals shows health and topology; traces show database, cache, search and outbound calls; critical operations have manual spans.
- **Integrations:** MSG91 token verification correlates to the internal auth transaction without OTP values or raw identifiers; the payment and escrow provider, once chosen, correlates through the neutral contract; Shiprocket references correlate to shipment and order ids; LiveKit room ids correlate to call, user and order or listing context.
- **Support:** OBS-US-001 exists and is decomposed; authorized support searches by approved identifiers; sees active status and current screen, sanitized timeline and business state; L2 sees correlation and trace ids, stable error code and provider reference; RBAC is server-side; no secrets in responses; every lookup audited; dependency failures show degraded states; support traffic is isolated.
- **Security:** no passwords, OTPs, tokens or Aadhaar in telemetry; replay masking tested on every sensitive flow; production and non-production separate; IAM least privilege.
- **Logging and metrics:** all logs match the canonical schema; `event_name` on critical events; INFO has lifecycle events not method chatter; DEBUG and TRACE off in production; MDC cleared and propagated across async flows; required counters and timers exist; no high-cardinality metric tags; errors produce one log, one span exception, one metric and one sanitized response with one correlation id; audit events persist in the audit store independent of CloudWatch retention.
- **Operations:** critical alarms tested; runbooks linked from alerts; k6 baseline before go-live; telemetry cost review exists.

## 29.2 Decisions (2026-12-07)

| Topic | Decision |
|---|---|
| Compute runtime | AWS ECS with Fargate |
| Infrastructure as code | Terraform |
| Media storage and delivery | Amazon S3 behind CloudFront (replaces Cloudflare R2 and CDN; US-135) |
| PostHog hosting | PostHog Cloud |
| Region | `ap-south-1` |
| Search hosting | Amazon OpenSearch Service |
| Langfuse | Disabled at launch (`LANGFUSE_ENABLED=false`) |
| Alerts at launch | Email through SNS |
| Mobile and email OTP | Keep the MSG91 widget flow for launch (recommendation, delegated by the product owner). MSG91 dashboard send limits and country restrictions are a production go-live check (US-137). Revisit if there is SMS abuse, or support cannot diagnose OTP failures from client events and token-verification telemetry |
| Scheduling | Sprint 6A (deployment and observability) and Sprint 6B (app store release) before the MVP release; OBS-US-001 in Sprint 10 |

## 29.2a Decisions (2026-12-09)

| Topic | Decision |
|---|---|
| PostHog region | EU Cloud (PostHog has no India region). Session replay stays off until the privacy approval (29.3 item 2) |
| Log groups | `/justqlic/<env>/<service>` (section 11.2 updated) |
| Traces outside Prod | Staging: X-Ray on with low sampling, Application Signals off. Dev: both off. Prod: both on |
| Presence endpoint | `PUT /api/v1/presence/context` is built with OBS-US-003 in Sprint 6A (section 13) |
| k6 gate | A breach of any SLO in section 16.1, or p95 more than 20% above the accepted baseline, blocks promotion to Prod. The load profile is open |
| Mocks in Prod | A startup guard refuses every mock, sandbox and dev endpoint in `prod` (Sprint 6A LLD section 4.6) |
| Environment isolation | Redis key prefix and search index prefix are added so Dev and Staging can share stores |

## 29.2b Decisions (2026-12-10, OBS-US-002)

| Topic | Decision |
|---|---|
| Trace sampling | Parent-based head sampling: Dev 25%, Staging 10%, Prod 5%. Errors are always logged and counted (logs and metrics are not sampled); error traces are sampled, not guaranteed. Tail sampling in the collector is a later option |
| Health checks | `X-Correlation-Id` is returned on every response including `/actuator/health`; health requests produce no log, span or logging context |
| Metric tags (9.8) | The allowed list also holds the small fixed sets the existing meters use (reason, outcome, action and similar, listed in the Sprint 6A LLD 4.3.1); identifiers and free text stay prohibited and are refused at registration |
| AI metric names | `ai_listing_*` becomes `valuex.ai.listing.*`, `ai_photo_search_*` becomes `valuex.ai.photo_search.*`; `tier` becomes `cascade_step`, `outcome` becomes `status`, token direction moves into the name |
| Removal of the old stack | The Prometheus, Logstash and `prometheus_client` pieces are removed after a Dev check (one request followed through logs, trace and metrics, and an SNS test); Staging repeats it under US-137. No old and new dashboard overlay, because nothing was deployed under the old names |

## 29.3 Open items (not decided; no assumption made)

1. Payment gateway and escrow provider.
2. Privacy and legal approval of PostHog replay, trace retention and sampling (the region is decided: EU).
3. Langfuse hosting (cloud or self-hosted), when it is turned on.
4. ~~Application Signals and X-Ray outside Prod~~ decided in 29.2a; the other open decisions are in the Sprint 6A LLD section 12.

---

# Part 8 Completed

Deliverables: observability stack and decisions, reconciliation with the built code, current-state gap table, correlation model, client, backend and AI instrumentation, AWS pipeline, integration observability, presence, Support Console design, dashboards, SLOs and alerts, logging and audit policy, retention, security, cost, k6, repository work, configuration, error telemetry, release correlation, phases, stories, guardrails, acceptance criteria and open items.

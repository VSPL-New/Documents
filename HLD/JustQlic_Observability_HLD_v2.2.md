# JustQlic Production Observability & Supportability — High Level Design v2.2

**Document type:** High Level Design (HLD)  
**Target audience:** Coding agent, platform engineering, backend, mobile, web, AI/ML, DevOps/SRE and support teams  
**Deployment target:** AWS  
**Current application stack:** Flutter mobile, React web/admin, Java Spring Boot backend APIs, Python AI services, PostgreSQL/RDS, Redis/ElastiCache, OpenSearch, LiveKit and Shiprocket; MSG91 is the selected mobile/email OTP provider; payment gateway and escrow provider are TBD  
**Document version:** 2.2  
**Status:** Implementation baseline  

---

## Revision History

| Version | Change |
|---|---|
| 1.0 | Initial AWS-first observability HLD. |
| 2.0 | Strengthened code-level observability standards: log-level semantics, canonical JSON log schema, Spring Boot and Python implementation patterns, async context propagation, metric catalogue, metric cardinality rules, telemetry/audit separation, standard exception-to-log/trace/metric handling, machine-queryable `event_name`, and expanded coding-agent acceptance criteria. |
| 2.1 | Corrected mobile stack to Flutter; selected MSG91 for mobile/email OTP; removed all hard-coded payment/escrow vendor assumptions; introduced provider-agnostic payment/escrow adapter observability and MSG91-specific OTP telemetry requirements. |
| 2.2 | Expanded the JustQlic Support Console into an implementation-ready design: support personas/RBAC, search and aggregation flows, backend APIs, diagnostic response contract, observability deep links, privacy/audit requirements, failure handling, NFRs, and a mandatory coding-agent user story specification (`OBS-US-001`). |

---

## 1. Executive Summary

This document defines the production observability, user-experience monitoring, distributed tracing, logging, crash monitoring, product analytics, AI observability, auditability and support tooling for JustQlic.

The design is intentionally **AWS-first and low-overlap**. AWS-native capabilities are used for infrastructure and application observability, while specialized tools are retained only where they provide materially better capabilities:

| Capability | Selected tool |
|---|---|
| Infrastructure metrics, logs and alarms | AWS CloudWatch |
| Application service health / APM | CloudWatch Application Signals |
| Distributed tracing | OpenTelemetry/ADOT -> AWS X-Ray/CloudWatch |
| AWS audit trail | AWS CloudTrail |
| Product analytics, funnels, journeys and session replay | PostHog |
| Mobile crash/ANR diagnostics | Firebase Crashlytics |
| Mobile performance diagnostics | Firebase Performance Monitoring initially; CloudWatch RUM optional later |
| Mobile/email OTP delivery and verification | MSG91 |
| Payment gateway and escrow execution | Provider TBD; observability must remain provider-agnostic behind adapter interfaces |
| Load/performance testing | Grafana k6 |
| AI/LLM/vision workflow observability | Langfuse when applicable |
| Current logged-in user screen/presence | Custom Redis-based presence service |
| Support troubleshooting | JustQlic Admin/Support Console aggregating links/context from above systems |

The architecture uses a single correlation model across mobile, web, backend, AI and external integrations. Support personnel must be able to move from a user/session to the exact API transaction, trace, logs and external-provider transaction without searching independently across tools.

---

## 2. Goals

The implementation must provide:

1. End-to-end observability from client action to backend, AI and external provider.
2. Real user journey visibility, including page/screen transitions, duration and funnel drop-off.
3. Session replay for diagnosing usability and production issues while masking sensitive information.
4. Mobile crash, ANR and non-fatal error diagnostics.
5. Centralized structured logging for Spring Boot and Python services.
6. Distributed tracing across synchronous and asynchronous service calls.
7. Infrastructure, database, cache and search monitoring on AWS.
8. Proactive alerting based on service-level indicators rather than only infrastructure thresholds.
9. Support tooling that shows a user's current screen/session and provides links to relevant replay, trace and logs.
10. Business-critical monitoring for listing, search, payment, escrow, shipping, communication and AI flows.
11. Auditable administrative and security activity.
12. Performance/load validation before production releases.
13. Cost controls through sampling, retention, filtering and avoidance of duplicated telemetry.

---

## 3. Non-Goals

The initial implementation will not:

- Replace application business/audit records with observability data.
- Store full payment card details, Aadhaar values, passwords, OTPs, authorization tokens or secrets in telemetry.
- Record unmasked sensitive screens or form fields in session replay.
- Introduce Datadog, New Relic, Dynatrace or Grafana Cloud at MVP unless an identified gap justifies the additional cost.
- Use CloudWatch RUM and PostHog to collect the same behavioral dataset by default.
- Build a separate standalone support application if the existing React admin portal can host the support module.

---

## 4. Architecture Principles

### 4.1 One telemetry contract

All JustQlic repositories must use the same naming, correlation and event conventions.

### 4.2 OpenTelemetry first

New backend instrumentation must use OpenTelemetry. Do not add new direct AWS X-Ray SDK instrumentation. AWS is transitioning X-Ray application instrumentation to OpenTelemetry, so the design uses OTel/ADOT as the instrumentation standard and X-Ray/CloudWatch as the AWS backend.

### 4.3 Structured logs only

Production application logs must be JSON. Free-form console logging is not an acceptable production logging strategy.

### 4.4 No PII as telemetry identity

Use internal UUIDs. Do not use email address, mobile number, Aadhaar, bank account or other direct PII as PostHog distinct IDs, log keys, trace attributes or metric dimensions.

### 4.5 Observability is not an audit database

CloudTrail covers AWS control-plane/API audit activity. JustQlic business/audit events such as listing moderation, payout changes, dispute decisions and administrative overrides must continue to be persisted in the JustQlic application audit store.

### 4.6 Cost-aware telemetry

High-cardinality values must not be used as CloudWatch metric dimensions. Detailed identifiers belong in logs/traces and can be linked by correlation IDs.

---

## 5. High-Level Architecture

```mermaid
flowchart TB
    U[Buyer / Seller / Support User]

    subgraph Clients
      FL[Flutter App]
      WEB[React Web/Admin]
    end

    subgraph ClientObs[Client Observability]
      PH[PostHog\nAnalytics + Funnels + Replay]
      FB[Firebase Crashlytics\n+ Performance]
    end

    subgraph AWS[AWS]
      EDGE[API Gateway / ALB / Edge]
      JAVA[Spring Boot Services]
      AI[Python AI Services]
      REDIS[(ElastiCache / Redis)]
      RDS[(PostgreSQL / RDS)]
      OS[(OpenSearch)]
      ADOT[ADOT / OTel Collector]
      CW[CloudWatch Logs + Metrics]
      APP[CloudWatch Application Signals]
      XR[X-Ray Trace Backend]
      CT[CloudTrail]
      SYN[CloudWatch Synthetics - Optional]
    end

    subgraph External[External Providers]
      PAY[Payment / Escrow Provider\nTBD]
      M91[MSG91\nMobile + Email OTP]
      SR[Shiprocket]
      LK[LiveKit]
    end

    subgraph AIObs[AI Observability]
      LF[Langfuse]
    end

    subgraph Support[Supportability]
      SC[JustQlic Support Console]
    end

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
    AI --> LF
    JAVA --> ADOT
    AI --> ADOT
    ADOT --> CW
    ADOT --> APP
    ADOT --> XR
    AWS --> CT
    SC --> REDIS
    SC --> PH
    SC --> CW
    SC --> XR
```

---

## 6. Source of Truth by Concern

| Concern | Source of truth |
|---|---|
| User behavior / funnel / session | PostHog |
| Mobile crash | Firebase Crashlytics |
| Mobile performance | Firebase Performance Monitoring |
| Backend trace | OpenTelemetry -> X-Ray/Application Signals |
| Application log | CloudWatch Logs |
| Service/infrastructure metric | CloudWatch |
| AWS administrative/security event | CloudTrail |
| Business audit event | JustQlic application audit tables |
| Current user presence/screen | Redis presence model |
| AI invocation trace/evaluation | Langfuse, when enabled |
| Test performance baseline | k6 results |

Do not maintain duplicate systems of record for the same concern.

---

## 7. Correlation and Context Propagation

This is the most important cross-cutting requirement.

### 7.1 Identifiers

Every request/event should carry the following where applicable:

| Field | Purpose | Generated by | Persistence |
|---|---|---|---|
| `user_id` | Internal JustQlic UUID | Identity service | Durable |
| `device_id` | Anonymous installation/device UUID | Client | Durable until reset |
| `journey_session_id` | One app/web usage session | Client | Session-scoped |
| `correlation_id` | Individual business/request correlation | Edge/client | Request/workflow scoped |
| `trace_id` | Distributed trace | OpenTelemetry | Trace scoped |
| `span_id` | Trace span | OpenTelemetry | Span scoped |
| `listing_id` | Listing workflow correlation | Application | Business scoped |
| `order_id` | Order correlation | Application | Business scoped |
| `payment_id` | Internal payment UUID | Application | Business scoped |
| `shipment_id` | Internal shipment UUID | Application | Business scoped |
| `provider_reference` | External provider reference | Integration adapter | Business scoped |

### 7.2 Required HTTP headers

Clients and services should propagate:

```text
traceparent: <W3C generated value>
x-correlation-id: <UUID>
x-journey-session-id: <UUID>
x-client-platform: android|ios|web
x-client-version: <app version>
```

`user_id` should be derived from the authenticated token/server-side identity and should not be trusted from a client-provided header.

### 7.3 Logging context

Spring Boot MDC and Python logging context must include, where available:

```json
{
  "trace_id": "...",
  "span_id": "...",
  "correlation_id": "...",
  "journey_session_id": "...",
  "user_id": "internal-uuid",
  "service": "listing-service",
  "environment": "prod",
  "app_version": "...",
  "listing_id": "...",
  "order_id": "..."
}
```

### 7.4 Context propagation requirements

Correlation context must remain intact across:

- synchronous HTTP calls
- Spring `@Async` execution
- `CompletableFuture` and custom executor/thread-pool execution
- scheduled jobs
- message/event consumers and producers
- Python async tasks
- calls to external providers

For Java, use OpenTelemetry context propagation plus an MDC-aware task decorator/executor wrapper where framework auto-propagation does not preserve logging context. MDC must always be cleared in a `finally` block.

For asynchronous or event-driven operations where there is no inbound HTTP request, create a new `correlation_id` if one is not already present and preserve the upstream `traceparent`/trace context in message metadata whenever supported.

### 7.5 `event_name` convention

Every structured application log that represents a meaningful system or business event must include a machine-queryable `event_name`. Use lowercase dot-separated names. Examples:

```text
listing.photo_uploaded
listing.ai_analysis_completed
listing.published
search.started
search.completed
search.zero_result
payment.created
payment.authorized
payment.failed
escrow.held
escrow.released
shipment.pickup_created
shipment.delivered
call.started
call.failed
call.ended
```

Do not rely on free-form `message` text for querying critical events.

### 7.6 PostHog linkage

Use the JustQlic internal `user_id` as PostHog identity after authentication. Add `journey_session_id`, app version, platform and environment as event properties.

Do not use email or mobile number as the PostHog identity.

### 7.7 External provider linkage

Each integration adapter must log/store:

- internal transaction ID
- provider name
- provider request/reference ID
- status
- duration
- sanitized error code
- retry count
- trace/correlation IDs

This allows support to correlate MSG91, the selected payment/escrow provider, Shiprocket and LiveKit failures with the originating user journey.

### 7.8 Current external-provider decisions

The implementation baseline for this HLD is:

```text
Mobile application: Flutter
Web/Admin: React
Mobile + Email OTP: MSG91
Payment gateway: TBD
Escrow provider: TBD
Shipping: Shiprocket
Voice/Video: LiveKit
```

Observability modules must reflect these decisions. In particular, no payment/escrow provider name may be hard-coded in shared telemetry contracts until the provider decision is formally approved.

---

## 8. Client-Side Instrumentation

## 8.1 Flutter Mobile App

### Selected tools

- PostHog Flutter SDK (`posthog_flutter`)
- PostHog Flutter mobile session replay
- Firebase Crashlytics
- Firebase Performance Monitoring
- Standard client correlation middleware

### Product analytics events

The mobile app must emit stable business events rather than screen-specific ad-hoc names.

Recommended core event taxonomy:

```text
app_started
user_login_started
user_login_succeeded
user_login_failed
otp_send_requested
otp_send_succeeded
otp_send_failed
otp_resend_requested
otp_verify_succeeded
otp_verify_failed
screen_viewed
sell_photo_capture_started
sell_photo_uploaded
ai_listing_analysis_started
ai_listing_analysis_completed
ai_listing_analysis_failed
listing_draft_created
listing_publish_started
listing_published
search_started
search_results_viewed
listing_viewed
seller_contact_started
chat_started
voice_call_started
video_call_started
offer_submitted
offer_accepted
checkout_started
payment_started
payment_succeeded
payment_failed
shipment_quote_requested
shipment_created
delivery_confirmed
support_opened
support_contact_started
```

Each event should include only relevant non-sensitive properties such as category ID, L1/L2/L3 IDs, feature name, app version, platform and timing buckets.

### Screen view event

Standardize:

```json
{
  "event": "screen_viewed",
  "screen_name": "listing_details",
  "journey_session_id": "...",
  "previous_screen": "search_results",
  "app_version": "..."
}
```

### Session replay privacy

PostHog mobile replay supports Flutter on Android/iOS. Configure masking so sensitive text inputs and images are masked by default. Explicitly mask:

- authentication and OTP screens
- identity/KYC screens
- addresses where required by policy
- bank/payout details
- payment screens
- support evidence containing private information
- any screen rendering IDs or financial details

Do not capture request/response bodies in session replay.

### Crashlytics

Capture:

- fatal crashes
- Android ANRs
- non-fatal exceptions worth actioning
- app version/build
- current screen name
- `journey_session_id`
- `correlation_id` when a network workflow is active

Do not attach PII to Crashlytics custom keys.

### Firebase Performance

Instrument important client transactions:

- cold app start
- login
- home feed load
- listing image upload
- AI listing generation
- search result load
- listing details
- checkout
- payment confirmation
- shipment tracking

---

## 8.2 React Web / Admin

Use PostHog for:

- web analytics
- screen/page views
- funnels
- session replay
- feature adoption
- drop-off analysis

The Admin/Support application must use a separate PostHog project or strict role/environment segmentation if internal employee activity must not contaminate consumer product analytics.

Web session replay must mask text inputs and sensitive DOM elements by default.

---

## 9. Backend Instrumentation — Java Spring Boot

### 9.1 Instrumentation approach

Use OpenTelemetry Java auto-instrumentation/ADOT where possible. Add manual spans only for important business operations that are not visible from framework auto-instrumentation.

Do not introduce the legacy AWS X-Ray SDK for new code.

### 9.2 Auto-instrument

Capture spans for:

- inbound HTTP requests
- outbound HTTP calls
- JDBC/RDS calls
- Redis calls
- OpenSearch calls
- supported messaging/async calls
- thread/context propagation

### 9.3 Manual business spans

Create spans for key operations such as:

```text
listing.create
listing.publish
search.execute
ai.analyze_listing
payment.create
payment.webhook_process
escrow.release
shipment.quote
shipment.create
shipment.webhook_process
livekit.room_create
notification.send
support.lookup
```

### 9.4 Span attributes

Safe attributes:

```text
app.feature
listing.category_id
listing.condition
payment.provider
payment.status
shipment.provider
shipment.status
ai.model
ai.operation
integration.retry_count
http.route
```

Avoid high-cardinality or sensitive attributes such as raw prompt text, full addresses, phone numbers or free-form listing descriptions unless explicitly redacted and approved.

### 9.5 Logs

Use Logback JSON encoder or equivalent structured logging. All production logs go to stdout/stderr and are collected by the AWS runtime/agent into CloudWatch Logs.

Every service must emit the canonical log schema defined in Section 19.2. At minimum, application logs must make the following fields queryable:

```text
timestamp
level
service
environment
service_version
logger
event_name
message
trace_id
span_id
correlation_id
journey_session_id
user_id (internal UUID only)
listing_id / order_id / payment_id / shipment_id / call_id where applicable
provider
provider_reference
error_code
exception_type
duration_ms
status
```

Never log authorization headers, access/refresh tokens, OTPs, Aadhaar, payment credentials or raw sensitive request bodies.

### 9.6 Spring Boot request logging and MDC pattern

Implement a single request filter/interceptor responsible for correlation and logging context. The coding pattern is:

```text
Inbound request
    -> read or generate x-correlation-id
    -> read x-journey-session-id
    -> obtain trace_id/span_id from active OTel span
    -> derive user_id from authenticated server-side identity
    -> populate MDC
    -> execute controller/service/repository/integration flow
    -> return x-correlation-id in response
    -> clear MDC in finally
```

Conceptual Java pattern:

```java
try {
    MDC.put("correlation_id", correlationId);
    MDC.put("journey_session_id", journeySessionId);
    MDC.put("user_id", authenticatedUserId);
    filterChain.doFilter(request, response);
} finally {
    MDC.clear();
}
```

Do not accept `user_id` from a client header. It must come from the authenticated security context.

### 9.7 Metrics standard

Use Micrometer as the Spring Boot application metrics API and export through OpenTelemetry/ADOT to CloudWatch. Prefer framework-provided metrics where available, then add low-cardinality custom business metrics.

#### Technical metrics

```text
http.server.requests
http.client.requests
api.request.duration
api.error.count
db.query.duration
external.api.duration
external.api.error
queue.processing.duration
```

#### Business metrics

```text
justqlic.listing.created
justqlic.listing.published
justqlic.listing.rejected
justqlic.search.executed
justqlic.search.zero_result
justqlic.photo_search.executed
justqlic.photo_search.failed
justqlic.payment.started
justqlic.payment.success
justqlic.payment.failed
justqlic.escrow.held
justqlic.escrow.released
justqlic.shipment.created
justqlic.shipment.failed
justqlic.order.completed
justqlic.order.cancelled
justqlic.ai.analysis.success
justqlic.ai.analysis.failure
```

Use:

- **Counter** for occurrences such as payment success/failure.
- **Timer/Histogram** for latency/duration distributions.
- **Gauge** only for current values such as queue depth or active workers.

Example:

```java
Counter.builder("justqlic.payment.success")
    .tag("provider", configuredPaymentProviderName)
    .register(meterRegistry)
    .increment();
```

### 9.8 Metric cardinality rules

Never use high-cardinality values as metric dimensions/tags. The following are prohibited as metric tags:

```text
user_id
journey_session_id
correlation_id
trace_id
listing_id
order_id
payment_id
shipment_id
call_id
provider_reference
free-form error message
URL with raw IDs
```

These values belong in logs/traces, not metrics. Safe metric dimensions include bounded values such as `environment`, `service`, `provider`, `operation`, `status`, `http.method`, normalized `http.route`, `category_group`, and stable low-cardinality error classifications.

### 9.9 Telemetry separation

For every important operation, use the correct telemetry type:

- **Log** — what happened, with searchable context.
- **Trace/span** — where time was spent and how calls flowed across services.
- **Metric** — how often/how much, suitable for dashboards and alerting.
- **Audit event** — who performed a security/business-sensitive action; this must be persisted separately from application logs.

Example for an escrow release:

```text
LOG:   escrow release completed for order
TRACE: order -> escrow.release -> configured payment/escrow provider release operation
METRIC: justqlic.escrow.released +1
AUDIT: admin/system actor, order_id, old_state, new_state, timestamp, reason
```

---

## 10. AI Service Instrumentation — Python

### 10.1 OpenTelemetry

Use OTel Python auto-instrumentation for the selected web framework and outbound HTTP/database dependencies.

### 10.2 AI-specific spans

Instrument:

```text
image.preprocess
image.classify
metadata.extract
condition.estimate
description.generate
price.suggest
restriction.check
search.query_extract
```

Record:

- model/provider name
- model/version
- operation
- latency
- success/failure
- confidence score where meaningful
- token counts/cost only when applicable
- fallback model used
- retry count

Do not store raw user images inside general traces.

### 10.3 Langfuse

Enable Langfuse for workflows involving LLM calls or multi-step AI orchestration where prompt/model/cost/evaluation visibility provides value.

Langfuse should be treated as AI observability, not general infrastructure monitoring.

Minimum captured metadata:

```text
trace_id / correlation_id
operation
model
model_version
latency
input token count
output token count
estimated cost
status
confidence/evaluation result
fallback/retry
```

Prompts/responses must be redacted or disabled for sensitive workflows unless approved under the data-handling policy.

### 10.4 Python logging and metrics standard

Python AI services must emit the same canonical JSON fields as Spring Boot where applicable. Use context-local storage (`contextvars`) or framework-supported OTel context so `trace_id`, `correlation_id`, `journey_session_id` and `user_id` survive async execution.

Use structured logging rather than interpolated free-form messages for important events. Example logical record:

```json
{
  "event_name": "ai.analysis.completed",
  "service": "ai-vision-service",
  "model": "<configured-model>",
  "operation": "listing_analysis",
  "duration_ms": 1280,
  "status": "SUCCESS",
  "trace_id": "...",
  "correlation_id": "..."
}
```

Python metrics must follow the same low-cardinality rules as Java metrics. Do not place prompt text, image URLs, user IDs or item descriptions into metric labels.

---

## 11. AWS Telemetry Pipeline

## 11.1 OpenTelemetry Collector / ADOT

The collector receives OTLP traces/metrics from Java and Python services and exports to AWS.

Deployment pattern depends on runtime:

| Runtime | Recommended collector pattern |
|---|---|
| ECS/Fargate | Sidecar or service-level ADOT collector |
| EKS | DaemonSet / gateway collector architecture |
| EC2 | CloudWatch Agent or ADOT Collector service |
| Lambda | Supported OTel/ADOT layer/extension pattern |

The coding agent must select the deployment variant matching the actual infrastructure repository rather than assume ECS/EKS.

## 11.2 CloudWatch Logs

Create separate log groups by environment and service, for example:

```text
/justqlic/prod/backend/listing
/justqlic/prod/backend/order
/justqlic/prod/backend/payment
/justqlic/prod/ai/listing-analysis
/justqlic/prod/integration/shiprocket
/justqlic/prod/integration/msg91
/justqlic/prod/integration/payment-escrow
```

Do not create a log group per pod/task/instance.

## 11.3 Application Signals

Use Application Signals for service topology, latency, faults/errors, service operations and SLO evaluation.

Recommended service names:

```text
api-gateway
identity-service
listing-service
search-service
order-service
payment-service
shipping-service
communication-service
notification-service
support-service
ai-listing-service
ai-search-service
```

## 11.4 X-Ray

Use X-Ray as the AWS trace backend receiving OpenTelemetry traces. Do not directly instrument new application code using the legacy X-Ray SDK.

## 11.5 CloudTrail

Enable organization/account trails as defined by infrastructure/security standards. CloudTrail is for AWS control-plane/data-event auditing and does not replace JustQlic application audit events.

## 11.6 Database / Cache / Search monitoring

Enable appropriate CloudWatch monitoring for:

- RDS PostgreSQL: CPU, connections, storage, IOPS, latency, deadlocks, slow queries; Database Insights where justified.
- ElastiCache/Redis: CPU, memory, evictions, connections, cache hit ratio, replication health.
- OpenSearch: cluster status, CPU/JVM, free storage, indexing/search latency, rejected tasks and shard health.

---

## 12. External Integration Observability

All third-party integrations must use a shared outbound integration telemetry pattern. For every external call capture the operation, provider name, sanitized provider request/reference ID, HTTP/status outcome, provider error code, latency, retry count, trace/correlation IDs and final application outcome. Never log credentials, OTP values, access tokens, full mobile numbers, email addresses, payment credentials or unsanitized payloads.

## 12.1 MSG91 — Mobile and Email OTP

MSG91 is the selected provider for both mobile-number and email OTP flows. The implementation may use the MSG91 OTP APIs or OTP Widget flow according to the authentication design, but all calls must pass through the JustQlic backend; provider auth keys/tokens must never be embedded in Flutter or React clients.

Capture for send/resend/verify operations:

```text
operation = otp.send | otp.resend | otp.verify
channel = sms | email
provider = msg91
provider_request_id = request_id / reqId returned by MSG91 where available
http_status
provider_result_type
provider_error_code / sanitized provider message class
latency_ms
retry_count
correlation_id
trace_id
journey_session_id
final_status
```

Mandatory metrics:

```text
justqlic.otp.send.total{channel,result}
justqlic.otp.verify.total{channel,result}
justqlic.otp.resend.total{channel,result}
justqlic.otp.provider.error{operation,error_class}
justqlic.otp.provider.latency{operation,channel}
```

Use only low-cardinality dimensions. Never use mobile number, email address, user ID, OTP value, `request_id`, `reqId` or correlation ID as metric dimensions.

Important implementation rules:

1. Do not log the OTP value under any log level.
2. Do not log full mobile numbers or email addresses. If an operational display is absolutely required, use an approved masked representation outside metric dimensions.
3. Store MSG91 auth keys/tokens in AWS Secrets Manager/approved secret storage and reference them through runtime configuration.
4. Record the provider request reference returned by MSG91 in structured logs/traces and, when business-relevant, in the authentication transaction record for support correlation.
5. MSG91 Verify OTP can return an HTTP success response while the provider body indicates an invalid/expired OTP; classify success/failure using the provider result payload, not HTTP status alone.
6. Distinguish user-input verification failures from provider availability failures so invalid OTP attempts do not trigger false provider-outage alerts.
7. Alert on sustained OTP send failure rate, provider latency and provider/system errors; do not alert on normal wrong-OTP user behavior unless fraud/velocity thresholds are crossed.

## 12.2 Payment Gateway and Escrow Provider — TBD

The payment gateway and escrow provider are intentionally **not selected in this HLD**. No application observability code, metric name, log schema, dashboard or support workflow may depend on Razorpay, Cashfree, PayU or any other specific vendor until a provider is formally selected.

Implement provider boundaries such as:

```text
PaymentGatewayAdapter
EscrowAdapter
PaymentWebhookAdapter
```

The final provider implementation must plug into the common observability contract below:

```text
operation
provider
internal_payment_id
internal_order_id
internal_escrow_id where applicable
provider_reference
http_status / provider_status
provider_error_code
latency_ms
retry_count
webhook_event_type
webhook_signature_valid where applicable
final_status
correlation_id
trace_id
```

Create provider-neutral metrics:

```text
justqlic.payment.started
justqlic.payment.success
justqlic.payment.failed
justqlic.payment.provider.latency{operation,provider}
justqlic.payment.provider.error{operation,provider,error_class}
justqlic.payment.webhook.failed{provider,event_type,error_class}
justqlic.payment.webhook.duplicate{provider,event_type}
justqlic.escrow.held
justqlic.escrow.released
justqlic.escrow.release_failed{provider,error_class}
justqlic.payment_to_escrow.duration
```

The `provider` dimension is allowed only as a bounded configuration value from an approved provider enum/list. Do not use transaction IDs as metric dimensions.

Provider-specific request/response fields must be mapped to the common telemetry model inside the adapter. When the provider is selected, add a provider-specific implementation subsection without changing the public metric/event contract.

Do not log raw payment/escrow payloads unless they have been explicitly sanitized. Never log card data, bank credentials, secrets, signatures, tokens or full payout details.

## 12.3 Shiprocket

Capture:

- serviceability request count/failure
- quote latency
- shipment creation success/failure
- pickup scheduling success/failure
- tracking webhook lag
- delivery success/failure
- RTO/return status
- provider response/error code
- AWB/provider shipment reference

## 12.4 LiveKit

Capture application-side QoE and lifecycle events:

- room created
- participant joined/left
- call connection time
- call duration
- reconnect count
- disconnect reason
- audio/video enabled state
- provider room/session ID
- client network quality indicators available through supported APIs/SDK callbacks

---

## 13. Custom User Presence Service

PostHog is optimized for analytics and replay, not for a support agent asking, “Where is this user right now?”

Implement a lightweight presence model in Redis.

### 13.1 Redis key

```text
presence:user:{user_id}
```

### 13.2 Value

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

### 13.3 TTL

Recommended starting TTL: **120 seconds** after the last heartbeat/navigation update.

### 13.4 Update triggers

Update presence on:

- app foreground
- screen navigation
- major workflow transition
- periodic heartbeat while foregrounded
- app background/close where reliably available

Do not use presence to persist user-history analytics. PostHog remains the historical journey tool.

---

## 14. JustQlic Support Console

The **JustQlic Support Console** is an internal production-support module hosted inside the existing React Admin application. It is not a separate observability vendor and must not be exposed to buyers or sellers.

Its purpose is to give authorized support/operations users one place to answer:

> What was this customer doing, what failed, what is the current business state, and where can I investigate the technical evidence?

The Support Console must correlate business state and observability evidence without granting support users unrestricted access to CloudWatch, PostHog, Firebase or other provider administration consoles.

### 14.1 Goals

The module must allow authorized support users to:

1. Find a customer or transaction using approved business identifiers.
2. View the customer/account state and the current/last known screen.
3. See recent business events and errors in chronological order.
4. See active/recent listing, order, payment, escrow, shipment and communication context.
5. Navigate from a support case to the relevant PostHog session/replay, CloudWatch logs and X-Ray trace using safe deep links or backend-proxied queries.
6. View external-provider references for MSG91, Shiprocket, LiveKit and the future payment/escrow provider.
7. Troubleshoot without exposing OTP values, authentication secrets, payment credentials, Aadhaar data or other restricted PII.
8. Audit every support lookup and privileged diagnostic action.

### 14.2 Non-goals

The initial Support Console must not:

- become a replacement for CloudWatch, PostHog, Firebase or X-Ray;
- allow support users to modify logs, traces, analytics or provider data;
- expose raw OTP values, passwords, tokens, Aadhaar values, card/bank credentials or provider secrets;
- expose unrestricted raw CloudWatch logs to L1 support;
- allow browser-side use of AWS, PostHog, Firebase, MSG91, Shiprocket, LiveKit or future payment-provider privileged credentials;
- perform payment release, escrow release, refund, user suspension or other consequential business operations unless such actions are separately designed, authorized and audited by the relevant domain module.

### 14.3 Personas and RBAC

Use explicit support-observability roles rather than a single broad admin permission.

| Role | Intended access |
|---|---|
| `SUPPORT_L1` | User/account summary, current/last screen, sanitized timeline, order/shipment/payment status, sanitized error code, session replay link if approved |
| `SUPPORT_L2` | Everything in L1 plus correlation IDs, trace IDs, provider references, sanitized diagnostic details and approved deep links to logs/traces |
| `ENGINEERING_SUPPORT` | Detailed trace/log access through existing engineering IAM/SSO controls; not through embedded privileged browser credentials |
| `SUPPORT_ADMIN` | Role management, audit review, configuration of allowed support diagnostic views; no automatic right to sensitive business actions |

Recommended permissions:

```text
support:lookup
support:timeline:read
support:presence:read
support:business-state:read
support:diagnostics:read
support:replay-link:read
support:trace-link:read
support:log-link:read
support:audit:read
```

The backend must enforce authorization for every API. Frontend hiding is not an authorization control.

### 14.4 Search inputs

Authorized support users should be able to search using one or more of:

- internal `user_id`
- support ticket/case ID
- `order_id`
- `listing_id`
- internal `payment_id`
- internal `shipment_id`
- `call_id`
- masked/authorized mobile number or email lookup where operationally required

If mobile/email is used for support search, the value must be resolved by the JustQlic backend to internal `user_id`. Raw PII must not be forwarded to PostHog, CloudWatch, X-Ray or metric dimensions.

### 14.5 High-level architecture

```mermaid
flowchart LR
    SA[Support Agent] --> UI[React Admin\nSupport Console]
    UI --> API[Support Diagnostics API\nSpring Boot]

    API --> AUTH[Auth/RBAC]
    API --> DB[(JustQlic DB)]
    API --> REDIS[(Redis Presence)]
    API --> AUDIT[(Support Access Audit)]

    API --> TL[Sanitized Timeline Aggregator]
    TL --> PH[PostHog metadata/deep link]
    TL --> CW[CloudWatch sanitized query/deep link]
    TL --> XR[X-Ray trace/deep link]

    API --> EXT[Provider References]
    EXT --> M91[MSG91]
    EXT --> SR[Shiprocket]
    EXT --> LK[LiveKit]
    EXT --> PAY[Payment/Escrow Provider TBD]
```

**Rule:** the React browser must never contain privileged provider credentials. All privileged lookups must be performed by backend/internal APIs or by redirecting the user to an existing provider console under that user's own SSO/IAM permissions.

### 14.6 Support workflow

The expected troubleshooting flow is:

```text
Search user/order/case
    -> resolve internal user_id/business IDs
    -> load account + business state
    -> load Redis current presence
    -> load sanitized recent timeline
    -> show recent error/correlation IDs
    -> show related orders/payments/shipments/calls
    -> provide approved replay/trace/log deep links
    -> record support-access audit event
```

Example investigation:

```text
Customer reports: "Payment screen was stuck"
    -> Support searches order_id
    -> Console shows last screen = checkout_payment
    -> recent event = payment.failed
    -> error_code = PAYMENT_PROVIDER_TIMEOUT
    -> correlation_id = ...
    -> trace_id = ...
    -> provider_reference = ... if available
    -> support can open approved PostHog replay / X-Ray trace / CloudWatch query
```

### 14.7 Support Console screen design

The initial screen should contain the following logical panels.

#### A. Search and case context

- search input
- support ticket/case ID
- reason for lookup
- lookup timestamp

The support user should provide a reason/category for sensitive diagnostic access where required by policy.

#### B. User/account summary

Show only fields required for support:

- internal `user_id`
- account status
- verification status summary
- platform (`android`, `ios`, `web`)
- app version/build
- last active timestamp
- current/last known screen
- current `journey_session_id`

Do not display full Aadhaar values, OTPs, auth tokens, bank credentials or payment credentials.

#### C. Current presence

Read from the Redis presence service:

```json
{
  "journey_session_id": "...",
  "platform": "android",
  "app_version": "2.1.0",
  "current_screen": "checkout_payment",
  "previous_screen": "checkout_review",
  "listing_id": "optional",
  "order_id": "optional",
  "last_seen_at": "2026-12-06T12:00:00Z",
  "network_status": "online"
}
```

Presence is operational/transient data only. PostHog remains the historical user-journey source.

#### D. Sanitized user timeline

Display a reverse-chronological timeline such as:

```text
18:41:10  checkout.started
18:41:12  payment.started
18:41:20  payment.provider.request_sent
18:41:29  payment.failed              PAYMENT_PROVIDER_TIMEOUT
18:41:30  error.presented_to_user     correlation_id=...
```

Each timeline row may show, when authorized:

- timestamp
- `event_name`
- source (`client`, `spring`, `python`, `provider`, `system`)
- sanitized status/error code
- `correlation_id`
- `trace_id`
- related business IDs

Never display raw request/response payloads by default.

#### E. Business state

Show active/recent:

- listings
- negotiations/offers
- orders
- payment/escrow state
- shipment state
- support/dispute state
- voice/video call state where relevant

The business database remains the source of truth. Observability data must never override business state.

#### F. Technical diagnostics

For `SUPPORT_L2` and above, show:

- recent stable `error_code`
- `correlation_id`
- `trace_id`
- service name
- endpoint/operation name
- latency bucket
- retry count
- external provider name
- external provider reference

Do not expose stack traces to L1 support.

#### G. Observability links

Where available, generate safe links to:

- PostHog session/replay
- CloudWatch Logs Insights query
- X-Ray trace/Application Signals
- Firebase crash issue, where a crash identifier is known and access is appropriate

Links must be generated server-side or from approved templates and must not contain secrets or raw PII.

### 14.8 Backend API design

Implement a dedicated internal API group, for example:

```text
GET  /internal/support/v1/search
GET  /internal/support/v1/users/{userId}/summary
GET  /internal/support/v1/users/{userId}/presence
GET  /internal/support/v1/users/{userId}/timeline
GET  /internal/support/v1/users/{userId}/diagnostics
GET  /internal/support/v1/orders/{orderId}/diagnostics
GET  /internal/support/v1/traces/{traceId}/link
GET  /internal/support/v1/logs/query-link
GET  /internal/support/v1/sessions/{journeySessionId}/replay-link
```

These are internal/admin APIs and must not be exposed through the public consumer API surface.

A single aggregate endpoint may also be provided for UI efficiency:

```text
GET /internal/support/v1/cases/{lookupType}/{lookupValue}/snapshot
```

### 14.9 Support snapshot response contract

Example sanitized response:

```json
{
  "subject": {
    "user_id": "uuid",
    "account_status": "ACTIVE",
    "platform": "android",
    "app_version": "2.1.0",
    "last_seen_at": "2026-12-06T12:00:00Z"
  },
  "presence": {
    "current_screen": "checkout_payment",
    "previous_screen": "checkout_review",
    "journey_session_id": "uuid",
    "network_status": "online"
  },
  "business_context": {
    "listing_id": "uuid",
    "order_id": "uuid",
    "payment_id": "uuid",
    "shipment_id": null,
    "payment_status": "PENDING"
  },
  "latest_diagnostic": {
    "event_name": "payment.failed",
    "error_code": "PAYMENT_PROVIDER_TIMEOUT",
    "correlation_id": "uuid",
    "trace_id": "hex",
    "service": "payment-service",
    "provider_reference": "masked-or-safe-reference"
  },
  "links": {
    "session_replay": "authorized-link-or-null",
    "trace": "authorized-link-or-null",
    "logs": "authorized-link-or-null"
  }
}
```

### 14.10 Timeline aggregation strategy

The Support Console should not synchronously scrape every observability system for every page load.

Recommended implementation order:

**MVP**

- account/business state from JustQlic DB
- current presence from Redis
- recent application/business diagnostic events from existing structured logs or a lightweight support-diagnostics projection
- server-generated deep links to PostHog/CloudWatch/X-Ray

**Later optimization**

If query latency/cost becomes an issue, create a short-retention `support_diagnostic_event` projection populated from selected application events. This is an operational projection, not a replacement for source logs/traces.

Example fields:

```text
id
occurred_at
user_id
journey_session_id
correlation_id
trace_id
event_name
error_code
service
listing_id
order_id
payment_id
shipment_id
call_id
provider_name
provider_reference
severity
expires_at
```

Do not store request bodies, OTPs, tokens or sensitive PII in this projection.

### 14.11 Observability deep-link rules

#### PostHog

Deep-link using internal `user_id`, `journey_session_id` or known session identifier. Never use raw email/mobile as the analytics identity.

#### CloudWatch

Generate a Logs Insights query based on low-risk identifiers such as:

```text
correlation_id
trace_id
order_id
payment_id
shipment_id
```

Avoid query templates containing raw PII.

#### X-Ray / Application Signals

Deep-link using `trace_id` or service/operation context.

#### Firebase

Where feasible, expose only an issue/reference link for known crash events; do not proxy broad Firebase administrative access to support users.

### 14.12 Security and privacy requirements

1. All Support Console APIs require authenticated internal users and explicit RBAC.
2. All lookups must be audited with support-user ID, subject/user ID, lookup type, reason, timestamp and result status.
3. Sensitive fields must be masked at the backend, not only in React.
4. L1 support must never receive raw stack traces or unrestricted log search.
5. OTPs, passwords, auth tokens, Aadhaar values, card details, bank credentials and provider secrets must never be returned.
6. Support sessions should use normal enterprise/admin session timeout and MFA controls where applicable.
7. Export/download of diagnostic data should be disabled by default and designed separately if ever required.
8. The Support Console must respect environment boundaries; production support users must not accidentally query staging and vice versa.
9. Every deep link must rely on the destination system's own authorization/SSO controls.
10. Access to session replay must follow the same privacy policy and masking rules defined for PostHog.

### 14.13 Support-access audit event

Every lookup or privileged diagnostic drill-down must create an immutable application audit event such as:

```json
{
  "event_name": "support.diagnostic_lookup",
  "support_user_id": "internal-employee-uuid",
  "subject_user_id": "customer-uuid",
  "lookup_type": "order_id",
  "lookup_value_hash": "...",
  "reason_code": "PAYMENT_SUPPORT",
  "result": "SUCCESS",
  "occurred_at": "2026-12-06T12:00:00Z"
}
```

Do not log the raw lookup value when it contains PII.

### 14.14 Failure and degraded-mode behavior

The Support Console must degrade gracefully when an observability dependency is unavailable.

Examples:

- Redis unavailable -> show `presence unavailable`; still show business state.
- PostHog unavailable -> disable replay link; do not fail entire support case.
- CloudWatch/X-Ray link generation unavailable -> show diagnostic identifiers so L2/engineering can investigate manually.
- Provider status unavailable -> show last known internal state and provider reference.

The console must clearly distinguish:

```text
No data
Data unavailable
Access denied
Dependency unavailable
```

These states must not be collapsed into a generic empty result.

### 14.15 Non-functional requirements

Recommended initial targets:

| Requirement | Target |
|---|---|
| Support snapshot API P95 | < 2 seconds when core dependencies are healthy |
| Presence freshness | <= 120 seconds based on Redis TTL |
| Authorization | 100% server-side enforcement |
| Audit coverage | 100% of support lookups and privileged drill-down actions |
| Availability | Console failure must not affect buyer/seller production APIs |
| Data exposure | No restricted secrets/OTP/Aadhaar/payment credentials in responses |
| Environment isolation | Production and non-production support data fully separated |

Support Console dependencies must be isolated from consumer request paths; a slow support diagnostic query must never degrade buyer/seller APIs.

### 14.16 Coding-agent mandatory user story

The coding agent must create at least one dedicated user story from this design. Use the following as the baseline story and preserve its intent.

#### `OBS-US-001: Support Console — Correlated User Troubleshooting`

**As a** JustQlic Support Agent  
**I want to** search for a customer or transaction and view a correlated, privacy-safe support snapshot  
**So that** I can understand what the user was doing, the current business state, the latest error, and the relevant replay/trace/log evidence without requiring unrestricted access to production observability tools.

**Acceptance Criteria**

1. Given an authorized `SUPPORT_L1` or higher user, when they search by an allowed identifier, then the system resolves the request to the correct internal user/business context without sending raw PII to observability providers.
2. The console displays account status, platform/app version, last activity and current/last known screen when available.
3. The console displays active/recent relevant listing, order, payment/escrow, shipment and communication state from JustQlic systems of record.
4. The console displays a sanitized recent timeline with timestamp, `event_name`, status/error code and related business IDs.
5. For `SUPPORT_L2` and above, the console displays `correlation_id`, `trace_id`, service/operation information and safe provider references where available.
6. Approved PostHog replay, CloudWatch log and X-Ray trace links are available when evidence exists and the support role is authorized.
7. No OTP, password, token, Aadhaar value, card/bank credential or provider secret is returned to the browser.
8. Every lookup and diagnostic drill-down is recorded in the JustQlic business audit store.
9. If PostHog, Redis, CloudWatch/X-Ray or an external provider is unavailable, the console shows a clear degraded state and continues to return all other available support information.
10. The Support Console APIs are internal-only and protected by backend RBAC; browser-side UI hiding alone is not considered sufficient authorization.
11. Support Console queries are isolated so that support diagnostics cannot degrade consumer-facing APIs.
12. Automated tests verify RBAC, masking/redaction, audit creation, correlation/deep-link generation and degraded-mode behavior.

**Edge Cases**

- unknown user/order/listing/payment/shipment ID
- account exists but no current presence
- multiple recent sessions
- payment provider not yet selected/integrated
- payment/provider request timed out and no provider reference was returned
- PostHog replay not available because the screen was masked/excluded
- support user lacks L2 diagnostic permission
- Redis/CloudWatch/X-Ray/PostHog temporarily unavailable
- user/account is suspended or under investigation
- lookup entered using mobile/email but requester is not authorized for PII lookup

**Dependencies**

- internal identity/user service
- admin authentication/RBAC
- Redis presence service
- canonical correlation model
- structured logs and stable `event_name`
- PostHog session/replay integration
- CloudWatch/X-Ray integration
- business audit store
- domain APIs for order/payment/shipment/listing state

**Definition of Done**

- backend support APIs implemented and documented
- React Admin Support Console screen implemented
- RBAC tests passing
- audit events verified
- sensitive-data redaction tests passing
- PostHog/CloudWatch/X-Ray links validated in staging
- Redis presence shown when active and handled correctly when absent
- degraded dependency states tested
- operational runbook created for L1/L2 support
- no privileged provider secret exists in the browser bundle

### 14.17 Coding-agent story-generation instruction

When converting this HLD into backlog items, the coding agent must:

1. Create `OBS-US-001` as a parent/end-to-end story or epic-level story according to the project's backlog convention.
2. Decompose implementation tasks by repository/workstream at minimum into:
   - backend support diagnostics API
   - React Admin Support Console UI
   - RBAC/authorization
   - Redis presence integration
   - timeline/diagnostic aggregation
   - observability deep-link generation
   - support-access audit logging
   - automated tests/security-redaction tests
3. Keep provider-specific payment/escrow work abstract until a provider is selected.
4. Do not broaden the story into consequential support actions such as refund/release/suspension unless those actions have separate approved requirements.

---

## 15. Dashboards

Create the following dashboards.

## 15.1 Platform Health

- request rate
- error rate
- p50/p95/p99 latency
- service availability
- CPU/memory
- RDS health
- Redis health
- OpenSearch health
- queue/backlog health if applicable

## 15.2 Seller Listing Funnel

```text
Sell Started
 -> Photo Uploaded
 -> AI Analysis Completed
 -> Listing Details Confirmed
 -> Plan Selected
 -> Payment Completed (if applicable)
 -> Listing Published
```

Break down by app version, platform and category.

## 15.3 Buyer Discovery Funnel

```text
Search Started
 -> Results Viewed
 -> Listing Viewed
 -> Seller Contacted / Buy Now
 -> Offer Accepted
 -> Checkout Started
 -> Payment Success
```

## 15.4 Payment/Escrow

- payment attempts
- success/failure rate
- error-code distribution
- webhook delay/failure
- stuck pending payments
- escrow/release duration
- payout failures

## 15.5 Shipping

- serviceability success
- quote latency
- shipment creation success
- pickup delay
- in-transit duration
- delivery success
- RTO/return ratio
- webhook lag

## 15.6 Communication

- chat initiated
- voice/video call initiation
- connection success rate
- call setup time
- call drop/reconnect rate
- median call duration

## 15.7 AI

- model invocation count
- model/provider error rate
- p95 latency
- fallback count
- confidence distribution
- pricing suggestion coverage
- category prediction correction rate, when feedback is available
- token/cost metrics for LLM-backed workflows

## 15.8 Support

- active users
- active sessions by app version
- top current screens
- top client errors
- top backend errors
- crash-free users/sessions
- support tickets linked to technical error codes

---

## 16. SLOs, SLIs and Alerting

Initial thresholds must be configurable and tuned using production baseline data.

### 16.1 Suggested starting SLOs

| Service indicator | Initial target |
|---|---:|
| Core API availability | 99.9% |
| Core API p95 latency | < 300 ms where business operation permits |
| Search API p95 | < 1 second |
| AI/photo analysis p95 | < 2 seconds for user-facing target where achievable |
| Payment webhook successful processing | >= 99.9% |
| Critical workflow server error rate | < 1% |

### 16.2 Alert severity

**P1 / Critical**

- checkout/payment unavailable
- authentication broadly unavailable
- listing publication broadly unavailable
- data-loss/corruption signal
- sustained high 5xx rate on critical APIs
- RDS unavailable

**P2 / High**

- p95 latency materially breaches SLO
- MSG91/payment-provider/Shiprocket failure spike
- OpenSearch degraded
- Redis unavailable with customer impact
- crash/ANR spike after release

**P3 / Warning**

- moderate latency increase
- elevated retry rate
- capacity trend
- AI fallback usage increase

Use CloudWatch alarms and SNS initially. Add PagerDuty/Grafana IRM later when a formal 24x7 on-call process requires escalation/rotation management.

---

## 17. Alert Context Requirements

Every actionable alert should include or link to:

- environment
- affected service
- metric/SLO breached
- start time
- current value and threshold
- recent deployment version
- relevant CloudWatch dashboard
- trace/log query link when possible
- runbook link

Avoid alerts that require an engineer to manually discover the affected service.

---

## 18. Session Replay Strategy

To control cost and privacy:

1. Start with sampled replay for ordinary sessions.
2. Record higher percentages for critical flows such as sell, checkout and payment where policy permits.
3. Trigger replay for error/exception events when supported.
4. Mask all sensitive inputs and sensitive visual regions.
5. Do not record payment/KYC secret material.
6. Retain replay only for the support/product-analysis period approved by privacy/security.

Recommended initial sampling baseline:

```text
Normal sessions: 5-10%
Critical funnels: 25-50%
Sessions containing actionable errors: 100% where trigger-based capture is available and privacy policy allows
```

These are cost-control starting values, not compliance requirements.

---

## 19. Logging Levels and Policy

### 19.1 Production defaults and semantics

```text
ERROR: enabled
WARN: enabled
INFO: enabled, structured and meaningful
DEBUG: disabled by default
TRACE: disabled
```

Use the levels consistently across Spring Boot and Python:

| Level | JustQlic rule | Examples |
|---|---|---|
| `ERROR` | Operation failed and requires investigation, or an unrecoverable/unhandled exception occurred. | Payment provider failed after retries; database operation failed; unhandled exception. |
| `WARN` | Abnormal but recoverable condition; fallback, retry, degraded mode or suspicious behavior. | Shiprocket retry, AI fallback to manual entry, rate-limit approaching. |
| `INFO` | Important business/system lifecycle event. Do not use for method entry/exit chatter. | `order.created`, `listing.published`, `payment.authorized`, `escrow.released`. |
| `DEBUG` | Internal diagnostic state useful during focused troubleshooting. | Sanitized decision branches, intermediate mapping outcomes. |
| `TRACE` | Extremely detailed execution diagnostics. | Normally disabled in all production environments. |

Dynamic temporary debug logging may be enabled for a narrowly scoped service/correlation workflow through controlled operational configuration, with automatic expiry if implemented. Never enable broad production DEBUG indefinitely.

### 19.2 Canonical JSON log schema

All Spring Boot and Python services must use the same logical log contract. Optional fields may be omitted when not applicable, but field names must not vary between services.

```json
{
  "timestamp": "2026-12-06T09:12:45.327Z",
  "level": "INFO",
  "service": "payment-service",
  "environment": "prod",
  "service_version": "1.4.3",
  "event_name": "payment.authorized",
  "logger": "...",
  "message": "Payment authorized",

  "trace_id": "5af61...",
  "span_id": "81cc...",
  "correlation_id": "ba841...",
  "journey_session_id": "7e238...",

  "user_id": "internal-uuid",
  "listing_id": null,
  "order_id": "internal-uuid",
  "payment_id": "internal-uuid",
  "shipment_id": null,
  "call_id": null,

  "provider": "<configured-payment-provider>",
  "provider_reference": "pay_xxx",
  "duration_ms": 432,
  "status": "SUCCESS",
  "error_code": null,
  "exception_type": null
}
```

Do not invent service-specific aliases such as `corrId`, `requestCorrelation`, `traceId` or `customerId`; use the canonical names.

### 19.3 Message quality rules

- Prefer stable `event_name` + structured fields over parsing message text.
- `message` should be short and human-readable.
- Do not log the same successful event at multiple layers unless each record adds meaningful context.
- Do not log normal method entry/exit at INFO.
- Do not log entire request/response bodies by default.
- Sanitize provider errors before logging.
- Stack traces should appear once at the boundary responsible for handling/reporting the failure, not repeatedly at every layer.

### 19.4 Do not log

- passwords
- OTPs
- authorization headers
- access/refresh tokens
- Aadhaar numbers or images
- bank account/UPI credentials
- full payment provider secrets
- payment card information
- raw KYC payloads
- raw session replay sensitive content
- private call/video content
- full AI prompts/responses where they contain user PII unless explicitly redacted and approved

### 19.5 Audit events are separate

Do not treat application INFO logs as the authoritative audit trail. Security/business-sensitive actions must be written to the dedicated JustQlic audit store with actor, action, target, old/new state where applicable, timestamp, reason, source and correlation/trace references. Examples:

```text
admin.user_suspended
admin.listing_removed
admin.dispute_resolved
payout.bank_details_changed
escrow.manual_release
refund.manual_override
policy.restriction_override
```

CloudTrail remains the source for AWS control-plane activity; the JustQlic audit store is the source for JustQlic business/admin activity.

---

## 20. Retention Baseline

These are operational starting values and must be validated against security, privacy and legal requirements before production.

| Telemetry | Suggested initial retention |
|---|---:|
| CloudWatch application logs | 30 days hot |
| High-value security/audit export | 90-365 days as approved |
| Distributed traces | Provider/default policy with cost review |
| PostHog analytics | Product policy |
| Session replay | 7-30 days depending support need/cost |
| Redis presence | 120-second TTL only |
| k6 test output | Retain release baseline/results |
| Application business audit | Separate business retention policy |

Do not keep telemetry indefinitely by default.

---

## 21. Security and Privacy Controls

### Mandatory

- TLS for telemetry transport.
- Encryption at rest using provider/AWS capabilities.
- IAM least privilege.
- Separate prod/non-prod observability data.
- No production customer data in developer-local telemetry.
- Session replay masking enabled by default.
- Secrets retrieved from AWS Secrets Manager/SSM, never hard-coded.
- CloudWatch/KMS permissions scoped by service and environment.
- Support console access logged.
- Observability links exposed only to authorized support/engineering roles.

### Environment separation

At minimum:

```text
dev
staging
prod
```

Do not send dev/staging events into the production PostHog/Firebase/CloudWatch logical datasets without explicit environment separation.

---

## 22. Cost Controls

1. Sample traces rather than retaining 100% indefinitely.
2. Keep 100% of error traces where practical while sampling successful traffic.
3. Use short CloudWatch log retention for noisy services unless operational needs require more.
4. Never use `user_id`, `order_id`, `listing_id` or `correlation_id` as CloudWatch metric dimensions.
5. Use logs/traces for high-cardinality identifiers.
6. Use PostHog replay sampling/trigger rules.
7. Keep DEBUG disabled in production by default.
8. Exclude static/health-check noise from tracing/logging where safe.
9. Monitor telemetry spend monthly by service and environment.

---

## 23. k6 Load and Performance Testing

k6 should run against staging/pre-production and optionally limited production smoke endpoints.

### Test scenarios

- login/authentication
- home/search
- listing details
- seller photo/listing workflow excluding destructive production actions
- AI analysis endpoint
- offer/negotiation
- checkout pre-payment flow
- payment API mock/sandbox
- shipment quote/serviceability sandbox

### Gates

A release should fail performance validation when agreed SLO thresholds regress materially from the baseline.

Store each release's test summary with:

```text
build/version
commit SHA
test date
scenario
virtual users / arrival rate
p50/p95/p99
error rate
throughput
pass/fail
```

---

## 24. Repository-Level Implementation

## 24.1 Mobile repository — Flutter

Implement:

- `observability/analytics` abstraction wrapping PostHog
- `observability/crash` abstraction wrapping Crashlytics
- `observability/performance` abstraction wrapping Firebase Performance
- `observability/session` for `journey_session_id`
- API interceptor adding correlation/session/app headers
- Implement the interceptor in the project's selected Flutter HTTP client layer (for example Dio/HTTP abstraction); do not couple observability to screen widgets
- navigation listener emitting standardized `screen_viewed`
- privacy masking configuration for replay
- presence heartbeat/navigation updates

Suggested structure:

```text
lib/
  observability/
    analytics.dart
    crash.dart
    performance.dart
    correlation.dart
    presence.dart
    events.dart
    privacy.dart
```

## 24.2 Web repository — React

Implement:

```text
src/observability/
  posthog.ts
  analytics.ts
  correlation.ts
  events.ts
  privacy.ts
```

Add route-change tracking and replay masking.

## 24.3 Backend repository — Spring Boot

Implement:

```text
observability/
  CorrelationFilter
  LoggingContext
  BusinessMetrics
  TelemetryAttributes
  IntegrationTelemetry
```

Add:

- OTel/ADOT auto-instrumentation configuration
- Logback JSON configuration implementing the canonical schema
- `CorrelationFilter` that creates/propagates `correlation_id`, populates/clears MDC and returns `x-correlation-id`
- W3C `traceparent` propagation
- `journey_session_id` propagation
- authenticated `user_id` enrichment from server security context
- MDC/context propagation for `@Async`, `CompletableFuture`, custom executors, schedulers and messaging
- Micrometer technical and business metrics using the approved low-cardinality catalogue
- global sanitized exception handler implementing the exception telemetry workflow
- manual business spans for critical workflows
- machine-queryable `event_name` constants/enums
- separate application business audit writer (not CloudWatch-only)
- Redis presence APIs
- internal support aggregation APIs

## 24.4 AI repository — Python

Implement:

```text
observability/
  tracing.py
  logging.py
  metrics.py
  langfuse_adapter.py
  redaction.py
```

Add OTel instrumentation and Langfuse behind a feature flag/configuration switch. Implement structured JSON logging, `contextvars`-based/request-context correlation propagation, standard error classification, and low-cardinality technical/business metrics consistent with the backend telemetry contract.

## 24.5 Infra repository

Infrastructure as Code should provision/configure:

- CloudWatch log groups and retention
- Application Signals prerequisites
- OTel/ADOT collector deployment
- IAM roles/policies
- CloudWatch dashboards
- CloudWatch alarms
- SNS alarm topics
- CloudTrail configuration per organization/security standards
- RDS/Redis/OpenSearch monitoring
- Secrets/parameters for observability endpoints/tokens
- environment-specific configuration

No secret values may be committed to Git.

---

## 25. Configuration Contract

Use environment/configuration values similar to:

```text
APP_ENV=prod
SERVICE_NAME=listing-service
OTEL_SERVICE_NAME=listing-service
OTEL_EXPORTER_OTLP_ENDPOINT=<collector endpoint>
OTEL_TRACES_SAMPLER=<policy>
POSTHOG_HOST=<host>
POSTHOG_PROJECT_KEY=<secret/config reference>
FIREBASE_PROJECT_ID=<project>
LANGFUSE_ENABLED=false|true
LANGFUSE_HOST=<host>
PRESENCE_TTL_SECONDS=120
LOG_LEVEL=INFO
```

Actual secret material must come from secure runtime configuration.

---

## 26. Standard Error Contract and Exception Telemetry

All APIs must return a stable error code that can also be logged, traced and measured.

Example:

```json
{
  "error": {
    "code": "PAYMENT_PROVIDER_TIMEOUT",
    "message": "Payment confirmation is taking longer than expected.",
    "correlationId": "uuid"
  }
}
```

The user-visible response must not expose stack traces or provider secrets. Support can use the `correlationId` to locate the backend trace/logs.

### 26.1 Required exception workflow

Every handled/unhandled exception at an application boundary must follow one coordinated flow:

```text
Exception
   -> global exception/error handler
   -> classify to stable JustQlic error_code
   -> structured ERROR or WARN log
   -> record exception + ERROR status on active OTel span
   -> increment corresponding low-cardinality error metric
   -> return sanitized API response with correlationId
```

Example for a payment-provider timeout:

```text
PaymentProviderTimeoutException
   -> LOG: event_name=payment.provider_timeout, error_code=PAYMENT_PROVIDER_TIMEOUT
   -> TRACE: payment.authorize span status=ERROR; exception recorded
   -> METRIC: justqlic.payment.failed{provider=<configured-provider>,error_class=timeout} +1
   -> RESPONSE: stable user message + correlationId
```

Do not count the same failure multiple times at controller, service and adapter levels. Define one ownership boundary for the canonical error metric/log record. Lower layers may enrich the active span or rethrow typed exceptions without emitting duplicate ERROR logs.

### 26.2 Error classification

Use stable bounded categories for metrics and alerting, for example:

```text
validation
authentication
authorization
rate_limit
timeout
provider_4xx
provider_5xx
database
search
ai_model
network
internal
```

Detailed provider codes belong in logs/traces, not metric labels if they are high-cardinality.

---

## 27. Deployment / Release Correlation

All backend logs/traces and client analytics/crash reports should contain:

```text
app_version
build_number
service_version
commit_sha
release_id
```

This enables detection of regressions immediately after a deployment.

Create a deployment event/annotation in the monitoring system where supported.

---

## 28. Implementation Phases

### Phase 1 — Foundation

1. Define shared event/schema constants.
2. Implement `journey_session_id` and `correlation_id`.
3. Add W3C trace propagation.
4. Add OTel/ADOT backend instrumentation.
5. Add CloudWatch structured logs.
6. Enable Application Signals/X-Ray.
7. Add baseline CloudWatch dashboards/alarms.

### Phase 2 — Client Experience

1. Add PostHog analytics to Flutter and React.
2. Add session replay with strict masking.
3. Add Crashlytics and Firebase Performance.
4. Implement standard mobile/web screen events.
5. Propagate session/correlation context to APIs.

### Phase 3 — Business-Critical Integrations

Instrument:

1. MSG91 OTP.
2. Provider-agnostic payment/escrow adapters and telemetry contract.
3. Shiprocket.
4. LiveKit.
5. OTP/payment/escrow/shipping/communication dashboards and alarms.

### Phase 4 — Supportability

1. Implement Redis user presence.
2. Create coding-agent backlog story `OBS-US-001: Support Console — Correlated User Troubleshooting`.
3. Implement internal Support Diagnostics APIs and sanitized snapshot contract.
4. Add RBAC roles/permissions for L1, L2, engineering support and support administration.
5. Add the Support Console module to the existing React Admin application.
6. Implement timeline/business-state aggregation and degraded-mode handling.
7. Add approved deep links to PostHog/CloudWatch/X-Ray/Firebase where applicable.
8. Audit every support lookup and diagnostic drill-down.
9. Add automated RBAC, masking, redaction, correlation, degraded-mode and audit tests.
10. Create L1/L2 operational runbook.

### Phase 5 — AI Observability

1. Add AI spans and metrics.
2. Enable Langfuse for applicable AI workflows.
3. Add AI quality/latency/cost dashboards.
4. Apply prompt/response redaction rules.

### Phase 6 — Performance and Operational Maturity

1. Add k6 suites.
2. Define release performance gates.
3. Tune trace/replay sampling based on cost and incident value.
4. Establish SLO review process.
5. Add PagerDuty/Grafana IRM only when formal on-call escalation requires it.

---

## 29. Acceptance Criteria

The implementation is considered production-ready when all of the following pass:

### Correlation

- [ ] A mobile/web transaction can be followed from UI event to backend trace and log.
- [ ] `correlation_id` is returned on API errors.
- [ ] Trace context propagates Spring Boot -> Python AI -> outbound integrations where technically supported.

### Mobile/Web

- [ ] PostHog receives standardized events.
- [ ] Funnels can be built for seller listing and buyer checkout.
- [ ] Session replay works on approved screens.
- [ ] Sensitive screens/fields are masked.
- [ ] Crashlytics receives test crash and non-fatal errors.
- [ ] App version/build is visible in crash and analytics data.

### Backend

- [ ] CloudWatch receives JSON logs from every production service.
- [ ] Application Signals shows service health/topology.
- [ ] Traces show database/cache/search/outbound calls.
- [ ] Critical business operations have manual spans where required.

### Integrations

- [ ] MSG91 request references correlate to internal authentication/OTP transactions without exposing OTP values or raw identifiers.
- [ ] The selected payment/escrow provider, once integrated, correlates provider references to internal payment/order/escrow IDs through the provider-neutral adapter contract.
- [ ] Shiprocket references correlate to internal shipment/order IDs.
- [ ] LiveKit room/session references correlate to user/order/listing context where appropriate.

### Support

- [ ] `OBS-US-001` has been created in the project backlog from Section 14.16 and decomposed by repository/workstream.
- [ ] Authorized support can search by approved user/business identifiers and resolve to internal IDs without forwarding raw PII to observability systems.
- [ ] Support can see whether a logged-in user is active and the current/last known screen.
- [ ] Support can see sanitized recent timeline and relevant listing/order/payment/shipment/call state.
- [ ] `SUPPORT_L2` can see recent `correlation_id`, `trace_id`, stable error code and safe provider reference where available.
- [ ] Support can find recent technical errors without direct unrestricted production access.
- [ ] Support can navigate to approved replay/trace/log evidence from the support workflow.
- [ ] Support APIs enforce RBAC server-side.
- [ ] Restricted secrets/OTP/Aadhaar/payment credentials never appear in Support Console responses.
- [ ] Every lookup and privileged drill-down is audited.
- [ ] Redis/PostHog/CloudWatch/X-Ray dependency failures are shown as degraded states and do not break the entire support view.
- [ ] Support diagnostic traffic is isolated from buyer/seller production request paths.

### Security

- [ ] Telemetry contains no passwords, OTPs, authorization tokens or Aadhaar values.
- [ ] PostHog replay masking has been tested on every sensitive flow.
- [ ] Prod/non-prod data are separated.
- [ ] IAM follows least privilege.

### Logging / metrics implementation

- All Spring Boot and Python production logs conform to the canonical JSON schema.
- `event_name` is present for critical business/system events.
- INFO logs contain lifecycle/business events rather than method-entry noise.
- DEBUG and TRACE are disabled by default in production.
- MDC/context is cleared after each request and propagated across supported async flows.
- Micrometer/OTel metrics expose required technical and business counters/timers.
- High-cardinality IDs are absent from metric dimensions.
- Error handling creates a consistent log + trace exception + metric + sanitized response with one `correlationId`.
- Business/admin audit events are persisted to a dedicated audit store and are not dependent on CloudWatch retention.

### Operations

- [ ] Critical CloudWatch alarms tested.
- [ ] Runbooks linked to alerts.
- [ ] k6 baseline created before go-live.
- [ ] Telemetry cost dashboard/review process exists.

---

## 30. Coding-Agent Execution Order

The coding agent should implement in this order to avoid rework:

```text
1. Shared telemetry naming + event contract
2. Correlation/session IDs
3. Spring Boot OTel + structured logging
4. Python OTel + structured logging
5. ADOT collector + AWS export
6. CloudWatch/Application Signals/X-Ray dashboards
7. Flutter PostHog + Crashlytics + Performance
8. React PostHog
9. MSG91 OTP instrumentation
10. Provider-agnostic payment/escrow telemetry adapters
11. Shiprocket/LiveKit instrumentation
12. Redis presence service
13. Support Console `OBS-US-001`: backend APIs + RBAC + audit + React Admin UI + deep links
14. Langfuse AI instrumentation
15. k6 performance suites
16. Security/privacy validation
17. End-to-end observability acceptance tests
```

The agent must implement one repository/workstream at a time, keep configuration externalized, and add automated tests for correlation propagation, redaction and event emission.

---

## 31. Implementation Guardrails for the Coding Agent

1. Do not add another observability vendor unless an explicit gap is documented.
2. Do not use legacy X-Ray SDK for new instrumentation; use OpenTelemetry.
3. Do not send PII/secrets into analytics, logs, traces or crash tools.
4. Do not record payment/KYC sensitive screens without approved masking.
5. Do not use high-cardinality business IDs as CloudWatch metric dimensions.
6. Do not expose vendor API keys/secrets in mobile/web bundles unless the provider explicitly defines the key as client-safe.
7. Do not let the support UI call AWS/PostHog/Firebase administrative APIs directly from the browser with privileged credentials.
8. All privileged observability lookups must go through authorized backend/internal APIs or safe deep links.
9. All new external calls should produce standardized latency/status/retry telemetry.
10. Payment/escrow observability must remain provider-neutral until a vendor is formally selected; do not introduce provider names into shared metric names or domain contracts.
11. MSG91 secrets must remain backend-only and OTP values/raw user identifiers must never be emitted to telemetry.
12. All telemetry changes require test evidence in staging before production rollout.
13. Support Console functionality is read-only diagnostics by default; do not add refund, payout, escrow release, suspension or other consequential actions without separate approved requirements and authorization design.
14. Support Console must not synchronously query all observability vendors on every page load; prefer core business state + Redis + sanitized diagnostics + deep links, with optional short-retention support projection only if justified.

---

## 32. Design Decision Summary

| Decision | Selected approach | Reason |
|---|---|---|
| Core observability | AWS CloudWatch | Native AWS integration and avoids duplicate SaaS spend |
| Tracing standard | OpenTelemetry/ADOT | Vendor-neutral, AWS-recommended direction |
| Trace backend | X-Ray/Application Signals | AWS-native operational view |
| Product/user journey | PostHog | Strong funnels, behavior analytics and web/mobile replay |
| Mobile crash | Firebase Crashlytics | Mature mobile crash/ANR tooling |
| Mobile performance | Firebase Performance initially | Complements Crashlytics with low complexity |
| Mobile/email OTP | MSG91 | Selected provider for SMS/email OTP; backend-only secret handling and provider-specific telemetry |
| Payment gateway / escrow | TBD behind provider-neutral adapters | Avoids vendor coupling until commercial/functional decision is complete |
| Current-user screen | Redis presence | Near-real-time support need not solved well by historical analytics |
| AI observability | Langfuse selectively | Useful for LLM/AI workflow traces, evaluations and cost |
| Load testing | k6 | Scriptable CI/CD-friendly performance validation |
| On-call vendor | Not initially required | CloudWatch + SNS sufficient until formal 24x7 rotation matures |

---

## 33. Reference Notes for Implementation

Current AWS guidance recommends OpenTelemetry/ADOT rather than introducing new X-Ray SDK instrumentation. CloudWatch Application Signals should be layered on OTel telemetry for service health and SLO monitoring.

CloudWatch RUM now supports mobile applications using ADOT SDKs. It is intentionally **not mandatory in the MVP architecture** because PostHog + Firebase already cover the selected mobile behavior/crash/performance needs. Add CloudWatch RUM only if an AWS-native client-performance view provides a clear operational benefit that justifies duplicate client telemetry.

MSG91 provides OTP APIs/OTP Widget flows for mobile and email identifiers. The implementation must keep MSG91 auth credentials server-side, capture the provider request reference for correlation, and classify OTP verification using the provider result payload as well as the HTTP response.

PostHog supports mobile session replay for Flutter on Android/iOS and provides privacy controls including input/image masking. The implementation must use a Flutter/PostHog SDK version compatible with the project's actual Flutter version rather than pin versions from this document. Sensitive OTP, payment, KYC and credential-entry screens should be explicitly excluded or paused from replay in addition to masking where appropriate.

---

# End of Document

# Low Level Design - Sprint 6A: Deployment & Observability

&
**Product:** ValueX (brand JustQlic)
**Sprint:** Sprint 6A - Deployment & Observability
**Stories Covered:** US-134, US-135, US-136, US-137, US-149, OBS-US-002, OBS-US-003, OBS-US-005 (68 SP, proposed)
**Repos:** valuex-infra (new content), valuex-backend, valuex-ai, valuex-mobile, valuex-web (deployment only), Documents
**Sprint Goal:** Run the platform on AWS in three environments (Dev, Staging, Prod) from Terraform and one deploy pipeline, and make every request, job and provider call traceable.

**Change Log:**

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-09 | First draft, built from the stories, [AWS Deployment Plan v1.0](../HLD/JustQlic_AWS_Deployment_Plan_v1.0.md), [HLD Part 8](../HLD/08-Observability-Supportability.md) and the code as it stands. Product-owner answers of 2026-12-09 are recorded in section 11. Items still open are in section 12 and are not assumed. |
| 0.2 | 2026-12-09 | Budgets set (Prod INR 31,000; Dev and Staging INR 10,000 combined). HLD Part 6, HLD Part 8, the Deployment Plan (section 1.1) and the object-storage decision updated to match. |
| 0.3 | 2026-12-10 | US-134 implementation: prefixing done in a Redis key serializer instead of a `RedisKeys` helper; Lettuce factory honours the SSL property; one ECS cluster per environment; Terraform-generated secrets; see the US-134 plan section 8. |
| 0.4 | 2026-12-10 | US-135 implementation: the property prefix `valuex.media.storage.*` and the `OBJECT_STORAGE_*` variable names stay (no `valuex.storage.s3.*` rename, no fallback period); see the US-135 plan. |
| 0.5 | 2026-12-10 | US-136 implementation: the pipeline logic lives once in reusable workflows and composite actions of `valuex-infra` with thin callers in each service repository; `promote` and `release` call one `_deploy` workflow (target `staging` or `prod`) instead of a separate promote workflow; `deploy-dev` is a job of the CI workflow, not a separate file; the Prod role trusts the `production` environment only and the `v*` tag rule is a GitHub environment setting; role ARNs are built from `NONPROD_ACCOUNT_ID` and `PROD_ACCOUNT_ID` (no per-role variables); the smoke test covers health, public search, listing detail and an optional login (AI health is the ECS health check); the Android application id reaches the code through `ANDROID_PACKAGE` in each config file; see the US-136 plan. |

**Reference Documents:**
- [Sprint-plan.md](../Sprint-plan.md) (Sprint 6A) and [user-stories.md](../user-stories.md) (OBS-US-002, 003, 005; US-134 to US-137, US-149)
- [AWS Deployment Plan v1.0](../HLD/JustQlic_AWS_Deployment_Plan_v1.0.md): environment matrix, Terraform layout, CD workflows, open decisions D-01 to D-16
- [HLD Part 8 - Observability and Supportability](../HLD/08-Observability-Supportability.md), the ValueX version of `JustQlic_Observability_HLD_v2.2.md` (Part 8 wins where they differ; built code wins over both)
- [HLD Part 6 - Security, Deployment, DevOps](../HLD/06-Security-Deployment-DevOps.md) (the Kubernetes sections are replaced by ECS Fargate)
- [CODING_STANDARDS.md](../CODING_STANDARDS.md)

**Precedence rules used in this document:** the built code wins over every document; HLD Part 8 wins over the older HLDs and over Observability v2.2 (metric prefix `valuex.`, services `valuex-backend` and `valuex-ai` with a `module` field, the built error envelope); the Deployment Plan wins for infrastructure, except where section 11 records a product-owner change.

---

## Master Table of Contents

- [1. Overview](#1-overview)
- [2. Database Design](#2-database-design)
- [3. Backend API](#3-backend-api)
- [4. Backend Components](#4-backend-components)
- [5. Mobile](#5-mobile)
- [6. Web and Admin](#6-web-and-admin)
- [7. AI Service](#7-ai-service)
- [8. Infrastructure, Pipelines and Integration Flows](#8-infrastructure-pipelines-and-integration-flows)
- [9. Non-Functional Requirements](#9-non-functional-requirements)
- [10. Testing Strategy](#10-testing-strategy)
- [11. Decisions Taken](#11-decisions-taken)
- [12. Open Items and Blockers](#12-open-items-and-blockers)
- [13. Acceptance Criteria Tally](#13-acceptance-criteria-tally)

---

## 1. Overview

### 1.1 Goals

1. Create the AWS foundation in `ap-south-1` from Terraform (US-134) and deploy Dev.
2. Move media from Cloudflare R2 to Amazon S3 and CloudFront (US-135).
3. Deploy backend, AI, web and admin from one pipeline that builds once and promotes the same image (US-136).
4. Create Staging and Prod, prove backup restore, and record go-live readiness per provider (US-137).
5. Send notification email through SES (US-149).
6. Align backend and AI telemetry to OpenTelemetry, canonical JSON logs and `valuex.` metrics (OBS-US-002); instrument the mobile app (OBS-US-003); add k6 release gates (OBS-US-005).

### 1.2 Story map

```mermaid
graph LR
    US134[US-134 AWS foundation + Dev] --> US135[US-135 S3 + CloudFront]
    US134 --> US136[US-136 CD pipeline]
    US134 --> OBS2[OBS-US-002 Telemetry alignment]
    US134 --> US149[US-149 SES email]
    OBS2 --> OBS3[OBS-US-003 Mobile telemetry]
    US135 --> US137[US-137 Staging + Prod]
    US136 --> US137
    US149 --> US137
    OBS2 --> US137
    US137 --> OBS5[OBS-US-005 k6 gates]
```

Build order: US-134, then US-135, US-136, OBS-US-002 and US-149 in parallel, then OBS-US-003, US-137, OBS-US-005.

### 1.3 Environment summary

| Item | Dev | Staging | Prod |
|---|---|---|---|
| AWS account | `nonprod` | `nonprod` | `prod` |
| Spring profile | `dev` | `staging` | `prod` |
| App tasks | backend, ai, web, admin | same | same |
| Task placement | public subnets, public IP, locked security groups | same | private app subnets, **one NAT gateway** |
| Data stores | shared RDS, ElastiCache (Valkey), OpenSearch with per-environment prefixes (D-10, section 11) | shared | own |
| Log format and level | JSON, INFO | JSON, INFO | JSON, INFO |
| Traces | Application Signals and X-Ray off | X-Ray on, low sampling; Application Signals off | X-Ray and Application Signals on |
| WAF | off | off | on (ALB and CloudFront) |
| Terraform apply | approval required | approval required | approval required |
| Log retention | 7 days | 14 days | 30 days |
| RDS backup retention | 7 days | 7 days | 7 days |
| Domains (nested, D-01 option B) | `dev.justqlic.com`, `api.dev...` | `staging.justqlic.com`, `api.staging...` | `www.justqlic.com`, `api`, `admin`, `media` |

### 1.4 What the code looks like today (verified 2026-12-09)

These facts drive the changes below.

| Area | Finding |
|---|---|
| Storage | `OBJECT_STORAGE_PROVIDER` defaults to `r2`; adapter `CloudflareR2ObjectStorageAdapter`; static keys; path-style on; region `auto`; buckets `{prefix}-listing-media`, `-profile-media`, `-search-input`, `-support-media`, `-evidence`, plus `-listing-variants` (the plan lists five; the code needs six). `MediaAsset.storage_provider` column exists (V10). |
| Redis | `rt:presence:`, `rt:u:` (pub/sub pattern `rt:u:*`) and `rt:ticket:` have **no environment prefix**. No TLS setting in `application.yml`. |
| Search | Alias names come from `valuex.search.index.alias-read/write`; `OpenSearchListingSearchAdapter.FIRST_INDEX = "valuex-listings-v1"` is hard-coded. |
| Provider guards | Payment and courier `mock` are refused outside `dev` and `test`; the photo-search entitlement stub is refused in `prod`. OTP SMS/email, Aadhaar sandbox, address sandbox, Google mock, RTC mock and notification mocks are `matchIfMissing=true` with **no profile guard**. |
| Notification | `EmailNotificationPort`, `MockEmailNotificationAdapter`, `NotificationProviderConfig` (mock beans only). SMS notification has a mock only. |
| Logging | `logback-spring.xml` uses `LogstashEncoder` for `staging,prod`; `dev,default` use text. `application-dev.yml` turns on `show-sql`, SQL DEBUG/TRACE and health details. |
| Actuator | exposes `health,info,metrics,prometheus`; prod: `health,metrics,prometheus`, details never. |
| Scheduling | 35 `@Scheduled` methods in 34 classes (the plan says 27). |
| Dockerfile | `eclipse-temurin:21-jre`, `libvips-tools`, `HEALTHCHECK /actuator/health`, non-root; no OpenTelemetry agent. |
| Mobile | `applicationId "com.valuex.valuex_mobile"` (TODO), debug signing for release, no flavors, config files `dev_*`, `staging`, `prod`; no `posthog_flutter`, Crashlytics or Performance packages. |
| Infra repo | `README.md` and `docs/calls.md` only. Workflows exist as `backend-ci.yml`, `ai-ci.yml`, `mobile-ci.yml`, `web-ci.yml`. `valuex-web` is a "coming soon" page. |
| Migrations | Latest is `V59__photo_match_settings.sql`. This sprint's migration is `V60` (re-check the number at implementation time). |

### 1.5 Dependencies

| Dependency | Owner | Needed by |
|---|---|---|
| AWS Organization, `nonprod` and `prod` accounts, SSO | Product owner | US-134 |
| Hostinger DNS access (manual CNAMEs) | Product owner | US-134, US-137 |
| GitHub organization upgraded to Team | Product owner | US-136 (D-05) |
| Firebase, Google Cloud, OpenAI, LiveKit, MSG91 (DLT), PostHog EU projects per environment | Product owner | US-134, OBS-US-003 |
| SES production access, verified `justqlic.com` | Product owner | US-149, US-137 |
| Payment, escrow and Aadhaar providers | Product owner | US-137 go-live (blocker) |

---

## 2. Database Design

Only two schema changes. All other stories change infrastructure or code.

### 2.1 `V60__email_suppression.sql` (US-149)

```sql
CREATE TABLE email_suppression (
    id              BIGSERIAL PRIMARY KEY,
    email_hash      CHAR(64)     NOT NULL,             -- SHA-256 of the lower-cased address; the address is never stored
    reason          VARCHAR(20)  NOT NULL,             -- BOUNCE_PERMANENT | COMPLAINT
    source_message  VARCHAR(100),                      -- SES message id
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT now(),
    CONSTRAINT uq_email_suppression_hash UNIQUE (email_hash),
    CONSTRAINT ck_email_suppression_reason CHECK (reason IN ('BOUNCE_PERMANENT', 'COMPLAINT'))
);
```

Why a hash: the validation rule says no email address in logs, and the notification module already looks addresses up by value, so a hash lookup is enough. Transient (soft) bounces are not suppressed.

### 2.2 Media provider rows (US-135)

`media_asset.storage_provider` already exists (V10). Existing values `r2` are not migrated by SQL. See section 4.1: the provider name `r2` stays valid and means "S3-compatible store", so no data change is needed unless the product owner wants test objects copied (open item O-14).

### 2.3 Not a database change: presence (OBS-US-003)

Presence is a Redis key `presence:user:{user_id}`, TTL 120 s (HLD Part 8 section 13). No table.

---

## 3. Backend API

### 3.1 `PUT /api/v1/presence/context` (OBS-US-003, added to the story per decision 10)

Authenticated. Stores the current screen context for support. Best effort: a failure never fails the caller.

Request:

```json
{
  "journeySessionId": "b6f3...",
  "currentScreen": "checkout",
  "previousScreen": "cart",
  "listingId": "optional",
  "orderId": "optional",
  "networkStatus": "online"
}
```

Headers: `x-client-platform`, `x-client-version` (from the correlation headers, not the body).

Response `200`: standard success envelope with empty `data`.

Rules:
- `user_id` comes from the authenticated principal only.
- Redis key `presence:user:{userId}` (prefixed per environment, section 4.5), value as in HLD Part 8 section 13 plus `last_seen_at` set by the server, TTL `PRESENCE_TTL_SECONDS` (default 120).
- Screen names are validated against `^[a-z0-9_]{1,64}$`; ids against the existing id format. Invalid input returns `VALIDATION_ERROR`.
- Rate limit: 1 request per second per user through the existing rate limiter; excess returns the standard rate limit error.
- Never read `rt:presence:` (the realtime key is a different key, built in US-130).

Error scenarios: unauthenticated (401, existing code), validation (400), Redis unavailable (logged at WARN, returns `200`; see HLD Part 8 section 13).

### 3.2 Existing endpoints that change behaviour

| Endpoint | Change |
|---|---|
| every response | `X-Correlation-Id` header always present; `metadata.requestId` equals it (OBS-US-002) |
| `/actuator/prometheus` | removed after CloudWatch export is verified (OBS-US-002) |
| `/actuator/health` | unchanged; ALB, ECS and Docker health check; excluded from tracing and logs |

No other API changes.

---

## 4. Backend Components

### 4.1 US-135: S3 storage adapter

Goal: run the existing S3 adapter against real S3 with the task role.

| Change | Detail |
|---|---|
| Rename | `CloudflareR2ObjectStorageAdapter` becomes `S3ObjectStorageAdapter`. Provider value `s3` is the new default; `r2` stays accepted as an alias so existing `media_asset.storage_provider = 'r2'` rows still resolve. Property keys stay `valuex.media.storage.*` and env vars stay `OBJECT_STORAGE_*` (decided at US-135 planning). The download link lifetime is capped at 15 minutes in `MediaStorageProperties`. |
| Credentials | When `OBJECT_STORAGE_ACCESS_KEY_ID` is blank the SDK default provider chain is used (ECS task role). Local development keeps static keys against RustFS. |
| Endpoint | blank in AWS (real S3); `OBJECT_STORAGE_ENDPOINT` set only locally. Region `ap-south-1`; path-style `false` in AWS, `true` locally. |
| Buckets | `justqlic-{env}-listing-media`, `-profile-media`, `-search-input`, `-support-media`, `-evidence`, `-listing-variants`. The suffix list stays as in `MediaAssetService` (code wins over the plan's five). |
| CDN | `MEDIA_CDN_BASE_URL` points at the environment's media CloudFront distribution; listing variants are returned as CDN URLs. |
| Evidence | stays private; reads use presigned GET URLs with a short expiry (existing behaviour; confirm the expiry value in the adapter during implementation and keep it at or below 15 minutes). |
| Upload authorization | presigned PUT as today; expiry unchanged; an expired authorization returns the existing media error code. |
| CORS | set on the upload buckets by Terraform (allowed origins = the environment's web, admin and mobile web-view origins; methods PUT, GET, HEAD; exposed header `ETag`). |

Edge case, existing R2 objects: the product owner must say whether test objects have to be copied (O-14). If yes, a one-off `aws s3 sync` job from R2 (S3-compatible endpoint) to the new bucket is run by hand and recorded in the testing guide; no code is added.

### 4.2 US-149: SES email

New classes in the `notification` module, following the existing hexagonal layout:

| Class | Role |
|---|---|
| `SesEmailNotificationAdapter` implements `EmailNotificationPort` | Sends with the AWS SDK v2 `SesV2Client` using the task role; `ConfigurationSetName` from `valuex.notification.ses.configuration-set`; From address `valuex.notification.ses.from` (default `no-reply@justqlic.com`, decision 12). |
| `EmailSuppressionRepository` | JDBC access to `email_suppression` (section 2.1): `isSuppressed(hash)`, `add(hash, reason, messageId)`. |
| `SesFeedbackPoller` | `@Scheduled` poller of the SQS queue that receives SES bounce and complaint notifications (SES event destination to SNS topic to SQS queue). Parses `Bounce` (permanent only) and `Complaint` and writes suppressions. Deletes a message only after the write succeeds; a poison message goes to the dead-letter queue after 5 receives. Uses `FOR UPDATE SKIP LOCKED` semantics through the unique constraint (insert on conflict do nothing) so two backend tasks are safe. |
| `NotificationProviderConfig` | `@ConditionalOnProperty(valuex.notification.email-provider=ses)` creates the SES beans. |

Behaviour:
- Before sending, `isSuppressed` is checked; a suppressed address is skipped and counted (`valuex.notification.email.suppressed`).
- A failed send is logged with `event_name=notification.email.failed`, the SES error class and no address, then absorbed so it never fails the user action. It follows the existing retry rule of the dispatcher.
- SES sandbox, quota reached or invalid address: SES returns a typed exception; the adapter maps `MessageRejected`, `AccountSuspended`, `SendingPausedException` and `TooManyRequestsException` to bounded error classes (`SANDBOX_OR_REJECTED`, `QUOTA`, `PAUSED`, `THROTTLED`). Quota and throttling retry with backoff; the others do not retry.
- OTP email stays with MSG91 and is not touched.

Provider guard (new, with decision 1): `mock` is accepted only in `dev` and `test`; see 4.6.

New configuration:

```yaml
valuex:
  notification:
    email-provider: ${NOTIFICATION_EMAIL_PROVIDER:mock}        # mock | ses
    ses:
      from: ${SES_FROM_ADDRESS:no-reply@justqlic.com}
      configuration-set: ${SES_CONFIGURATION_SET:}
      region: ${AWS_REGION:ap-south-1}
      feedback-queue-url: ${SES_FEEDBACK_QUEUE_URL:}
      feedback-poll-interval-ms: ${SES_FEEDBACK_POLL_INTERVAL_MS:30000}
```

Library: `software.amazon.awssdk:sesv2` and `:sqs`, same AWS SDK v2 BOM version already used for S3.

#### 4.2.1 As built (US-149, deviations from the design above)

- **Extra types:** the adapter and the poller depend on the `EmailSuppressionStore` port, implemented by `infrastructure/persistence/EmailSuppressionRepository`; `domain/EmailAddressHash` (SHA-256 of the trimmed, lower-cased address) and `domain/SuppressionReason`.
- **Retry:** the dispatcher has no retry rule, so only the SDK's standard retry applies (3 attempts, 2 s per attempt, 5 s in total). The send stays synchronous on the caller's thread. An email that still fails is not sent again; the in-app notification remains.
- **Error classes:** `MessageRejected` is `SANDBOX_OR_REJECTED`, `LimitExceeded` is `QUOTA`, `AccountSuspended` and `SendingPaused` are `PAUSED`, `TooManyRequests` is `THROTTLED`, `BadRequest` is `INVALID_REQUEST`, anything else is `OTHER`.
- **Queue wait:** the poller waits 1 s, not 20 s, because the scheduled jobs share one thread. It reads up to 10 messages every 30 s.
- **Feedback format:** a configuration-set event destination names the type in `eventType` (not `notificationType`), inside the SNS envelope's `Message`.
- **Guard:** `EnvironmentSafetyGuard` (section 4.6) is left to US-137. US-149 refuses the email `mock` outside the `dev` and `test` profiles in `NotificationProviderConfig`, which also refuses an unknown provider name.
- **Mock adapter:** no longer logs the address.
- **Infrastructure:** `NOTIFICATION_EMAIL_PROVIDER=ses` is set for every AWS environment. The ECS service ignores Terraform task definition changes and the pipeline copies the running revision, so the service must be pointed at the new revision once.
- **Suppression removal:** there is no removal path; a corrected mailbox is unblocked by deleting its row.

### 4.3 OBS-US-002: `com.valuex.common.observability`

Package layout from HLD Part 8 section 24.3.

| Class | Responsibility |
|---|---|
| `CorrelationFilter` (order before `JwtAuthenticationFilter`) | Read or generate `x-correlation-id` (UUID if absent or malformed); read `x-journey-session-id`, `x-client-platform`, `x-client-version`; take `trace_id`/`span_id` from the active span; set `user_id` after authentication from the security context only; write MDC; set `X-Correlation-Id` on the response; clear MDC in `finally`. Skips `/actuator/health`. |
| `LoggingContext` | MDC keys and a `Scope` (try-with-resources) for jobs and async work. |
| `ContextPropagation` | A `TaskDecorator` for every `@Async` executor and scheduler, a wrapper for Spring application event listeners, and the search outbox worker and WebSocket handlers copy MDC and OpenTelemetry context. Each scheduled run opens its own correlation id and span (`job.<ClassName>`). |
| `BusinessMetrics` | One place that creates `valuex.*` Micrometer meters with the allowed tags only. |
| `TelemetryAttributes` | Constants for allowed span attributes and tag names; a validator rejects forbidden tag names (HLD Part 8 section 9.8) at registration time. |
| `IntegrationTelemetry` | One helper wrapping every outbound call: opens a span per attempt, records `valuex.external.api.duration` and `valuex.external.api.error` with `provider`, `operation`, `status` tags, retry count, and one final-outcome metric per call (edge case: retries give one metric, many spans). Used by MSG91, Shiprocket, LiveKit, FCM, Google sign-in, AI gateway, OpenSearch, and the payment and escrow ports (provider-neutral names, no vendor name). |
| `EventNames` | Lowercase dot-separated constants. |
| `Redaction` | Masks mobile numbers, emails, tokens, OTPs, Aadhaar values; used by the log encoder's message converter and by span attribute setters. |

Error contract: `GlobalExceptionHandler` becomes the single owner of exception telemetry: one classified log line, `span.recordException`, one `valuex.api.error.count` increment, then the unchanged envelope. Lower layers that today log the same exception at ERROR are changed to rethrow without logging (list produced by a search for `log.error` next to a `throw`; each change is recorded in the metric and log inventory, section 10.4). `AuditInterceptor` keeps timing and no longer sets the correlation header.

Logging:
- `logback-spring.xml` gets one JSON appender in the canonical schema: `timestamp`, `level`, `service`, `module`, `environment`, `service_version`, `event_name`, `logger`, `message`, `trace_id`, `span_id`, `correlation_id`, `journey_session_id`, `user_id`, business ids, `provider`, `provider_reference`, `duration_ms`, `status`, `error_code`, `exception_type`.
- Selection no longer depends only on the Spring profile (decision 4): a property `LOG_FORMAT` (`json` or `text`) picks the appender; the default is `text` for `default` and local `dev`, and the ECS task definitions set `LOG_FORMAT=json` and `LOG_LEVEL=INFO` for every AWS environment. Because `dev` is also the profile used in AWS Dev, the task definition additionally sets `SPRING_JPA_SHOW_SQL=false` and `LOGGING_LEVEL_ORG_HIBERNATE_SQL=INFO` (and the same for `...BASIC_BINDER`) to override `application-dev.yml`.
- `module` is derived from the root package segment after `com.valuex.` (for example `com.valuex.shipping...` gives `shipping`) by a converter, so no per-class change is needed.
- Production root level stays `WARN` in `application-prod.yml` with `com.valuex` at `INFO`. HLD Part 8 section 18 says INFO as the default; the built value is kept (code wins) and recorded in section 11.

Metrics:
- Micrometer registry exported through the OpenTelemetry SDK (OTLP to the ADOT sidecar). `micrometer-registry-prometheus` and the `prometheus` actuator exposure are removed after CloudWatch export is verified in Staging.
- Rename: the full old-to-new inventory is generated into `valuex-backend/docs/observability/metric-inventory.md` (columns: old name, new name, tags, owner module, LLD that defined it). Names follow HLD Part 8 section 9.7: each old name gains `valuex.` and loses a `_total` suffix. The rename is mechanical and done in the classes that register them (cart, checkout, payment, order, listing, search, shipping, chat, negotiation, realtime, photo search). Dashboards use both names for one release (edge case: mixed names during the changeover) through CloudWatch metric math; no code alias is kept.
- Allowed tags only: `environment`, `service`, `module`, `provider`, `operation`, `status`, `http.method`, normalised `http.route`, `category_group`, bounded error classes. A unit test fails the build if a forbidden tag name is registered.

Tracing:
- OpenTelemetry Java agent (ADOT distribution) added to the image as `/opt/otel/aws-opentelemetry-agent.jar` and enabled with `JAVA_TOOL_OPTIONS=-javaagent:...`; no legacy X-Ray SDK. Auto-instruments HTTP, JDBC, Redis, OpenSearch client, async.
- Manual spans (HLD Part 8 section 9.3) through a thin `Spans` helper: `listing.create`, `listing.publish`, `listing.ai_suggest`, `search.execute`, `photo_search.execute`, `checkout.start`, `payment.create`, `payment.webhook_process`, `escrow.release`, `shipment.quote`, `shipment.book`, `shipment.webhook_process`, `rtc.room_create`, `notification.send`, `support.lookup`.
- Sampling (environment variable `OTEL_TRACES_SAMPLER`): Dev `parentbased_traceidratio` 0.25, Staging 0.10, Prod 0.05 plus always sample errors. These starting values are mine and are open to change (O-10).
- `traceparent` and `x-correlation-id` are added to outbound calls to valuex-ai and providers; an invalid inbound `traceparent` starts a new trace.

Dockerfile changes (backend): copy the agent jar, add `OTEL_*` defaults, keep non-root and the health check. The agent jar version is pinned in the Dockerfile as an `ARG`.

#### 4.3.1 As built (OBS-US-002, deviations from the design above)

The design above is kept; these points record where the implementation differs, and why.

- **Health checks:** `CorrelationFilter` always sets `X-Correlation-Id`, also on `/actuator/health` and `/api/v1/health`. For those two paths only, it opens no logging context (no logs, no span attributes). The agent's health spans are dropped by the collector (section 8.4).
- **Allowed metric tags:** the allowed list is the HLD list plus the small fixed sets the existing meters already use (`reason`, `outcome`, `mode`, `type`, `action`, `result`, `source`, `channel`, `target`, `event`, `event_type`, `viewer`, `role`, `filter`, `job`, `pass`, `state`, `plan`, `direction`, `payment_option`, `key`, `actor`) plus `error_class`. Ids and free text are prohibited (`TelemetryAttributes.FORBIDDEN_TAGS`). `TelemetryMeterFilter` enforces it on every `valuex.*` meter at registration: a refused meter is reported once and ignored, so a wrong tag never breaks a request. `communication.evidence.reads` lost its administrator-id tag (unbounded).
- **`BusinessMetrics` and the rename:** `BusinessMetrics` creates the meters this story adds (`valuex.api.error.count`, `valuex.external.api.duration|error|retries`). The existing business meters keep their `MeterRegistry` call sites with the new literal names; the filter holds them to the same rules, and `MetricInventoryTest` compares the code to `metric-inventory.md`. A facade for all 136 existing meters was not built because it would have changed about 70 classes and their tests for no extra guarantee.
- **Metric export:** Micrometer meters leave as OTLP to the ADOT sidecar through `micrometer-registry-otlp`. The registry bean is defined in `ObservabilityConfig` and switched on by `management.otlp.metrics.export.enabled` (`VALUEX_METRICS_OTLP_ENABLED` on AWS), with `url` and `step` from the same prefix and the resource attributes (`service.name`, `deployment.environment`, `service.version`) from `valuex.observability.*`. It is defined by the application because Spring Boot 4.2 creates its own OTLP registry only when a separate `spring-boot-opentelemetry` module is on the classpath; without this bean the export was silently off (found when the built image was run against a local OTLP receiver, 2026-12-10, and covered by `OtlpMetricsExportTest`). The agent exports traces only (`OTEL_METRICS_EXPORTER=none`), so the HTTP metrics are not reported twice. Every meter carries the common tags `service` and `environment`.
- **Scheduled jobs:** `JobObservationHandler` (an observation handler for Spring's scheduled-task observations) opens the per-run correlation id and the `job.<ClassName>` span. A `TaskDecorator` could not do it because Spring decorates the executor's future task, which hides the job class. The agent's own scheduling spans are switched off (`OTEL_INSTRUMENTATION_SPRING_SCHEDULING_ENABLED=false`). `@Async` executors (`taskExecutor`, the push executor, Boot's application executor) use `ContextPropagation.executorDecorator()`. Application event listeners run on the publishing thread, so they inherit the context; a test proves it. WebSocket: every frame, connect and close opens its own context with the session's user.
- **Logs:** the canonical JSON comes from `CanonicalLogLayout` (a Logback layout), not from the Logstash encoder. `LOG_FORMAT` (`json` or `text`) picks the appender; the default is `json` for the staging and prod profiles and `text` otherwise. `LOG_LEVEL` sets the level of `com.valuex` in `application.yml` and `application-dev.yml` (default `DEBUG` for local runs). Third-party loggers have `module` = `platform`. A structured event adds only canonical fields (`LoggingContext.info|warn|error` with an `EventNames` constant); an unknown key is dropped. Messages and stack traces pass through `Redaction`.
- **Exception workflow:** `ApiErrorTelemetry` (called by `GlobalExceptionHandler` and the 401 entry point) writes the one log line, the one span event and the one `valuex.api.error.count`. A client error (4xx) records the exception type only on the span, never its message, because the message can echo what the user typed. Duplicate ERROR logs removed: `RealtimeTicketService` (the cause now travels with the 503), `ShiprocketTokenManager`, and the two Aadhaar provider errors (now a warning with the exception class only). `Msg91AccessTokenAdapter` no longer logs an ERROR next to its throw.
- **Integrations:** `IntegrationTelemetry` is used directly by MSG91 verification, Google sign-in and address adapters, Shiprocket (next to the renamed `valuex.shipping.partner.call`), LiveKit and the AI gateway clients. The payment, escrow, push (FCM) and OpenSearch ports are wrapped by `IntegrationInstrumentation` (a post-processor, matched by class name) so the adapters are untouched; payment and escrow report as `payment` and `escrow`, no vendor. A call that does not succeed also writes one `integration.call_failed` warning.
- **Spans:** `Spans` wraps `listing.create`, `listing.publish`, `listing.ai_suggest`, `search.execute`, `photo_search.execute`, `checkout.start`, `payment.create`, `payment.webhook_process`, `escrow.release`, `shipment.quote`, `shipment.book`, `shipment.webhook_process`, `rtc.room_create` and `notification.send`. `support.lookup` is not built: the support console is OBS-US-001. A failing span is marked as an error without an exception event; the owner of the workflow (the handler, or the job observation) records it once.
- **Removal gate:** `prometheus` is still in `management.endpoints.web.exposure` and the Logstash dependency is still in the pom. The registry for it is not on the classpath, so `/actuator/prometheus` never answered; both are removed in the final removal change once the Dev check (section 8.4) passes.

### 4.4 Scheduled-job audit (US-137)

The plan and the story require every `@Scheduled` job to be safe with two or more backend tasks. The code has 35 scheduled methods. Evidence from the code today (row locks or `SKIP LOCKED` in the job or its repository):

| Evidence found | Jobs |
|---|---|
| `SKIP LOCKED` or row lock found in job or its repository | CallWatchdogJob, MediaVariantJob (queue), ChatImageOriginalCleanupJob, NegotiationExpiryJob / AgreementExpiryJob (negotiation repository), OrderAutoConfirmJob, PayAtPickupNoShowJob, SearchIndexWorker (outbox), PickupSlaJob, TrackingStaleJob, ShipmentEventJob (event store), CartItemExpiryJob / CheckoutExpiryJob / CheckoutRecoveryJob (cart and checkout repositories) |
| **No evidence found; must be audited** | SuspendedAccountAutoLiftJob, CommunicationHoldReconciliationJob, CommunicationInactivityJob, CommunicationRetentionJob, ContactAttemptRetentionJob, EscrowLedgerReconciliationJob, ListingExpiryJob, ListingRecoveryJob, NotificationRetentionCleanupJob, PushTokenCleanupJob, PaymentReconciliationJob, SavedListingRetentionJob, PhotoSearchCleanupJob, SavedSearchAlertJob, SearchReconciliationJob, SearchIndexWorker reconcile cron, NdrTimeoutJob, ShipmentBookingJob, ShipmentEventRetentionJob, ShipmentTrackingPollJob |
| Per-instance by design | `LocalSessionRegistry` cleanup (each task cleans its own sessions) |

This table is a starting point from a text search only; it is not a code review. US-137 produces the real audit as `valuex-backend/docs/scheduled-jobs.md` with one row per job: idempotent yes/no, lock mechanism, effect of two concurrent runs, fix. Each "No evidence" job gets either a lock (`FOR UPDATE SKIP LOCKED` on its work query, or `pg_try_advisory_xact_lock(<job id>)` around the run) or a documented reason it is idempotent, and an integration test that runs two instances against one Testcontainers database. Jobs that call providers (payment reconciliation, shipment booking, tracking poll) are the highest risk because a duplicate run can create a duplicate provider call.

Until the audit is closed, Prod stays at one backend task (autoscale ceiling 1). This is part of the US-137 go-live checklist.

### 4.5 Environment isolation prefixes (decision 3)

Needed because Dev and Staging share one Redis and one OpenSearch.

| Store | Change |
|---|---|
| Redis | New property `valuex.redis.key-prefix` (env `REDIS_KEY_PREFIX`, default empty so local and tests are unchanged). A key serializer (`PrefixedStringRedisSerializer`) on both Redis templates and the Spring cache name prefix add it to every key and pub/sub channel: `rt:presence:`, `rt:u:` (the subscriber pattern becomes `{prefix}rt:u:*`), `rt:ticket:`, the new `presence:user:`, and any other key found by searching `StringRedisTemplate` and `RedisTemplate` call sites (rate limiters, idempotency, OTP counters, ticket stores). Serializer, config and Testcontainers tests prove isolation. AWS values: `dev:` and `staging:`; Prod is empty or `prod:` (prefix applied in all three for symmetry: `dev:`, `staging:`, `prod:`). |
| OpenSearch | `FIRST_INDEX` becomes `${valuex.search.index.name-prefix}valuex-listings-v1`. Aliases already come from properties, so only values change: AWS env var `SEARCH_INDEX_PREFIX` = `dev-` or `staging-` or `prod-`, applied to the index name, both aliases and the photo-search or other indices if any are named in code (a search of `"valuex-` literals finishes the list). The reindex job creates new generations under the same prefix. |
| Database | Separate databases `justqlic_dev` and `justqlic_staging` on the shared RDS instance (already in the plan). |
| S3 | Separate buckets per environment. |

### 4.6 Provider startup guard (decision 1 and 2)

Today only payment and courier mocks are guarded. New: `EnvironmentSafetyGuard` runs at startup (an `ApplicationRunner`, ordered first) and, when the active profile is `prod`, **fails startup** if any of these is active: OTP SMS or email `mock`, Aadhaar `sandbox`, address `sandbox`, Google `mock`, RTC `mock`, notification email `mock`, notification SMS `mock`, photo-search entitlement stub, shipping `stub` or `mock`, payment `mock`, any `/api/v1/dev/**` controller bean. The failure message lists every offending setting by name (no values). For `staging` it refuses `mock` for the same list except payment, Aadhaar and shipping `stub` (decision 5 and D-07, see 12).

Because only a sandbox Aadhaar adapter, no live payment provider and no real SMS notification adapter exist, **this guard makes Prod unable to start until those are built or switched off**. That is intended and is the go-live blocker list in US-137:
- Aadhaar: choose provider (D-06). Interim: a `disabled` mode that hides the verification step is not designed here; it needs a product decision (O-3).
- Payment and escrow: `PAYMENT_PROVIDER` empty today; `CHECKOUT_ENABLED=false` keeps checkout off. The guard accepts empty payment provider only when `CHECKOUT_ENABLED=false`.
- Notification SMS: new mode `disabled` (no adapter sends; the dispatcher skips the SMS channel and records `skipped`). Added to `NotificationProviderConfig`.

New `disabled` mode also added for OTP-independent items only where listed. No other mode is added.

### 4.7 Health and graceful shutdown

- ECS and ALB health check path `/actuator/health`, expecting `200`. Liveness and readiness are kept the same endpoint; if a later need appears, enable `management.endpoint.health.probes.enabled` (not now).
- `server.shutdown=graceful` and `spring.lifecycle.timeout-per-shutdown-phase=30s` so a deploy drains requests; ECS `stopTimeout` 35 s. WebSocket clients reconnect (existing behaviour, plan section 9.4). Confirm both settings in `application.yml` during implementation; add them if absent.

### 4.8 Secrets and internal keys

`VALUEX_INTERNAL_API_KEY`, `AI_GATEWAY_API_KEY` and `SEARCH_INTERNAL_API_KEY` become persistent secrets per environment (plan W7). The task definition injects them from Secrets Manager `valueFrom`. No code change beyond confirming the backend and AI read the same variable names.

### 4.9 Redis TLS and OpenSearch TLS (plan W3)

- `spring.data.redis.ssl.enabled=${REDIS_SSL_ENABLED:false}`; ElastiCache in-transit encryption is on in AWS, so the task sets `REDIS_SSL_ENABLED=true`. The auth token is `REDIS_PASSWORD`.
- OpenSearch uses HTTPS URIs and basic auth from `OPENSEARCH_URIS/USERNAME/PASSWORD`; no code change is expected. A smoke test in Dev verifies connection to the managed domain.

---

## 5. Mobile (`valuex-mobile`)

### 5.1 US-136 (mobile part): flavors and per-environment builds

| Item | Design |
|---|---|
| Application ids (decision 20) | Prod `com.justqlic.app`; Dev `com.justqlic.app.dev`; Staging `com.justqlic.app.staging`. The current `com.valuex.valuex_mobile` is replaced (the TODO in `build.gradle`). The Prod id cannot change after the first store release. |
| Flavors | Android product flavors `dev`, `staging`, `prod` in `android/app/build.gradle(.kts)`, each with its own explicit `applicationId`, app label (`resValue app_name`) and a flavor source set `android/app/src/<flavor>/google-services.json` (git-ignored, written from a CI secret) for that environment's Firebase project. Every Android `flutter run` and `flutter build` names a flavor. `pubspec.yaml` sets no `default-flavor`, because Flutter applies it to iOS too, which has no flavor schemes. |
| Signing | Release builds use an upload keystore read from `android/key.properties` or the environment (`ANDROID_KEYSTORE_PATH`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`); debug signing for release is removed and a release build without a keystore stops with a message. |
| Config | `config/dev.json`, `config/staging.json`, `config/prod.json` replace the AWS-facing use of `dev_*` files (the local `dev_android`, `dev_device`, `dev_ios`, `dev_local` files stay for local work). Keys: `API_BASE_URL`, `ENV`, `ANDROID_PACKAGE` (the flavor's application id, used for the Google Places key restriction header), Google client ids, MSG91 widget id and token, `POSTHOG_HOST`, `POSTHOG_PROJECT_KEY`, `FIREBASE_*`. `staging.json` placeholder URL replaced by the Staging API host. Staging uses real MSG91 and Google sign-in; Aadhaar flow follows O-3 and D-07 (section 12). |
| Build | `flutter build apk --flavor <env> --dart-define-from-file=config/<env>.json` (and `appbundle` for Prod). |
| Scope | Android only in this sprint (story text). iOS flavors, schemes and Firebase files are not designed here; no decision has been given (O-12). |

### 5.2 OBS-US-003: telemetry module `lib/observability/`

Everything sits behind interfaces so a failure never blocks a user action. Initialisation failures are caught and logged; every call is `unawaited` and wrapped.

| File | Purpose |
|---|---|
| `observability_service.dart` | Facade: `init(env)`, `identify(userId)`, `reset()` (on logout), `track(event, props)`, `screen(name)`, `recordError(e, st)`. Holds the three adapters. |
| `adapters/posthog_adapter.dart` | `posthog_flutter` with host from config (EU Cloud, decision 11) and project key. Identity is the internal user id only; `reset()` on logout. |
| `adapters/crashlytics_adapter.dart` | `firebase_crashlytics`: fatal errors via `FlutterError.onError` and `PlatformDispatcher.onError`; non-fatal `recordError`; custom keys `app_version`, `build_number`, `screen`, `journey_session_id`, `correlation_id` (no PII). |
| `adapters/performance_adapter.dart` | `firebase_performance` traces for: cold start, login, home feed, listing image upload, AI listing generation, search results, photo search, listing details, checkout, payment confirmation, shipment tracking. |
| `correlation_interceptor.dart` (in `lib/core/network`) | Dio interceptor adding `x-correlation-id` (new UUID per request), `x-journey-session-id`, `x-client-platform`, `x-client-version`. Stores the last correlation id for Crashlytics. |
| `journey_session.dart` | Generates `journey_session_id` on app start or after 30 min in background. |
| `screen_observer.dart` | `NavigatorObserver` for go_router emitting `screen_viewed` with `screen_name`, `previous_screen`; screen names come from route names (a route without a name is `unknown`). |
| `presence_reporter.dart` | Calls `PUT /api/v1/presence/context` on foreground, screen change, major workflow change, a 60 s heartbeat while foregrounded; best effort, no retry queue, skipped offline. |
| `event_names.dart` | The taxonomy from HLD Part 8 section 8.1 (`app_started`, `user_login_*`, `otp_*`, `screen_viewed`, listing, search, chat, offer, cart, checkout, payment, shipment, support events). Features call `track` with a constant. |

Packages (pin the latest compatible versions at implementation time and record them in `pubspec.yaml`): `posthog_flutter`, `firebase_crashlytics`, `firebase_performance`. `firebase_core` ^4.15.1 is already present.

Session replay: **off in this sprint** (decision 11: EU Cloud, replay waits for privacy approval, O-5). The adapter contains the masking hooks so that enabling replay later is a configuration change: default mask all text inputs and images; screens that stay unmasked-forbidden (always paused): login and OTP, Aadhaar and identity, addresses, bank and payout, payment, support evidence, anything showing IDs or money. Screens added later without a rule are masked by default.

Privacy rules: no mobile number, email or other PII in events, properties or crash keys; a unit test runs every event builder through a PII detector.

Offline: events queue inside the PostHog SDK; nothing blocks. Logout: `reset()` clears the PostHog identity and the Crashlytics user id.

Tests (target above 90 percent for the module): interceptor adds the four headers; journey session rotates; observer emits `screen_viewed`; presence skipped when offline; each adapter swallows exceptions; logout resets identity; PII detector over all events; flavor config load.

---

## 6. Web and Admin

Decision 9 and 4: the React web and admin apps are not built yet (`valuex-web` is a "coming soon" page), but their deployment is planned now, and **they run on servers** (not static hosting). This replaces the static S3 plus CloudFront design of the plan (D-04 resolved to containers on Fargate).

### 6.1 Deployment design

| Item | Design |
|---|---|
| Services | Two Fargate services per environment: `web` and `admin`, each its own image, ECR repository (`justqlic-web`, `justqlic-admin`), log group and task role. |
| Task size | 0.25 vCPU / 0.5 GB to start (a starting value; revisit once the apps exist, O-8). One task in Dev and Staging; Prod starts at one, scales to two. |
| Routing | The shared ALB gets host-based rules: `www` and apex redirect target to `web`; `admin` host to `admin`; `api` host to `backend`. CloudFront sits in front of `web` and `admin` with the ALB as origin, and adds a secret header `X-Origin-Verify` (random value in Secrets Manager) that the ALB listener rule requires, so the ALB cannot be used directly to bypass CloudFront or WAF. |
| Runtime config | Environment variables on the task (`API_BASE_URL`, `ENV`, `POSTHOG_HOST`, `POSTHOG_PROJECT_KEY`). The image is identical in every environment (build once). |
| Health | The platform needs a health URL on each app. The framework is not chosen, so the contract is: `GET /healthz` returns `200` quickly without calling the backend; the container port is `WEB_PORT`/`ADMIN_PORT` (defaults 3000 and 3001). These are parameters in Terraform and are confirmed when the apps exist (O-8). |
| CI | `web-ci.yml` builds the container image and pushes it to ECR through the same `build-image` workflow as the backend; `deploy-dev` renders and registers a task definition; `promote` moves the same digest. |
| Cache | CloudFront caches hashed static assets (`/assets/*`, long TTL) and does not cache HTML or API-like paths by default. |
| Security | WAF (Prod) in front of CloudFront; security response headers policy (HSTS, X-Content-Type-Options, frame options, referrer policy); admin additionally restricted by the application's own RBAC. IP allow-listing for admin is not designed (not requested). |

Out of scope now: building the web and admin apps (US-147), web analytics (OBS-US-006). The Terraform module `ecs-service` is reused, so the work in this sprint is the two service definitions, the ALB rules, the CloudFront distributions and the pipeline jobs, validated with a placeholder container that answers `/healthz`.

### 6.2 What is not decided

The React framework and its server (for example a Node server) are not named in any document. Port, health path and start command are therefore parameters. This is an open item (O-8).

---

## 7. AI Service (`valuex-ai`)

OBS-US-002 for Python (FastAPI). Code under `app/observability/`.

| File | Purpose |
|---|---|
| `tracing.py` | OpenTelemetry SDK with OTLP exporter to the ADOT sidecar; FastAPI, `httpx` and `requests` instrumentation; W3C `traceparent` extract from the backend call. `OTEL_SERVICE_NAME=valuex-ai`. |
| `logging.py` | JSON formatter in the canonical schema; `contextvars` carry `correlation_id`, `journey_session_id`, `trace_id`, `span_id`, `user_id` (the backend passes `x-correlation-id`; the AI service never trusts a client `user_id`). `service=valuex-ai`, `module` = `ai` plus the router name. |
| `metrics.py` | OpenTelemetry metrics with the `valuex.ai.*` prefix. The `ai_listing_*` family is renamed to `valuex.ai.listing.*` (the inventory file lists each). Success and failure map to the HLD names `valuex.ai.analysis.success` and `valuex.ai.analysis.failure`. Allowed tags: `model`, `operation`, `status`, `cascade_step`. |
| `redaction.py` | Redacts prompts, images, phone numbers and e-mail addresses from logs and attributes. |
| `langfuse_switch.py` | Reads `LANGFUSE_ENABLED` (default `false`); when false nothing is imported or called. The adapter itself is OBS-US-004, not scheduled. |
| `middleware.py` | Sets contextvars from headers, returns `x-correlation-id`, skips `/health`. |

Removed once CloudWatch export is verified: `prometheus_client`, the `/metrics` mount and the old JSON formatter.

As built (OBS-US-002): the code is in `app/observability/` (`context`, `middleware`, `tracing`, `logging`, `redaction`, `metrics`, `langfuse_switch`, `setup`). `valuex-ai/docs/observability/metric-inventory.md` lists every old and new name. Decisions: `ai_listing_*` becomes `valuex.ai.listing.*` and `ai_photo_search_*` becomes `valuex.ai.photo_search.*`, with `_total` dropped; the label `tier` becomes `cascade_step`, `outcome` becomes `status`, and token direction moves into the name (`...tokens.input`, `...tokens.output`); the allowed tags are `model`, `operation`, `status`, `cascade_step` plus the fixed sets `reason`, `served_tier`, `reference_tier` and `agrees`. Until the removal gate passes the service writes both the old Prometheus meters and the new OpenTelemetry ones (each legacy line is marked `# legacy-prometheus`). `/health` is answered with the correlation header but produces no log, span or context. The middleware turns an unhandled error into the plain 500 with the header and one error log. An exporter wrapper masks secrets in the attributes of auto-instrumented spans too. `requests` is not instrumented because the service does not use it directly.

Spans: `ai.listing.analyze`, `ai.model.call` (attributes `ai.model`, `ai.operation`, `integration.retry_count`), one per attempt; photo search gateway calls similarly. No raw prompts or image bytes in attributes.

Deployment: runs as its own Fargate service with an ADOT sidecar, no public listener, reachable only from the backend security group through Service Connect (the name is `valuex-ai`, matching `AI_GATEWAY_BASE_URL`).

---

## 8. Infrastructure, Pipelines and Integration Flows

### 8.1 Terraform (US-134, US-137)

Repository layout is the plan's section 7.1, with two additions for decision 9 (`modules/ecs-service` is reused for web and admin; the `edge-web` module changes from S3 origins to an ALB origin for web and admin and keeps an S3 origin for media). Conventions: Terraform 1.11 or newer, `use_lockfile = true`, state bucket per account `justqlic-tfstate-<account-id>`, mandatory tags, pinned providers, `fmt`, `validate`, `tflint` and `checkov` in CI.

**Stacks and apply order:** bootstrap, network, data and storage, ecr, ecs-cluster, edge-api, secrets, edge-web, ecs-service (backend, ai, web, admin), observability, github-oidc.

| Component | Settings that differ from or add to the plan |
|---|---|
| Network (Prod) | Own VPC `10.20.0.0/16`, 2 public subnets (ALB, NAT), 2 private app subnets, 2 private data subnets, **one NAT gateway** (decision 15). VPC endpoints for S3 (gateway, free). Dev and Staging: shared `nonprod` VPC `10.10.0.0/16`, tasks in public subnets with public IPs and locked-down security groups (plan section 7.3). |
| RDS | PostgreSQL 16, `db.t4g.micro` (nonprod, shared, two databases) and `db.t4g.small` (Prod), 50 GB gp3 Prod, backups 7 days, deletion protection and final snapshot in Prod, `rds.force_ssl=1`, managed master secret. Dev and Staging stopped on a schedule. |
| Cache | **ElastiCache for Valkey** (decision 22), `cache.t4g.micro`, encryption at rest and in transit, auth token in Secrets Manager, no replicas. The engine is wire-compatible; the backend needs only the SSL flag (4.9). |
| OpenSearch | 2.17, `t3.small.search`, VPC domain, fine-grained access control, HTTPS only, daily snapshot. |
| Fargate | Dev and Staging: backend 0.5 vCPU / 1 GB, ai 0.25 / 0.5, web and admin 0.25 / 0.5, one task each, scheduled. Prod: backend 1 vCPU / 2 GB, ai 0.5 / 1, web and admin 0.25 / 0.5, one task each at launch, backend scales to two only after the job audit (4.4). ADOT sidecar 0.25 vCPU / 0.5 GB is added to backend and ai (counted in the cost table). |
| ALB | Nonprod: one shared ALB, host rules. Prod: own ALB. HTTPS only, idle timeout above the realtime ping interval (confirm the interval in the realtime gateway, plan section 2), health check `/actuator/health` for backend. |
| CloudFront | Distributions per environment: `web`, `admin` (ALB origin), `media` (S3 origin with Origin Access Control; evidence and search-input buckets are never exposed). Certificates in `us-east-1`. One wildcard certificate per environment (D-01 option B). |
| WAF | Prod only (decision 19): AWS managed core and known-bad-inputs, IP reputation, rate rule. Count mode first, block after a soak. |
| SES | Domain identity `justqlic.com`, DKIM, MAIL FROM subdomain, configuration set, event destination to SNS then SQS (4.2) with a dead-letter queue. |
| Secrets | Containers only; values entered by hand. List per environment from plan section 8, plus `INTERNAL_API_KEY`, `AI_GATEWAY_API_KEY`, `SEARCH_INTERNAL_API_KEY`, `ORIGIN_VERIFY_HEADER`, `POSTHOG_PROJECT_KEY` for the web apps. |
| Budgets | Per account with 50, 80 and 100 percent alerts and Cost Anomaly Detection. Prod ceiling raised (decision 16, section 9.3). |

Domains (D-01 option B): Prod `www.justqlic.com`, `api.justqlic.com`, `admin.justqlic.com`, `media.justqlic.com`; Staging `staging.justqlic.com`, `api.staging...`, `admin.staging...`, `media.staging...`; Dev under `dev.justqlic.com`. The apex `justqlic.com` and `justqlic.in` redirect to `www.justqlic.com` with Hostinger's redirect (no ALIAS at the apex). Terraform outputs the exact CNAME list; they are added by hand (plan section 5).

### 8.2 Terraform pipeline (decision 7)

| Event | Action |
|---|---|
| Pull request | `fmt`, `validate`, `tflint`, `checkov`, `plan` per changed stack, posted as a comment |
| Merge to `main` | `plan`, then `apply` **after approval for Dev, Staging and Prod** (GitHub Team environments with required reviewers: `infra-dev`, `infra-staging`, `infra-prod`) |

This changes the plan's section 9.5, which auto-applied Dev and Staging. The plan document is updated (section 11, change record).

### 8.3 CD flow (US-136)

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub Actions
    participant ECR as ECR (nonprod)
    participant ECS as ECS Dev
    participant PO as Approver
    participant ECRP as ECR (prod)
    participant ECSP as ECS Prod
    Dev->>GH: merge to main
    GH->>GH: CI: build, test, Sonar, dependency scan
    GH->>ECR: build image once, Trivy scan, push sha-<commit>, SBOM
    GH->>ECS: deploy-dev: register task definition, update service
    ECS-->>GH: steady state or circuit-breaker rollback
    GH->>ECS: smoke test
    Dev->>GH: promote (staging, image_sha)
    GH->>PO: approval (Staging environment)
    GH->>ECS: deploy Staging with the same digest, smoke, regression
    Dev->>GH: push tag vX.Y.Z
    GH->>PO: approval (production environment)
    GH->>ECRP: copy the same digest
    GH->>ECSP: deploy, smoke, watch alarms
    ECSP-->>GH: unhealthy: rollback to previous revision
```

Workflows: the logic lives once in `valuex-infra` as reusable workflows `_build-image`, `_deploy` (targets `dev`, `staging`, `prod`; Staging and Prod promotions are the same workflow with an approval) and `_rollback`, with composite actions `scripts` and `deploy` and the shell scripts under `scripts/` (tested). Each service repository (backend and ai now; web and admin with US-147) keeps thin callers: `ci` (build, dependency scan, then `image` and `deploy-dev` jobs on `main`), `promote`, `release`, `rollback`. The web and admin path is proven with a placeholder container in `valuex-infra/placeholder/`. Details as in plan section 9.3, with two changes: coverage gates are the ones already built, not the plan's 80 and 70 percent (backend bundle 65 percent, AI 90 percent, mobile 85 percent, story code above 90 percent per project rules); and approval uses GitHub Team environments for both Staging and Prod (decision 7 and 17).

**AWS access:** GitHub OIDC; roles `gha-terraform-plan`, `gha-terraform-apply`, `gha-deploy-dev`, `gha-deploy-staging`, `gha-deploy-prod`, `gha-ecr-push`. Trust conditions: Dev deploy trusts `refs/heads/main` of the repository; Staging trusts the `staging` GitHub environment; Prod trusts the `production` environment (an OIDC subject cannot name both an environment and a tag, so the `v*` tag rule is a deployment tag policy of that GitHub environment). Extra roles: `gha-ecr-pull` (nonprod, read-only, used by the Prod promotion) and `gha-ecr-push` and `gha-deploy-prod` in the Prod account. Repository variables hold the two account ids (`NONPROD_ACCOUNT_ID`, `PROD_ACCOUNT_ID`) and the smoke URLs; the workflows build the role ARNs from them.

**Deployment mechanics:** rolling update min healthy 100 percent, max 200 percent; health grace period equals backend start-up (measured and set in Dev); circuit breaker with rollback. Flyway runs at backend start: with one task that is once per deployment; with two tasks Flyway's schema-history lock makes the second wait, so the rule "run once per deployment" holds. A failed migration fails the health check and the circuit breaker rolls back; migrations must be backward compatible (plan section 9.4). Large data migrations run as a one-off ECS task.

**Smoke tests** (backend, after every deploy): `/actuator/health`, public listing search, listing details, and login with a test account when one is configured (secrets `SMOKE_LOGIN_URL` and `SMOKE_LOGIN_BODY`). The realtime ticket is not part of the script; the AI service is checked by its ECS container health check and the steady state of its service. A failed smoke test returns the service to the previous revision. Login uses real MSG91 in Dev and Staging (decision 21 and Staging providers): the test account must be an approved number or a test mode supported by MSG91; automated login in Staging and Prod is therefore an open item (O-9). Prod smoke is read-only.

**Mobile pipeline:** `mobile-ci.yml` builds the three flavors in debug on every pull request (`android-build` matrix) and, on `main` and manual runs, the `android-release` matrix builds a signed APK per flavor (and the app bundle for Prod) as artifacts when the keystore secrets exist. Store upload is out of scope (US-139, US-140).

### 8.4 Observability pipeline (OBS-US-002, US-134)

```mermaid
flowchart LR
    BE[backend + OTel agent] -- OTLP --> AD1[ADOT sidecar]
    AI[ai + OTel SDK] -- OTLP --> AD2[ADOT sidecar]
    AD1 --> XR[X-Ray]
    AD2 --> XR
    AD1 --> CWM[CloudWatch metrics]
    AD2 --> CWM
    BE -- stdout JSON --> CWL[CloudWatch Logs]
    AI -- stdout JSON --> CWL
    XR --> AS[Application Signals - Prod]
    CWM --> DASH[Dashboards and alarms]
    DASH --> SNS[SNS email]
```

- Log groups (decision 6, one per deployable per environment): `/justqlic/<env>/backend`, `/justqlic/<env>/ai`, `/justqlic/<env>/web`, `/justqlic/<env>/admin`. Retention 7, 14, 30 days. The ECS `awslogs` driver writes them. HLD Part 8 section 11.2 and Part 6 are updated to this naming.
- ADOT sidecar: configuration file `adot-config.yaml` stored in `modules/ecs-service`; receivers OTLP; exporters `awsxray` and `awsemf` (metrics, namespace `ValueX/<env>`); batch processor; health on 13133; essential `false` so a collector failure never stops the app.
- Application Signals: Prod only (Staging off, decision 8). Staging runs X-Ray with the lower sampling rate.
- Alarms to SNS (email): ECS running tasks below desired, ALB 5xx rate, backend p95 latency (SLO table of HLD Part 8 section 16.1), RDS CPU, connections and free storage, Redis memory and evictions, OpenSearch cluster status and JVM, SES bounce and complaint rate, queue age on the SES dead-letter queue, budget thresholds. Each alarm description carries the context fields of HLD Part 8 section 16.3 (environment, service, metric, threshold, runbook link).
- Dashboards: platform health, listing funnel, payments (provider-neutral), shipping, communication, AI. Built in Terraform as JSON dashboard bodies.
- CloudTrail: organization trail from the management account (plan section 6.1 step 6).
- Release correlation: the deploy workflow sets `SERVICE_VERSION`, `COMMIT_SHA`, `RELEASE_ID` environment variables on the task definition and writes a deployment annotation in CloudWatch (a custom metric `valuex.deployment` with a dimension for `service` and the release id as the annotation).

As built (OBS-US-002, `valuex-infra`): the sidecar is an optional part of `modules/ecs-service` (collector image pinned, configuration in `modules/ecs-service/adot-config.yaml` passed with `AOT_CONFIG_CONTENT`), enabled for the backend and AI services in all three environments. The traces pipeline has a filter that drops health-check spans. The collector reserves 32 cpu units and 64 MiB; Fargate sizes are unchanged. Dashboards and alarms are in the submodule `modules/observability/monitoring`, called once per environment so the SNS topic of the observability module is not recreated. Dev and Staging share RDS, Redis, OpenSearch and SES, so the alarms on them are created by the Dev stack only (`shared_resource_alarms_enabled`). The ECS running-tasks alarm needs Container Insights, which is on in Prod only. Dashboards read the new metric names in the namespace `ValueX/<env>`; no old and new names are overlaid, because nothing was deployed under the old names. Application Signals is switched on for Prod only; the ADOT collector does not serve its endpoint, so the Prod variables are set but nothing is exported until a collector that supports it is chosen (O-19). The task definitions of running services change only when the US-136 pipeline registers a new revision (`ignore_changes` on the task definition), and the pipeline must keep the `adot-collector` container.

Removal gate (decided 2026-12-10): the old export path is removed only after a Dev check: one request from the app followed by its response id through both services' JSON logs and X-Ray spans, the business metrics in CloudWatch, a failed call, and an SNS test. The same check is repeated in Staging when US-137 creates it (US-137 go-live checklist).

### 8.5 SES feedback flow (US-149)

```mermaid
sequenceDiagram
    participant N as Notification dispatcher
    participant S as SesEmailNotificationAdapter
    participant SES as Amazon SES
    participant SNS as SNS topic
    participant Q as SQS queue
    participant P as SesFeedbackPoller
    participant DB as email_suppression
    N->>S: send(email, template)
    S->>DB: isSuppressed(hash)?
    alt suppressed
        S-->>N: skipped
    else not suppressed
        S->>SES: SendEmail (task role)
        SES-->>S: message id or typed error
    end
    SES->>SNS: bounce or complaint event
    SNS->>Q: message
    P->>Q: receive (long poll)
    P->>DB: insert hash on conflict do nothing
    P->>Q: delete message
```

### 8.6 k6 release gates (OBS-US-005)

Location: `valuex-backend/perf/k6/` (scripts) with a workflow `perf-test` in `valuex-infra` or the backend repository (location: O-11).

| Item | Design |
|---|---|
| Scenarios | sign-in, search, listing details, checkout, chat, photo search (story list). HLD Part 8 section 23 lists its own set; the story list is used and extra HLD scenarios are noted. |
| Target environment | A temporary scaled-up copy of Staging created by a Terraform workspace `perf` (Fargate sizes equal to Prod, data stores sized like Prod) and destroyed after the run. The same Terraform modules are used. |
| Thresholds | From HLD Part 8 section 16.1: core API p95 < 300 ms, search p95 < 1 s, photo search new photo p95 < 4 s and chip edit p95 < 800 ms, listing AI suggestion < 5 s, error rate < 1 percent. Decision 13: a breach of any of these, or p95 more than 20 percent above the last accepted baseline, fails the run and blocks `promote` to Prod. The 20 percent rule needs a stored baseline: a JSON file per release in an S3 bucket in the `nonprod` account. |
| Load profile | **Not defined**: expected peak concurrent users and request mix are needed (O-6). Scripts take `VUS`, `RATE` and `DURATION` as parameters; no default is assumed. |
| Providers | MSG91, Shiprocket, LiveKit and payment are mocked or sandboxed so nothing real is sent, booked or charged. In `staging` the guard (4.6) refuses `mock` for MSG91; therefore the perf copy runs the `dev`-style mock for OTP and shipping through a dedicated Spring profile `perf` (a new profile that allows mocks and carries `LOG_FORMAT=json`). Checkout runs only if a payment sandbox exists (decision 5 excludes checkout from Staging until the provider is chosen; the checkout scenario is therefore skipped and reported "blocked" until then). Photo search uses a stubbed AI response by default to avoid OpenAI cost; a flag runs a small real sample (O-7). |
| Gate | `promote` to Prod checks that a passing `perf-test` result exists for the image digest being promoted (for major releases per plan 9.6; for the weekly release it may be waived by the approver, recorded in the release notes). |

---

## 9. Non-Functional Requirements

### 9.1 Reliability and recovery

| Target | Value | Source |
|---|---|---|
| Prod RPO / RTO | 24 h / 4 h | decision 17 (plan) |
| RDS backup | automated daily, 7 days retention, plus a manual snapshot before a release with a migration | decision 18 |
| Restore test | executed and timed before go-live, then quarterly | US-137 |
| Availability | single-AZ at launch; Multi-AZ later | plan decision 18 |
| Rollback | ECS circuit breaker; `rollback` workflow to a previous task definition; forward-fix for migrations | plan 14.6 |

### 9.2 Security

- Separate accounts for nonprod and Prod; SSO only; OIDC from GitHub; no long-lived AWS keys (the S3 static keys are removed in AWS).
- Data stores private; encryption at rest and in transit; security groups only from the app tasks.
- The AI service has no public listener.
- Startup guard (4.6) enforces no mock, sandbox or dev endpoint in Prod.
- The Dev environment runs the `dev` profile, which exposes `/api/v1/dev/**` simulation endpoints and Swagger on a public host (decision 4 accepted this). With real MSG91 and OpenAI keys in Dev (decision 21) this is a cost and abuse exposure. Controls in this design: OpenAI project spend cap, MSG91 widget send limits, OTP rate limits (existing). A Dev allow-list at the ALB is possible and is **not** designed (not decided; O-13).
- MSG91 widget send limits and country restriction (India only) are set in the MSG91 console per environment and recorded in the go-live checklist (US-137).
- Telemetry privacy: HLD Part 8 section 21 and the "do not log" list; redaction tests (10.1).

### 9.3 Cost

Indicative monthly USD list prices in `ap-south-1`, from the plan's table, adjusted for decisions 9, 15, 16 and 22 (all planned services kept; web and admin now run on Fargate; Prod has a NAT gateway). To be re-checked with the AWS Pricing Calculator before approval.

| Component | Dev + Staging (shared) | Prod |
|---|---|---|
| ALB | 20 | 20 |
| NAT gateway | 0 | 41 + data |
| Fargate (backend, ai, web, admin, ADOT sidecars) | 25 to 45 (scheduled) | 105 to 130 |
| Public IPv4 for tasks | 10 to 20 | 8 |
| RDS | 16 | 32 |
| ElastiCache Valkey (about 20 percent below Redis OSS) | 10 | 10 |
| OpenSearch | 28 | 30 |
| WAF | 0 | 10 to 20 |
| CloudWatch, Application Signals (Prod), X-Ray | 5 to 8 | 15 to 30 |
| Secrets Manager | 8 to 16 | 8 |
| S3, CloudFront (three distributions), ECR, SES, SQS, transfer | 8 | 12 to 20 |
| **Total USD** | **about 130 to 180** | **about 290 to 350** |
| **Total INR at 88** | **about 11,400 to 15,800** | **about 25,500 to 30,800** |

Ceilings (decided 2026-12-09): Prod **INR 31,000** per month, which covers the estimate; Dev and Staging **INR 10,000 combined**, which is below the upper end of the estimate once web and admin run on Fargate (O-2). Cost controls from plan 11.2 stay (scheduled stop of Dev and Staging, one shared ALB, short retention).

### 9.4 Performance targets used by the gates

HLD Part 8 section 16.1 (listed in 8.6). Telemetry overhead target: under 5 percent added p95 latency on the core API with the agent enabled, checked in the first k6 baseline run.

### 9.5 Observability of the observability

A collector failure never stops the app (sidecar essential false); a failed PostHog, Crashlytics or presence call never blocks or slows a user action; alarms exist for missing metrics from each service (a `treat_missing_data = breaching` alarm on request count in Prod).

---

## 10. Testing Strategy

Coverage target above 90 percent for new code in backend, AI and mobile, per the project rule. Terraform and workflows are verified by static checks and a real apply to Dev.

### 10.1 Backend (JUnit 5, Testcontainers)

| Area | Tests |
|---|---|
| Correlation | request without headers gets a generated id; supplied id echoed; invalid id replaced; client `user_id` header ignored; `metadata.requestId` equals header on success and error; health check excluded; context survives `@Async`, scheduled job, application event, outbox worker and WebSocket handler; MDC cleared after request |
| Logs | JSON contains every canonical field; `module` derived from the package; `LOG_FORMAT` selects appender; DEBUG and TRACE absent when `LOG_LEVEL=INFO`; no duplicate ERROR for one exception |
| Metrics | every registered name starts with `valuex.`; forbidden tag name fails registration; retry gives one final metric and one span per attempt; the metric inventory test compares code to `metric-inventory.md` |
| Redaction | secrets, OTP, tokens, Aadhaar, full mobile, email never appear in logs or span attributes (parameterised) |
| Exception workflow | `GlobalExceptionHandler` writes one log, one span exception, one error metric; envelope unchanged |
| S3 adapter | against LocalStack S3 or RustFS: upload, presigned GET, variant bucket, role-based credentials path, `r2` alias resolves |
| SES | adapter sends through a stubbed `SesV2Client`; suppressed address skipped; error mapping; poller inserts and deletes; duplicate message idempotent; poison message to DLQ path |
| Presence | stores key with TTL and prefix; validation; rate limit; Redis failure returns `200` |
| Prefixes | Key serializer applies the prefix to every Redis user (serializer, config and Testcontainers tests); two contexts with different prefixes do not see each other's pub/sub; index name and aliases carry the prefix |
| Startup guard | each forbidden setting fails startup in `prod` and names the setting; dev and test pass; `CHECKOUT_ENABLED=false` allows empty payment provider |
| Scheduled jobs | for each job in 4.4: two concurrent instances against one database produce no duplicate effect |

### 10.2 AI (pytest)

Correlation headers to contextvars; JSON log fields; metric names and tags; redaction; `LANGFUSE_ENABLED=false` imports nothing; `/metrics` removed; trace propagation from a backend call.

### 10.3 Mobile (flutter_test)

As listed in 5.2, plus flavor config loading and a build check that each flavor produces the expected application id.

### 10.4 Infrastructure and pipelines

| Check | Tool |
|---|---|
| Format, validate, lint, security | `terraform fmt`, `validate`, `tflint`, `checkov` in CI |
| Plan on every change | Terraform plan comment |
| Dev apply and smoke | first real apply; `/actuator/health`, search, login, realtime ticket, AI health |
| Rollback | deliberately deploy an unhealthy image to Dev; circuit breaker returns to the previous revision |
| Migration rule | CI step that fails when a migration drops or renames a column used by the previous version (best effort: a checklist item if not automatable, O-15) |
| Restore | restore the latest RDS backup into a new instance, time it against 4 h, record in the release record |
| Alarms | send a test alarm; confirm SNS email |
| SES | send to the SES mailbox simulator addresses for bounce and complaint; verify suppression |
| k6 | run on the `perf` copy; record baseline |

### 10.5 Manual testing guide

A guide per story (`Documents/testing/US-134-testing-guide.md` and so on) is produced at implementation time per project rule 9.

---

## 11. Decisions Taken

Product-owner answers of 2026-12-09, in addition to the decisions already in the Deployment Plan section 1 and HLD Part 8 section 29.2.

| # | Topic | Decision |
|---|---|---|
| 1 | Provider mocks and sandboxes | Add a Prod startup guard for all mock and sandbox modes (4.6). Prod cannot start until the blockers are cleared |
| 2 | SMS notification | Add a `disabled` mode for Prod; go-live blocker recorded |
| 3 | Shared Dev and Staging stores | Keep shared stores; add Redis key prefix and search index prefix in code (4.5) |
| 4 | AWS Dev profile | Keep the `dev` profile; JSON logs at INFO when deployed (4.3) |
| 5 | Staging checkout | No payment sandbox exists; checkout is left out of Staging regression and k6 until the provider is chosen |
| 6 | Log group names | `/justqlic/<env>/<service>`; HLD Part 8 section 11.2 and Part 6 to be updated |
| 7 | Terraform apply | Approval required for Dev, Staging and Prod (changes Plan section 9.5) |
| 8 | Staging traces | X-Ray on with low sampling; Application Signals off |
| 9 | Web and admin deployment | In scope for planning now (section 6); US-136's "web out of scope" refers to building and releasing the apps |
| 10 | Presence endpoint | Added to OBS-US-003 (3.1) |
| 11 | PostHog | **EU Cloud** (no India region exists; EU chosen). Session replay off until privacy approval |
| 12 | SES feedback | SNS to SQS, polled by the backend; From `no-reply@justqlic.com` |
| 13 | k6 gate | Fail on any SLO breach or p95 more than 20 percent above baseline; load profile still open |
| 14 | Domains (D-01) | Nested names; `www` is the main web address; apex and `justqlic.in` redirect |
| 15 | Prod egress (D-02) | One NAT gateway |
| 16 | Budgets (D-03) | Prod INR 31,000 per month, all planned services kept. Dev and Staging stay at INR 10,000 combined (O-2) |
| 17 | GitHub plan (D-05) | Team |
| 18 | Retention (D-08) | 7 days RDS backup; logs 7, 14 and 30 days for Dev, Staging, Prod |
| 19 | WAF (D-12) | Prod only |
| 20 | Application ids (D-13) | `com.justqlic.app` with `.dev` and `.staging` suffixes |
| 21 | Dev providers (D-14) | Real MSG91 and real OpenAI with a spend cap |
| 22 | Redis engine and tasks (D-15) | Valkey; one backend task at launch, two after the job audit |
| 23 | Web apps | React; they need servers, so Fargate services replace static hosting (D-04) |

Decisions I applied from the code and rules without asking (stated, not assumed): the sixth media bucket `-listing-variants` is included; coverage gates follow the built gates; Prod root log level stays `WARN` with `com.valuex` at `INFO`; HLD Part 8 wins over Observability v2.2.

---

## 12. Open Items and Blockers

None of these is assumed. Where a value is shown, it is a proposal to confirm.

| ID | Item | Needed for | Proposal |
|---|---|---|---|
| O-1 | ~~Prod monthly budget figure~~ **Decided 2026-12-09: INR 31,000** (estimate 25,500 to 30,800, section 9.3) | US-134, US-137 | closed |
| O-2 | Dev and Staging ceiling is **INR 10,000 combined** (decided 2026-12-09), but the estimate with web and admin on Fargate is INR 11,400 to 15,800. Either raise the ceiling, or cut cost (scheduled hours, drop the Staging web and admin tasks until the apps exist) | US-134 | decide before the first apply; budget alerts are set at the 10,000 ceiling meanwhile |
| O-3 | Aadhaar: only a sandbox adapter exists and Prod refuses it. Provider choice (D-06), or a product decision to launch without the step | US-137 go-live | none; blocker |
| O-4 | Payment gateway and escrow provider (D-06) | US-137 go-live, Staging checkout | none; blocker |
| O-5 | Privacy approval for PostHog session replay, retention and sampling | OBS-US-003 | replay off, events only |
| O-6 | Expected peak concurrent users and request mix for k6 | OBS-US-005 | none; scripts take `VUS`, `RATE`, `DURATION` |
| O-7 | Photo search in k6: stub the AI response, or real OpenAI sample | OBS-US-005 | stub by default |
| O-8 | React framework and server for web and admin (port, health path, start command, image size) | US-136, US-137 | parameters `WEB_PORT`, `ADMIN_PORT`, `/healthz` |
| O-9 | Automated login in Staging and Prod with real MSG91 for smoke tests and k6 sign-in | US-136, OBS-US-005 | an MSG91 test number or test mode if available |
| O-10 | ~~Trace sampling rates~~ **Decided 2026-12-10:** Dev 25 percent, Staging 10 percent, Prod 5 percent (parent-based head sampling). Errors are always logged and counted; error traces are sampled, not guaranteed (no tail sampling) | OBS-US-002 | closed |
| O-11 | Where the k6 workflow and scripts live | OBS-US-005 | scripts in `valuex-backend/perf/k6`, workflow in `valuex-infra` |
| O-12 | iOS flavors, schemes, Firebase files | US-136 | out of this sprint (story says Android) |
| O-13 | Protection of the `dev` profile's public `/api/v1/dev/**` and Swagger on the internet-facing Dev host | US-134 | accepted (decision 4); allow-list not designed |
| O-14 | Whether test objects in R2 must be copied to S3 | US-135 | copy not needed unless stated |
| O-15 | Whether a CI check can enforce backward-compatible migrations | US-136 | checklist item |
| O-16 | Evidence retention (D-08 part) | US-135 | per the order design; no new value |
| O-17 | Release window, freeze windows, approvers (D-09); AWS Support plan (D-11); account email addresses and SSO groups (D-16) | US-134, US-137 | as in the plan; not design-blocking |
| O-18 | MSG91 DLT registration status | US-137 | blocker for SMS in India |
| O-19 | Application Signals in Prod: the ADOT collector does not serve its endpoint, so the Prod variables are set but nothing is exported. Choose the CloudWatch agent for Prod or drop Application Signals | OBS-US-002, US-137 | traces and metrics still reach X-Ray and CloudWatch |

---

## 13. Acceptance Criteria Tally

| Story | Criterion | Where covered |
|---|---|---|
| US-134 | Terraform creates network, ALB with TLS, ECS with backend and AI, ECR, RDS, ElastiCache, OpenSearch, S3, SES, Secrets Manager, IAM, budgets | 8.1 |
| US-134 | AI reachable only from backend | 7, 8.1 (security groups, Service Connect) |
| US-134 | No secret in repo or plain task definitions | 8.1 Secrets, 4.8 |
| US-134 | Remote state in S3 with locking, applied by a pipeline with approval | 8.1, 8.2 (approval for all three environments) |
| US-134 | DNS records output and added by hand | 8.1 domains |
| US-135 | S3 configuration replaces R2 provider, task role | 4.1 |
| US-135 | Buckets `justqlic-{env}-*`, private, isolated, CORS, lifecycle | 4.1, 8.1 |
| US-135 | Existing `r2` records handled | 4.1, 2.2, O-14 |
| US-135 | Variants through CloudFront; evidence private and presigned | 4.1, 8.1 CloudFront |
| US-135 | Uploads, variants, AI media reads unchanged; local RustFS kept | 4.1, 10.1 |
| US-136 | Merge pushes images to ECR and deploys to Dev | 8.3 |
| US-136 | Same digest promoted; Prod needs approval (Staging also) | 8.3 |
| US-136 | Image and dependency scanning in CI | 8.3 |
| US-136 | Android flavors with different application ids | 5.1 |
| US-136 | OIDC, no stored keys | 8.3 |
| US-136 | Migrations once per deployment; failed health check rolls back | 8.3 |
| US-136 | Mobile builds point to the environment's API and Firebase | 5.1 |
| US-137 | Staging and Prod with separate data, secrets, telemetry projects | 8.1, 1.3 |
| US-137 | Prod single-AZ, daily backups, RPO/RTO, WAF, alarms, restore tested and timed | 9.1, 8.1, 8.4, 10.4 |
| US-137 | Staging a smaller copy using sandboxes or stubs | 1.3, 4.6, O-3, O-4 |
| US-137 | Scheduled jobs safe with more than one instance | 4.4 |
| US-137 | No mock, sandbox or dev-only provider or endpoint in Prod | 4.6 |
| US-137 | MSG91 widget send limits and country restrictions | 9.2 |
| US-137 | Go-live checklist records provider status | 12 (blockers), plan 14.5 |
| US-149 | `ses` provider sends through SES with the task role | 4.2 |
| US-149 | Bounces and complaints recorded; bounced address not retried | 2.1, 4.2, 8.5 |
| US-149 | Mock only in dev and test | 4.6 |
| US-149 | OTP email stays with MSG91 | 4.2 |
| US-149 | Edge cases: SES sandbox, quota, invalid address; no address in logs; failure never fails the action | 4.2 |
| OBS-US-002 | Correlation filter, headers, envelope id | 4.3 |
| OBS-US-002 | Context survives async, jobs, events, outbox, WebSocket | 4.3 `ContextPropagation`, 4.3.1 (`JobObservationHandler`, WebSocket frames) |
| OBS-US-002 | `traceparent` and correlation id propagated; one trace backend to AI | 4.3, 7 |
| OBS-US-002 | JSON logs in canonical schema; no DEBUG/TRACE in Staging and Prod | 4.3 |
| OBS-US-002 | `event_name` constants | 4.3 `EventNames` |
| OBS-US-002 | Single exception workflow | 4.3 |
| OBS-US-002 | `valuex.` metrics, rename, low cardinality | 4.3 |
| OBS-US-002 | Prometheus, Logstash-specific and `prometheus_client` removed after verification | 4.3, 7 |
| OBS-US-002 | AI OpenTelemetry, logs, metrics, `LANGFUSE_ENABLED` | 7 |
| OBS-US-002 | `IntegrationTelemetry` for every external integration; provider-neutral payment | 4.3 |
| OBS-US-002 | Redaction tests | 10.1 |
| OBS-US-002 | Collector, log groups, dashboards, alarms in Terraform | 8.4 |
| OBS-US-003 | Per-environment PostHog, Crashlytics, Performance projects | 5.1, 5.2 |
| OBS-US-003 | Four correlation headers on every API call | 5.2 |
| OBS-US-003 | Screen and journey events, internal user id only | 5.2 |
| OBS-US-003 | Replay masks sensitive screens | 5.2 (replay off until approved, O-5) |
| OBS-US-003 | Presence and screen-context updates | 3.1, 5.2 |
| OBS-US-003 | Telemetry failure never blocks | 5.2 |
| OBS-US-005 | k6 suite on a scaled-up Staging copy; breach blocks Prod; providers mocked | 8.6 (load profile O-6; checkout blocked until payment sandbox exists) |

**Known gaps in this tally:** the Staging checkout scenario (O-4), the k6 load profile (O-6), Aadhaar and payment readiness (O-3, O-4) and the budget figures (O-1, O-2).

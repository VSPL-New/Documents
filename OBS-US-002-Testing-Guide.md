# OBS-US-002 - Telemetry Alignment: QA Testing Guide

**Sprint 6A · Deployment & Observability**

Manual and operational checks for correlation ids, canonical JSON logs, OpenTelemetry traces, `valuex.` metrics, the
single exception workflow, redaction, and the Terraform collector, dashboards and alarms.

> **What ships:** `CorrelationFilter` and the logging context in `valuex-backend`; context carried through `@Async`
> work, scheduled jobs and WebSocket frames; canonical JSON logs; `valuex.*` metrics with a tag allow-list; the
> `IntegrationTelemetry` helper on every external integration; `GlobalExceptionHandler` as the single owner of a failed
> request; the observability package of `valuex-ai`; the ADOT sidecar, log retention, dashboards and alarms in
> `valuex-infra`.
> **Not in this story:** mobile and web telemetry (OBS-US-003, OBS-US-006), Langfuse (OBS-US-004), k6 (OBS-US-005), the
> support console (OBS-US-001). The Prometheus, Logstash and `prometheus_client` removal waits for check G.

| Setting | Value |
|---|---|
| Backend base URL | `http://localhost:8080` |
| AI base URL | `http://localhost:8000` |
| Log format | `LOG_FORMAT=json` (staging and prod default) or `text` (local default) |
| Log level | `LOG_LEVEL` sets `com.valuex`; `INFO` on every AWS environment |
| Metrics export | `VALUEX_METRICS_OTLP_ENABLED=true` and `OTEL_EXPORTER_OTLP_ENDPOINT` (default `http://localhost:4318`) |
| Correlation headers | `x-correlation-id`, `x-journey-session-id`, `x-client-platform` (`android`, `ios`, `web`), `x-client-version` |
| Metric inventory | `valuex-backend/docs/observability/metric-inventory.md`, `valuex-ai/docs/observability/metric-inventory.md` |
| Sampling | Dev 25%, Staging 10%, Prod 5% (parent-based) |

---

## Prerequisites

1. Backend running locally with `LOG_FORMAT=json` (and a dev profile database, Redis, OpenSearch).
2. `valuex-ai` running with `BACKEND_BASE_URL` pointing at the backend (`LOG_FORMAT` defaults to JSON).
3. A normal user token and an admin token.
4. For C and G: a Dev environment deployed by Terraform with the sidecar, and AWS console or CLI access.
5. A local OTLP collector is optional; without one nothing is exported and the apps stay healthy.

---

## A. Correlation (AC1, AC2)

| # | Steps | Expected |
|---|---|---|
| A1 | `curl -i http://localhost:8080/api/v1/categories/children` with no headers | Response has `X-Correlation-Id` (a UUID). The body's `metadata.requestId` equals it. |
| A2 | Repeat with `-H "x-correlation-id: 3f1c6f0e-8c46-4b1b-9d7e-0d2f6a1c9b11"` | The same id comes back in the header and in `metadata.requestId`. |
| A3 | Repeat with `-H "x-correlation-id: not-a-uuid"` | A new UUID is returned; the bad value is not echoed. |
| A4 | Send a request that fails validation (for example a malformed body) with a supplied id | The error envelope is unchanged (`ERROR_*` code), and `metadata.requestId` equals the supplied id. |
| A5 | Call an authenticated endpoint without a token | `401` with the same envelope; the header and `requestId` are present. |
| A6 | Send `-H "user_id: <another user's id>"` and `-H "x-user-id: ..."` on an authenticated call | Log lines for the request carry the user from the token, never the header. |
| A7 | Call `/actuator/health` | The header is present; no log line for the request appears. |
| A8 | Send the client headers (`x-journey-session-id` UUID, `x-client-platform: android`, `x-client-version: 1.4.2`) | The JSON log lines of the request carry `journey_session_id`; invalid values are dropped. |

## B. Logs (AC3)

| # | Steps | Expected |
|---|---|---|
| B1 | Run with `LOG_FORMAT=json`, call any endpoint, read stdout | One JSON object per line with `timestamp`, `level`, `service`=`valuex-backend`, `module`, `environment`, `service_version`, `logger`, `message`, `correlation_id`, and, where known, `trace_id`, `span_id`, `user_id`. |
| B2 | Log lines of a `com.valuex.shipping...` class | `module` is `shipping`; Spring or Hibernate loggers show `module` `platform`. |
| B3 | Start with `LOG_LEVEL=INFO` and a dev profile | No DEBUG or TRACE lines appear; with `LOG_LEVEL` unset locally DEBUG is back. |
| B4 | Start with `LOG_FORMAT=text` | A readable line with the correlation id in brackets. |
| B5 | Trigger a business event with an `event_name` (login with an MSG91 token, a failed external call) | The line has a lowercase dotted `event_name` such as `otp.token_verified` or `integration.call_failed`. |
| B6 | Log in with OTP flows and read the logs | No OTP value, token, Aadhaar number, full mobile number or e-mail address appears anywhere. |

## C. Traces (AC2)

| # | Steps | Expected |
|---|---|---|
| C1 | In Dev, call the backend endpoint that asks `valuex-ai` (listing suggestions) with a known `x-correlation-id` | In X-Ray, search the annotation `correlation_id`: one trace with the backend server span, `listing.ai_suggest`, `integration.ai_gateway.suggest_listing`, and the `valuex-ai` spans `ai.listing.analyze` and `ai.model.call`. |
| C2 | Send a malformed `traceparent` header | A new trace starts; the request still works. |
| C3 | Force the AI gateway to answer 503 once | The trace shows two `integration.ai_gateway.suggest_listing` spans (retry count 0 and 1) and one final metric. |
| C4 | Call `/actuator/health` | No trace is recorded (the collector drops health spans). |
| C5 | Let a scheduled job run (for example the search outbox worker) | A `job.<ClassName>` trace per run, each with its own `correlation_id` in the logs. |

## D. Metrics (AC4)

| # | Steps | Expected |
|---|---|---|
| D1 | Add an item to the cart, then read `/actuator/metrics/valuex.cart.added` (admin token) | The counter exists; the old name `cart.added` does not. |
| D2 | List metric names with `GET /actuator/metrics` | Every business meter starts with `valuex.`; none of the old names remain. |
| D3 | Read the tags of `valuex.api.error.count` after a 404 | Only `status`, `error_class`, `http.method`, `http.route` (route is the pattern, not the raw URL), plus `service` and `environment`. |
| D4 | Call an external integration that fails (stop Redis or point a provider at a closed port) | `valuex.external.api.duration` and `valuex.external.api.error` carry `provider`, `operation`, `status`; a retried call gives one duration and one error, not one per attempt. |
| D5 | Open the payment and escrow metrics | `provider` is `payment` or `escrow`; no vendor name appears anywhere. |
| D6 | Search the metrics for tags named `user_id`, `order_id`, `listing_id`, `correlation_id` | None exist. |
| D7 | In Dev with the sidecar, open CloudWatch namespace `ValueX/dev` | The `valuex.*` metrics from both services appear. |

## E. Exception workflow (AC3)

| # | Steps | Expected |
|---|---|---|
| E1 | Trigger a 500 (for example make a dependency fail) | One ERROR line with `event_name` `api.error`, `error_code`, `exception_type`, a stack trace, the correlation id; one exception event on the server span; the error counter +1; the client gets the unchanged sanitized envelope. |
| E2 | Trigger a 404 | One INFO line, no stack trace; the span event has the exception type only. |
| E3 | Trigger a 403 | One WARN line. |
| E4 | Search the logs of the failing request for its id | Exactly one ERROR line for the failure, not one per layer. |

## F. Redaction and AI (AC5)

| # | Steps | Expected |
|---|---|---|
| F1 | Call `valuex-ai` with `x-correlation-id` and a listing request, read its logs | JSON lines with `service`=`valuex-ai`, `module` `ai.listing`, the same `correlation_id` as the backend. |
| F2 | `curl -i http://localhost:8000/health` | `X-Correlation-Id` returned; no log or trace for it. |
| F3 | Send a client `user_id` header to `valuex-ai` | It is ignored. |
| F4 | Run with `LANGFUSE_ENABLED` unset | Nothing Langfuse related is loaded or called. |
| F5 | Search AI logs and span attributes for prompts, image data, signed URLs and keys | None found. |

## G. Infrastructure and removal gate (AC6)

| # | Steps | Expected |
|---|---|---|
| G1 | `terraform fmt -recursive -check`, `init -backend=false`, `validate` in `live/nonprod/dev`, `live/nonprod/staging`, `live/prod/all` | All pass; tflint and checkov pass. |
| G2 | In Dev, check each task has the `adot-collector` container, essential false | The collector is listed and its health port answers; stopping it leaves the app healthy. |
| G3 | Check the log groups `/justqlic/<env>/<service>` | Retention is 7 (Dev), 14 (Staging), 30 (Prod) days. |
| G4 | Open the six CloudWatch dashboards | They load and show the new metric names. |
| G5 | Send a test alarm to the SNS topic | The alert e-mail arrives with environment, service, metric, threshold and runbook link. |
| G6 | **Removal gate (Dev):** follow one app request through logs, trace and metrics, trigger a failed call, and receive the SNS test | All present. Only then remove `prometheus` from `management.endpoints.web.exposure`, the `logstash-logback-encoder` dependency, and the Python `prometheus_client`, `/metrics` mount and old formatter (lines marked `# legacy-prometheus`). |

---

## Automated tests

```powershell
# Backend (set the zone if your machine reports the Asia/Calcutta alias, which PostgreSQL rejects)
$env:JAVA_TOOL_OPTIONS = '-Duser.timezone=Asia/Kolkata'
cd valuex-backend
mvn test "-Dtest=com.valuex.common.observability.*Test,JwtFilterLoggingContextTest,RealtimeWebSocketContextTest"
mvn verify

# AI service
cd valuex-ai
.\.venv\Scripts\python.exe -m pytest --cov=app tests/test_obs_*.py

# Infrastructure (no cloud access needed)
cd valuex-infra
terraform fmt -recursive -check
terraform init -backend=false; terraform validate
```

| Area | Test class |
|---|---|
| Correlation filter, health, client headers | `CorrelationFilterTest` |
| Envelope id equals header | `RequestIdEnvelopeTest`, `ExceptionWorkflowTest` |
| Async, WebSocket, scheduled-job context | `ContextPropagationTest`, `RealtimeWebSocketContextTest`, `JobObservationHandlerTest` |
| User id from the token only | `JwtFilterLoggingContextTest` |
| Canonical log fields, level, module | `CanonicalLogLayoutTest`, `LogLevelConfigurationTest` |
| Exception workflow | `ExceptionWorkflowTest` |
| Metric names, tags, inventory | `MetricsContractTest`, `MetricInventoryTest` |
| Retries, provider ports | `IntegrationTelemetryTest`, `IntegrationInstrumentationTest` |
| Redaction | `RedactionTest` |
| AI | `valuex-ai/tests/test_obs_*.py` |

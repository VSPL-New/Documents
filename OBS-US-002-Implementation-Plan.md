# OBS-US-002: Telemetry Alignment

**Sprint:** 6A - Deployment & Observability | **Estimate:** 13 SP (proposed) | **Dependency:** US-134 (Terraform and ECS Fargate foundation)

| Repository | Worktree | Branch | `origin/main` at creation |
|---|---|---|---|
| Documents | `C:\ValueX-Code\worktrees\OBS-US-002\Documents` | `docs/OBS-US-002-telemetry-alignment` | `2ae2cea` |
| valuex-backend | `C:\ValueX-Code\worktrees\OBS-US-002\valuex-backend` | `feature/OBS-US-002-telemetry-alignment` | `e304e16` |
| valuex-ai | `C:\ValueX-Code\worktrees\OBS-US-002\valuex-ai` | `feature/OBS-US-002-telemetry-alignment` | `18a7b3f` |
| valuex-infra | `C:\ValueX-Code\worktrees\OBS-US-002\valuex-infra` | `feature/OBS-US-002-telemetry-alignment` | `164d81d` |

## Story recap

As a platform engineer or support agent, I want one correlation ID across a request, job and its external calls, so I can follow a reported issue to the relevant logs, trace and provider call. Dashboards and alarms must read the same telemetry contract.

The following IDs group the [story acceptance criteria and edge cases](./user-stories.md#obs-us-002-telemetry-alignment-opentelemetry-canonical-logs-valuex-metrics) for verification:

| ID | Observable outcome |
|---|---|
| A1 | Backend reads or creates a correlation ID. The response header and success/error envelope agree; authenticated identity is server-derived. Request context is cleared even on failure. |
| A2 | Async work, scheduled jobs, events, outbox and WebSocket processing retain the appropriate context. Backend, AI and outbound provider spans are connected by W3C trace context and correlation ID. |
| A3 | Backend and AI emit canonical JSON on stdout in Staging and Prod, without DEBUG/TRACE. Meaningful events have stable names. One handled exception produces one classified log, one span exception, one error metric and an unchanged, sanitized envelope. |
| A4 | Backend and AI export `valuex.` business metrics through OpenTelemetry (OTel), with bounded dimensions. External calls report latency, status and retries; payment and escrow remain provider-neutral. |
| A5 | AI uses OTel for FastAPI and outbound calls, task-local logging context, `valuex.ai.*` metrics and a disabled-by-default Langfuse switch. Neither service emits sensitive data in logs or attributes. |
| A6 | Terraform defines the collector, retained log groups, dashboards and alarms. Staging proves export before legacy telemetry is removed; health endpoints remain available. Automated tests enforce the contract. |

The [sprint exit criteria](./Sprint-plan.md#sprint-6a---deployment--observability) relevant here are a request traceable by one ID, live dashboards and alarms, and retirement of the old stack. No DB migration, mobile/web instrumentation, support console, Langfuse adapter, or k6 suite is part of this story.

## Design reference

| Source | Decision used |
|---|---|
| Sprint 6A LLD: [backend, section 4.3](./LLD/Sprint-6A-Deployment-Observability-LLD.md#43-obs-us-002-comvaluexcommonobservability) | Filter owns correlation; scoped propagation crosses execution boundaries. Keep Micrometer for business meters and export via OTLP. |
| [AI, section 7](./LLD/Sprint-6A-Deployment-Observability-LLD.md#7-ai-service-valuex-ai) | Extract rather than restart the backend trace; use contextvars, canonical fields and per-attempt model spans. |
| [Pipeline, section 8.4](./LLD/Sprint-6A-Deployment-Observability-LLD.md#84-observability-pipeline-obs-us-002-us-134) | Logs travel via `awslogs`; traces and metrics go via each service's ADOT sidecar to X-Ray and CloudWatch. Application Signals is Prod-only. |
| [Sprint 6A LLD](./LLD/Sprint-6A-Deployment-Observability-LLD.md), sections 10, 12 (O-10), 13; [HLD Part 8](./HLD/08-Observability-Supportability.md), sections 7, 9-12, 16, 19, 24-25 | Verification, metric names, privacy, alarms and rollout. Keep audit records in the audit store, not in application logs; no new vendor or legacy X-Ray SDK. |

## Implementation steps

### 1. Baseline and contracts

- [x] Rebase the story branches on current `origin/main` before coding. Follow [coding standards](./CODING_STANDARDS.md) for Java, Python and Terraform. Inventory live registrations, their units, tags and dashboard consumers before changing instruments. In `valuex-backend/docs/observability/metric-inventory.md` record old name, new name, tags, owning module and defining LLD. Include cart, checkout, payment, order, listing, search, photo search, shipping, chat, negotiation, realtime and both Python metric families. Record duplicate log-and-rethrow sites as required by LLD 4.3.
- [ ] Delivery order: one PR per repo, in this order: (1) backend, (2) AI, (3) infra, (4) a final legacy-removal PR per repo, opened only after the removal gate in step 4 passes.

### 2. Backend: correlation, logs, traces and metrics

- [x] Implement `com.valuex.common.observability.CorrelationFilter` before `JwtAuthenticationFilter`: accept a valid `x-correlation-id` or generate a UUID; capture `x-journey-session-id`, `x-client-platform`, `x-client-version` and the active span IDs. Set the response header before downstream handling, on every path including `/actuator/health`; for health only, skip the logs, spans and MDC. Enrich `user_id` only after authentication, never from a caller header. Restore/clear MDC in `finally`. Keep `AuditInterceptor` timing but remove its header ownership. Replace the independent UUIDs in both `ApiResponse` factories and check security-layer responses that bypass MVC. Preserve status, body shape and `ERROR_*` codes.
- [x] Use `LoggingContext.Scope` and `ContextPropagation` for MDC **and** OTel context across executors, `@Async`, listeners, search-index outbox and WebSocket handlers. Each scheduled run starts a distinct correlation ID and `job.<ClassName>` span. Verify worker threads are clean after either success or failure.
- [x] Pin the ADOT Java agent version in the Dockerfile and enable via `JAVA_TOOL_OPTIONS`; keep non-root execution and health checks. Use auto-instrumentation for HTTP, JDBC, Redis, OpenSearch and async. Add the LLD 4.3 `Spans` business spans at existing listing, search, checkout, payment, escrow, shipping, RTC and notification operations; do not build a support lookup feature to instrument it. Invalid `traceparent` starts a new trace.
- [x] Configure `logback-spring.xml`: local text by default; `LOG_FORMAT=json` on ECS. Select `service=valuex-backend`; derive `module` from `com.valuex.<module>`. Emit timestamp, level, service, module, environment, service_version, event_name, logger, message, trace_id, span_id, correlation_id, journey_session_id, user_id, applicable business IDs, provider, provider_reference, duration_ms, status, error_code and exception_type per the canonical schema. Use lowercase dot-separated `EventNames`. Redact messages, exception details and span attributes before export. Preserve the audit store.
- [x] Make `GlobalExceptionHandler` the single owner for handled exceptions: one classified log, one sanitized span exception, one `valuex.api.error.count` and the existing error envelope. Remove duplicate lower-layer ERROR logs only on paths that reach it.
- [x] Route business meters through `BusinessMetrics` and `TelemetryAttributes`; export Micrometer via OTLP. Apply inventory renames, remove Prometheus counter suffixes and validate dimensions at registration. Allow only environment, service, module, provider, operation, status, HTTP method, normalized route, category group and bounded error classes per LLD. Reject IDs, raw URLs, messages and unbounded values.
- [x] Apply `IntegrationTelemetry` at MSG91 verification, Shiprocket, LiveKit, FCM, Google sign-in, AI gateway, OpenSearch and payment/escrow ports. Propagate `traceparent` and `x-correlation-id`; record one span per attempt with retry information, but count the final outcome only once (`valuex.external.api.duration`, `valuex.external.api.error` as applicable). Use no vendor identity at the payment/escrow ports.

### 3. AI: port the producers, not just the exporter

- [x] Wire LLD section 7's `app/observability/{middleware,tracing,logging,redaction,metrics,langfuse_switch}.py` into `app/main.py` and its lifespan. Instrument FastAPI, `httpx` and `requests`; extract W3C context, bind/reset contextvars per request and echo correlation ID. Use `service=valuex-ai` and AI/router module names. Exclude `/health` from telemetry. Never trust a client user ID. Redact prompts, image data, signed URLs, secrets and personal data from logs and spans, including failure paths.
- [x] Migrate the callers of `app/core/metrics.py` and `app/core/logging.py`. Preserve every measurement. Apply this mapping and record it in the inventory: `ai_listing_*` becomes `valuex.ai.listing.*` and `ai_photo_search_*` becomes `valuex.ai.photo_search.*`; `tier` becomes `cascade_step`; `outcome` becomes `status`; token direction moves into the metric name (`...tokens.input`, `...tokens.output`) instead of a tag. Allowed AI tags: `model`, `operation`, `status`, `cascade_step`, plus the small fixed sets `reason`, `served_tier`, `reference_tier` and `agrees`. Also emit the specified `valuex.ai.analysis.success`/`failure`. Trace `ai.listing.analyze` and `ai.model.call`, including photo search and individual model attempts. When `LANGFUSE_ENABLED=false`, import/call no Langfuse integration; the adapter belongs to OBS-US-004.

### 4. Infra and staged cutover

- [x] Extend `modules/ecs-service` and its environment callers only for backend and AI. Add `adot-config.yaml` with OTLP receiver, batch processor, `awsxray` and `awsemf` exporters (`ValueX/<env>`), health port 13133 and `essential=false`. Give the task role the required export permissions; keep secret references out of plaintext. Reuse existing `/justqlic/<env>/<service>` groups, `awslogs` and 7/14/30-day Dev/Staging/Prod retention. Keep private AI connectivity.
- [x] Set OTLP endpoint, service/version and environment; align release metadata with the deployment workflow (US-136). Set JSON and INFO on AWS, suppress SQL/bind logging in AWS Dev, preserve Prod root WARN/application INFO. Exclude health traffic. Set `OTEL_TRACES_SAMPLER` to parent-based ratio sampling: Dev 25%, Staging 10%, Prod 5%. Errors are always logged and counted (logs and metrics are not sampled); error traces are sampled, not guaranteed. Enable Application Signals only in Prod.
- [x] Extend `modules/observability` rather than duplicating US-134 budgets or SNS. Build platform health, listing, payments, shipping, communication and AI dashboards. Route LLD 8.4 alarms (ECS/ALB/p95, RDS, Redis, OpenSearch, SES and DLQ age as resources become available) to the existing alert topic; include environment, service, metric, threshold and runbook. Use HLD 16.1 SLOs. Dashboards use new names only: observability is not deployed on AWS, so no old series exist to overlap. If a legacy series is found in CloudWatch, add metric math for one release; no application alias either way.
- [ ] **Removal gate (verified in Dev):** with deployment approval, exercise a Dev backend-to-AI request and a retry/error. Use the response ID to find both services' JSON logs and linked X-Ray spans; verify actual CloudWatch business metrics and test SNS delivery. If evidence is missing, keep the old export path and leave the gate open. Staging is created by US-137: repeat the same check there and add it to the US-137 go-live checklist.
- [ ] After the gate passes, Remove Prometheus registry/exposure/scrape, Logstash-specific settings, Grafana-style config, Python `prometheus_client`, `/metrics` and the superseded formatter. Recheck both health endpoints and export after removal.

## Test plan

| Criteria | Test and passing evidence |
|---|---|
| A1 | JUnit HTTP tests: valid, absent and malformed correlation IDs; anonymous vs authenticated caller with spoofed `user_id`; journey/client headers; success, validation error and security rejection. Header equals envelope ID wherever an envelope exists. Same thread on next request has no previous identity/context. |
| A2 | Exercise each execution boundary, including event without request, two successive scheduled runs, outbox and WebSocket. Compare expected correlation and parent span; assert job IDs differ and pooled threads never inherit stale MDC. Stub outbound calls; verify both headers, valid parentage across Java/Python and fresh trace for malformed `traceparent`. |
| A3, A5 | Capture actual Java/Python JSON and exported spans. Assert required fields, module and event names, active IDs, log selection and levels. Trigger one handled exception: assert exactly one classified log, span exception and increment; unchanged public error contract. Parameterize secrets, OTPs, tokens, Aadhaar, full mobile/email, raw prompts and images; none appear in serialized output. |
| A4 | Compare registered instruments to inventory and verify bounded dimensions. Reject ID labels, raw routes/messages and unexpected labels/values. Stub failed-then-successful and exhausted provider retries: N attempt spans, one final outcome, correct error count. Verify neutral payment/escrow labels. |
| A2, A4, A5 | Pytest concurrent FastAPI calls with different IDs; force one to fail and check no context leak. Verify AI instrumentation, cascade metrics and allowed tags, the old-to-new AI metric mapping, health exclusion, no Langfuse import or call when disabled. |
| A1, A3 | `/actuator/health` returns `X-Correlation-Id` but produces no log line, span or MDC. |
| A6 | Terraform format/validate, TFLint, Checkov and reviewed plan: sidecars only for intended services, IAM, log retention, dashboards and alarm routing. In Dev check collector failure leaves app healthy; verify the Dev removal-gate evidence above, no legacy scrape endpoints after switch, no health traces/logs. |

## Validation checklist

- [x] A1-A2: follow one success and one failure end to end; verify identity, cleanup, requestless work, retry and invalid headers without changing client behavior.
- [x] A3-A5: validate canonical output, one exception workflow, inventory and dimension allowlists, privacy, audit separation, health exclusions and volume controls. No legacy X-Ray SDK or new vendor.
- [ ] A6: attach Dev evidence for both services and an SNS test; do not equate Terraform validation or a local exporter with a successful cutover. The Staging re-check is recorded in the US-137 checklist.
- [x] Build/test the changed services; target **>90% coverage** on changed application code. Run Checkstyle then SonarQube, Python repo lint/type/test checks and infrastructure checks. Fix findings before requesting approval to push.
- [x] Write the story manual testing guide with correlation lookup, alarm and cutover checks. Update HLD Part 8, Sprint 6A LLD (O-10 and section 4.3 health wording, section 7 AI tag allowlist, Dev-first verification, no dashboard overlap) and affected Sprint 3-6/13 metric definitions to match verified behavior. Reword the story's Definition of Done from "in staging" to Dev, with the Staging check owned by US-137. Reconcile every criterion and open decision before marking done.

## Open gaps / questions

No open gaps remain. Decisions accepted by the user on 2026-12-10:

1. **Sampling (LLD O-10):** keep head sampling at Dev 25%, Staging 10%, Prod 5%. Errors are always logged and counted; error traces are sampled, not guaranteed. Tail sampling in the collector is a possible later option.
2. **Health response:** `/actuator/health` always returns `X-Correlation-Id` but emits no log, span or MDC.
3. **Python metric inventory:** `ai_photo_search_*` becomes `valuex.ai.photo_search.*`; `tier` becomes `cascade_step`; `outcome` becomes `status`; token direction moves into the metric name; the AI tag allowlist adds the fixed sets `reason`, `served_tier`, `reference_tier` and `agrees`.
4. **Verification and overlap:** the removal gate is verified in Dev; the Staging re-check moves to the US-137 checklist. No old/new dashboard overlap is built unless a legacy series is found in CloudWatch.

## Implementation notes (as built, 2026-12-10)

Deviations from this plan, each with its reason. The LLD ([Sprint 6A, section 4.3.1](./LLD/Sprint-6A-Deployment-Observability-LLD.md)) holds the detail.

| Plan said | As built | Why |
|---|---|---|
| Route business meters through `BusinessMetrics` | `BusinessMetrics` owns the new meters; the 136 existing meters keep `MeterRegistry` call sites with new names, held to the rules by `TelemetryMeterFilter` and `MetricInventoryTest` | A facade would have changed about 70 classes and their tests for no extra guarantee |
| Allow only the HLD tags | HLD tags plus the bounded sets the existing meters use (`reason`, `outcome`, ... `key`, `actor`, `error_class`); the administrator-id tag on `communication.evidence.reads` was removed | The existing meters could not be renamed to fit without losing information; an administrator id is unbounded |
| A `TaskDecorator` for scheduled jobs | `JobObservationHandler` (Spring's scheduled-task observation) | Spring decorates the executor's future task, which hides the job class, so `job.<ClassName>` could not be named |
| Micrometer "exported through OpenTelemetry" | `micrometer-registry-otlp` to the sidecar; the agent exports traces only | Avoids a second metric pipeline and double-reported HTTP metrics |
| Logstash encoder reshaped to the canonical schema | `CanonicalLogLayout` (own Logback layout); the Logstash dependency stays until the removal change | The layout is small, testable and redacts; nothing is left to configure in the encoder |
| `IntegrationTelemetry` at every integration | Direct use in MSG91, Google, Shiprocket, LiveKit and the AI gateway clients; `IntegrationInstrumentation` wraps the payment, escrow, push and search ports | Keeps adapters and their tests unchanged and keeps payment and escrow vendor-neutral |
| Dashboards with old and new names | New names only | Nothing was deployed under the old names |
| `support.lookup` span | Not built | The support console is OBS-US-001 |
| Remove Prometheus, Logstash, `prometheus_client` | **Not done: waits for the Dev removal gate** (it needs a deployed Dev and AWS access) | Plan step 4 |
| (not in plan) | Application Signals in Prod cannot export with the ADOT collector (LLD O-19) | Found while building the sidecar |
| (not in plan) | The Dev, Staging and Prod task definitions change only when the US-136 pipeline registers a revision | `ignore_changes` on the task definition from US-134 |

### Verification evidence

- **Live run of the built image (2026-12-10, local):** the backend image booted with the ADOT agent attached, `LOG_FORMAT=json` and `LOG_LEVEL=INFO` against the local PostgreSQL, Redis and OpenSearch. `/actuator/health` answered 200 with `X-Correlation-Id`; a request with a supplied id and client headers returned the same id in the header and in `metadata.requestId`, and its log line carried the agent's `trace_id` and `span_id`, `correlation_id`, `journey_session_id` and the canonical fields, with the client-sent `user_id` ignored and no DEBUG lines. With the export switched on, a local OTLP receiver captured `valuex.api.error.count` (tags `error_class`, `http.route`, `status`), the other `valuex.*` meters and the resource attributes. This run found that Boot 4.2 did not start the OTLP registry on its own; fixed in `ObservabilityConfig` (see the LLD).
- Backend: `mvn verify` with 0 failures, checkstyle 0 violations, JaCoCo line coverage 99.5% for `common.observability` and 97.1% for the project (final numbers in the Verification evidence section of the plan).
- Backend: `mvn verify` ran 5,646 tests with 0 failures and 0 errors (13 skipped: live-provider smoke tests and a libvips test that need real credentials or tools). Checkstyle: 0 violations. JaCoCo line coverage: 99.5% for `common.observability`, 97.1% for the project; SonarQube new-code coverage 96.0%. SonarQube: 0 findings in the files of this story; 6 findings remain in other stories' files (`PhotoFacetService`, `PhotoQueryPlanner`, `PhotoSearchUsageRepository`, `PhotoSearchIntegrationTest`, `MediaStoragePropertiesTest`, `RedisKeyPrefixIntegrationTest`), which keep the quality gate red and are out of scope here.
- Image: the backend Docker image builds (agent downloaded and checksum verified), runs as the non-root user and boots with the agent attached.
- AI: `ruff check`, `ruff format --check` and `pytest --cov` pass; 387 tests, 99.52% coverage. A run against a local OTLP receiver delivered both traces (continuing the caller's `traceparent`) and `valuex.ai.*` metrics.
- Infra: `terraform fmt -check`, `validate` (Dev, Staging, Prod, shared), `tflint` and `checkov` pass. No `plan` or `apply` was run.
- Not verified here (needs Dev on AWS): sidecar failure leaving the app healthy, one request followed through logs, trace and metrics, a failed call, the SNS test. These are the removal gate (testing guide, G6).

**Status:** Approved

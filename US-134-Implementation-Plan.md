# US-134: AWS Foundation and Dev Environment - Implementation Plan

**Status:** Approved

## 1. Header

| Item | Value |
|---|---|
| Story | US-134 AWS Foundation and Dev Environment |
| Sprint | Sprint 6A - Deployment & Observability |
| Story points | 13 (proposed; not re-estimated after the 2026-12-09 scope additions) |
| Repos | `valuex-infra` (main work), `valuex-backend` (environment prefixes and small settings), `Documents` |
| Dependency | S0-006; the AWS Organization and the `nonprod` and `prod` accounts (created by the product owner); Hostinger DNS access; D-01 and D-10 (decided 2026-12-09) |
| Documents worktree | `C:\ValueX-Code\worktrees\US-134\Documents`, branch `docs/US-134-aws-foundation-dev` (based on the local branch `docs/hld-refresh-observability-release-plan`, which now carries the Sprint 6A documents, commit a3ad427; not on `origin/main` yet) |
| valuex-infra worktree | `C:\ValueX-Code\worktrees\US-134\valuex-infra`, branch `feature/US-134-aws-foundation-dev` (from `origin/main`) |
| valuex-backend worktree | `C:\ValueX-Code\worktrees\US-134\valuex-backend`, branch `feature/US-134-aws-foundation-dev` (from `origin/main`) |
| valuex-ai worktree | `C:\ValueX-Code\worktrees\US-134\valuex-ai`, branch `feature/US-134-aws-foundation-dev` (from `origin/main`), added at the product owner's request (G7) |

Scope boundary: US-134 builds all Terraform modules so they work for every environment, but applies only the **`nonprod` shared stack and the Dev environment**. Staging and Prod are applied in US-137. The ECS services start from a placeholder image; the real image and the pipeline are US-136. Telemetry (OpenTelemetry, JSON logs) is OBS-US-002; S3 adapter code is US-135; SES adapter code is US-149.

## 2. Story Recap

**As a** platform engineer **I want** the AWS foundation and the Dev environment defined in Terraform **So that** every environment can be created the same way.

Acceptance criteria (from `user-stories.md`, updated 2026-12-09):
1. Given `valuex-infra`, when Terraform is applied for `dev`, it creates the network, load balancer with TLS, ECS cluster with Fargate services for `valuex-backend` and `valuex-ai`, ECR, RDS PostgreSQL, ElastiCache, Amazon OpenSearch Service, S3, SES, Secrets Manager, IAM, and budget alerts in `ap-south-1`.
2. valuex-ai is reachable only from the backend.
3. No secret is stored in the repository or in plain task definitions.
4. Terraform state is remote in S3 with locking and is applied by a GitHub Actions pipeline with approval in Dev, Staging and Prod.
5. The DNS records Terraform outputs are added by hand at Hostinger.
6. The stack includes ElastiCache for Valkey, one NAT gateway in Prod, and the `web` and `admin` Fargate services with CloudFront in front (placeholder container answering `/healthz`).
7. Dev and Staging can share the PostgreSQL, Redis-compatible and OpenSearch stores because the backend adds an environment prefix to every Redis key and pub/sub channel and to the search index name and aliases, with unit tests proving no Redis key is built without the prefix.
8. Log groups are `/justqlic/<env>/<service>` with retention 7, 14 and 30 days; budgets are Prod INR 31,000 and Dev plus Staging INR 10,000 combined.

## 3. Design Reference

- [Sprint 6A LLD](LLD/Sprint-6A-Deployment-Observability-LLD.md): 1.3 environment summary, 4.5 prefixes, 4.7 graceful shutdown, 4.9 Redis TLS, 8.1 Terraform, 8.2 Terraform pipeline, 9.2 security, 9.3 cost, 11 decisions, 12 open items.
- [AWS Deployment Plan v1.0](HLD/JustQlic_AWS_Deployment_Plan_v1.0.md): section 1.1 overrides, 5 Terraform versus manual, 6 prerequisites, 7 Terraform design, 8 configuration per environment, 10 Phases 0 to 5, 11 cost controls, 12 security.

Key design points used here:
- Layout `bootstrap/{nonprod,prod}`, `modules/*`, `live/nonprod/{shared,dev,staging}`, `live/prod/all`; Terraform 1.11 or newer, `use_lockfile = true`, state bucket `justqlic-tfstate-<account-id>`, `ecs-service` uses `ignore_changes = [task_definition]`.
- `nonprod` VPC `10.10.0.0/16`: public subnets for the ALB and tasks (public IPs, locked-down security groups), private data subnets for RDS, cache and OpenSearch. Prod gets its own VPC and one NAT gateway (built in the module, applied in US-137).
- Shared nonprod stores: one RDS (databases `justqlic_dev`, `justqlic_staging`), one ElastiCache Valkey node, one OpenSearch domain; per-environment prefixes in code.
- Code facts verified in the backend worktree (2026-12-09): `server.shutdown: graceful` is set but no shutdown timeout; Redis keys are built as plain strings in `PresenceService` (`rt:presence:`), `RealtimePublisher` (`rt:u:`), `RealtimeTicketService` (`rt:ticket:`, `rt:ticket-rate:`), `WebSocketConfig` and `RedisRealtimeBus` (pattern `rt:u:*`), and other Redis users exist in `RedisCacheService`, `CallHeartbeats`, `QuoteCache`, `ShiprocketTokenManager`; the first search index name is `OpenSearchListingSearchAdapter.FIRST_INDEX = "valuex-listings-v1"` and aliases are `valuex.search.index.alias-read/write` in `ValuexProperties`.

## 4. Implementation Steps

### 4.0 Manual prerequisites (product owner, before the first apply)
- [ ] AWS Organization, `justqlic-nonprod` and `justqlic-prod` accounts, root MFA, IAM Identity Center groups (plan 6.1).
- [ ] First AWS Budget by hand; confirm the three account email addresses (D-16).
- [ ] GitHub organization on the Team plan; environments `infra-dev`, `infra-staging`, `infra-prod` with required reviewers (D-05).
- [ ] Hostinger access for the CNAME records.

### 4.1 valuex-infra: repository skeleton and bootstrap
- [ ] Create the layout of plan 7.1; `README.md` updated with the layout and the apply order; keep `docs/calls.md`, `push.md`, `realtime.md`.
- [ ] `bootstrap/nonprod` and `bootstrap/prod`: state bucket (versioned, encrypted, public access blocked), GitHub OIDC provider, roles `gha-terraform-plan` and `gha-terraform-apply`; run once locally.
- [ ] Provider and module version pinning; mandatory tags (`Project`, `Env`, `Owner`, `CostCenter`, `ManagedBy`); naming `justqlic-<env>-<component>`; second AWS provider alias for `us-east-1`.
- [ ] `.tflint.hcl`, `checkov` configuration, `.terraform-docs` or README per module.

### 4.2 valuex-infra: modules
- [ ] `network`: VPC, public and private subnets, route tables, S3 gateway endpoint, security groups `alb`, `backend`, `ai`, `web`, `admin`, `rds`, `redis`, `opensearch` (only `alb` takes 443 from the internet; `ai` accepts 8000 only from `backend`); optional single NAT for Prod.
- [ ] `data-postgres`: PostgreSQL 16, encryption, managed master secret, `rds.force_ssl=1`, backups 7 days, deletion protection and final snapshot variable (Prod).
- [ ] `data-redis`: ElastiCache for Valkey, encryption at rest and in transit, auth token in Secrets Manager.
- [ ] `data-search`: OpenSearch 2.17 VPC domain, fine-grained access control, internal user in Secrets Manager, HTTPS only.
- [ ] `storage-media`: six buckets `justqlic-{env}-{listing-media,listing-variants,profile-media,search-input,support-media,evidence}`, block public access, versioning, SSE-S3, lifecycle, CORS, CloudFront Origin Access Control for the media distribution.
- [ ] `ecr`: repositories `justqlic-backend`, `justqlic-ai`, `justqlic-web`, `justqlic-admin`; immutable tags, scan on push, lifecycle policy.
- [ ] `ecs-cluster`: cluster, Service Connect namespace, Container Insights off outside Prod.
- [ ] `ecs-service`: task definition, service, autoscaling, `awslogs` to `/justqlic/<env>/<service>`, secrets by `valueFrom`, task and execution roles with least privilege, ADOT sidecar placeholder, `ignore_changes = [task_definition]`; reused for backend, ai, web and admin.
- [ ] `edge-api`: ALB (HTTPS only, HTTP redirect, health check `/actuator/health`, idle timeout set above the realtime ping interval), regional ACM certificate, host rules for `api`, `web`, `admin`, secret origin header rule; WAF resource behind a Prod-only variable.
- [ ] `edge-web`: CloudFront distributions `web`, `admin` (ALB origin with `X-Origin-Verify`), `media` (S3 origin); certificates in `us-east-1`; security response headers policy.
- [ ] `secrets`: secret containers per environment (list from plan section 8 plus `INTERNAL_API_KEY`, `AI_GATEWAY_API_KEY`, `SEARCH_INTERNAL_API_KEY`, origin header), read policies per task role; no values.
- [ ] `ses`: domain identity `justqlic.com`, DKIM, MAIL FROM, configuration set, event destination to SNS then SQS with a dead-letter queue.
- [ ] `observability` (US-134 part only): log groups with retention, SNS topic and email subscription, AWS Budgets and Cost Anomaly Detection. Alarms, dashboards and the ADOT collector are OBS-US-002.
- [ ] `github-oidc`: roles `gha-ecr-push` and `gha-deploy-dev` (the Staging and Prod deploy roles are added in US-136 and US-137).

### 4.3 valuex-infra: live stacks and pipeline
- [ ] `live/nonprod/shared`: network, shared RDS, Valkey, OpenSearch, ALB, ECR, cluster.
- [ ] `live/nonprod/dev`: buckets, secrets, services (`backend`, `ai`, `web`, `admin`) with a placeholder image, CloudFront, Dev host names (`dev.justqlic.com`, `api.dev...`, `admin.dev...`, `media.dev...`), Dev budget.
- [ ] `live/nonprod/staging` and `live/prod/all`: written, validated with `plan` only, **not applied** (US-137).
- [ ] Placeholder images for `web` and `admin` (answer `GET /healthz`) and a placeholder for the first backend and AI task; decide the source (see gap G4).
- [ ] `.github/workflows/terraform-plan.yml` (fmt, validate, tflint, checkov, plan per changed stack, plan comment) and `terraform-apply.yml` (plan, then apply after approval for Dev, Staging and Prod through the three GitHub environments), using OIDC.
- [ ] Terraform outputs listing every Hostinger CNAME (ACM validation, SES DKIM and MAIL FROM, application hosts).
- [ ] Cost control (plan 11.2, decision G6): an EventBridge Scheduler job **stops** the Dev ECS services (desired count 0) and the shared RDS instance every night; **nothing is ever started by a schedule**. Dev is started by hand when someone needs it: a `workflow_dispatch` workflow `env-power` (inputs: environment, action `start` or `stop`; assumes a small `gha-env-power` role through OIDC) and the same steps in the runbook as AWS CLI commands. The nightly stop also covers RDS's automatic restart after 7 days. The stop runs at 22:00 IST every day including weekends (Terraform variable, schedule timezone `Asia/Kolkata`). Applied to Dev only in this story; Staging gets the same module in US-137.
- [ ] Runbook `docs/bootstrap-and-apply.md`: manual steps, apply order, secret entry, DNS records, verification.

### 4.4 valuex-backend (feature branch from `origin/main`)
- [ ] `common/redis/RedisKeys` (new): single helper applying `valuex.redis.key-prefix` (`REDIS_KEY_PREFIX`, default empty) to keys and channels.
- [ ] Use `RedisKeys` in `PresenceService`, `RealtimePublisher`, `RealtimeTicketService`, `WebSocketConfig` and `RedisRealtimeBus` (subscriber pattern `{prefix}rt:u:*`), `RedisCacheService`, `CallHeartbeats`, `QuoteCache`, `ShiprocketTokenManager`, and any further `StringRedisTemplate`/`RedisTemplate` call site found by search; add the property to `ValuexProperties`.
- [ ] Search: `valuex.search.index.name-prefix` (`SEARCH_INDEX_PREFIX`, default empty) applied to `FIRST_INDEX` and to the read and write aliases and any other index name literal found by searching `"valuex-`; the reindex job creates generations under the same prefix.
- [ ] `spring.data.redis.ssl.enabled=${REDIS_SSL_ENABLED:false}` in `application.yml`.
- [ ] `spring.lifecycle.timeout-per-shutdown-phase=30s` next to the existing `server.shutdown: graceful`.
- [ ] Document the new variables in the backend README or `.env` example and in the testing guide.

### 4.4a valuex-ai (feature branch from `origin/main`)
Findings from the worktree (2026-12-09): the Dockerfile is `python:3.12-slim`, non-root, exposes 8000, and has no `HEALTHCHECK`; the health route is `GET /health` (not `/actuator/health`); the service refuses to start when `INTERNAL_API_KEY` or `BACKEND_INTERNAL_API_KEY` is empty or when a configured provider's key variable is missing (`app/core/config.py`); callers send `X-Internal-Api-Key`.
- [ ] Decide the exact key pairing and write it into the Terraform secret list: backend `AI_GATEWAY_API_KEY` must equal AI `INTERNAL_API_KEY`, and backend `VALUEX_INTERNAL_API_KEY` must equal AI `BACKEND_INTERNAL_API_KEY` (verify both pairs in the code before fixing the secret names; if they differ, one shared secret feeds two variable names in the task definitions, no code change).
- [ ] ECS health check for the `ai` task defined in the task definition with a Python one-liner against `/health` (the image has no `curl`); no Dockerfile change unless the one-liner cannot be used (then add a `HEALTHCHECK` in the Dockerfile).
- [ ] Confirm the variables the AI service reads (`INTERNAL_API_KEY`, `BACKEND_INTERNAL_API_KEY`, the backend base URL, provider key variables such as the OpenAI key, `config/ai.example.yaml`) and map each to a task environment variable or secret in the `ecs-service` module; confirm the backend base URL the AI service uses (via Service Connect name) is configurable.
- [ ] Security group rule: `ai` may call `backend` (the AI service calls the backend internally); inbound to `ai` stays backend-only.
- [ ] Any code change found necessary by the checks above (expected: none; Prometheus and logging changes are OBS-US-002).

### 4.5 Documents
- [ ] Testing guide `US-134-Testing-Guide.md` (manual: bootstrap, apply to Dev, connectivity checks, DNS steps, security group checks, prefix isolation check).
- [ ] LLD Sprint 6A: record any deviation in a change-log row; update the Deployment Plan if module names or variables differ.

### 4.6 Verification against Dev (manual, after the first apply)
- [ ] Add the Hostinger CNAMEs; certificates become Issued.
- [ ] RDS, Valkey and OpenSearch are reachable only from the `backend` and `ai` task security groups.
- [ ] `ai` is not reachable from the internet nor from `web` or `admin`.
- [ ] `terraform plan` shows no changes after apply (idempotent); no secret value in state outputs or the repository.
- [ ] Budget alert test email received; SNS subscription confirmed.

## 5. Test Plan

Terraform has no unit-test or Sonar equivalent in this project; the >90% coverage rule applies to the backend code. Infrastructure is verified by static checks, plan review and a real apply to Dev.

| # | Test | Maps to |
|---|---|---|
| T1 | `terraform fmt -check`, `validate`, `tflint` pass for every stack in CI | AC1 |
| T2 | `checkov` has no high findings (documented suppressions only) | AC3 |
| T3 | `terraform plan` succeeds for `nonprod/shared`, `nonprod/dev`, `nonprod/staging`, `prod/all` | AC1, AC6 |
| T4 | A policy or script check that no `*.tf` or `*.tfvars` file holds a secret value (secret containers only) | AC3 |
| T5 | First `apply` to Dev through the pipeline, after approval; a second plan is empty | AC1, AC4 |
| T6 | Network checks from 4.6 (data stores and `ai` reachable only from the allowed security groups) | AC1, AC2 |
| T7 | The placeholder `web`, `admin` services answer `/healthz` through CloudFront and the ALB; the ALB cannot be reached around CloudFront without the origin header | AC6 |
| T8 | Backend unit tests: `RedisKeys` applies the prefix to keys and channels, empty prefix leaves keys unchanged | AC7 |
| T9 | Backend source-scan test: no Redis call site builds a key without `RedisKeys` | AC7 |
| T10 | Backend integration test (Testcontainers Redis): two contexts with prefixes `dev:` and `staging:` do not receive each other's pub/sub messages or read each other's keys | AC7 |
| T11 | Backend test: index name and both aliases carry the prefix; empty prefix keeps today's names | AC7 |
| T12 | Backend config test: `REDIS_SSL_ENABLED` and shutdown timeout bind correctly | AC1 |
| T13 | Backend build: `mvn clean verify`, Checkstyle, SonarQube scan, coverage above 90 percent on new code | project rule |
| T14 | Dev smoke: log groups exist with 7-day retention; budget and SNS email work | AC8 |
| T15 | The nightly stop job stops the Dev services and RDS; nothing restarts them; the `env-power` start workflow brings Dev back to a healthy state | G6 |

## 6. Validation Checklist

- [ ] AC1: every listed resource exists in Dev (network, ALB with TLS, ECS cluster, backend and ai services, ECR, RDS, Valkey, OpenSearch, S3, SES, Secrets Manager, IAM, budgets) in `ap-south-1`.
- [ ] AC2: `ai` reachable only from `backend`.
- [ ] AC3: no secret in Git, Terraform variables or plain task definitions (`valueFrom` only).
- [ ] AC4: remote state in S3 with `use_lockfile`; the apply workflow waits for approval in all three environments.
- [ ] AC5: Terraform outputs list every Hostinger record; the runbook explains adding them.
- [ ] AC6: Valkey; NAT module present for Prod; `web` and `admin` services and CloudFront with `/healthz` placeholders.
- [ ] AC7: prefixes implemented and tested (T8 to T11).
- [ ] AC8: log group names and retention; budgets Prod INR 31,000 and nonprod INR 10,000.
- [ ] Edge cases: apply with the placeholder image; ACM certificate waiting for DNS validation (apply re-run after the CNAME); `us-east-1` provider alias; state lock held by a failed run.
- [ ] Error scenarios: apply rejected at approval leaves no change; failed apply is re-runnable; destroy protection on RDS and state bucket.
- [ ] Backend: Checkstyle clean, SonarQube clean, coverage above 90 percent on new code, branch rebased on `origin/main` before push.
- [ ] Testing guide written; LLD and Deployment Plan updated for deviations.

## 7. Open Gaps / Questions

| # | Gap | Needed |
|---|---|---|
| G1 | **Agreed 2026-12-09 as stated:** the ceiling is INR 10,000 combined, the LLD estimate is INR 11,400 to 15,800 (LLD O-2). AWS Budgets are normally in USD; the INR figure needs a conversion rate | Still to be settled before the first apply: raise, or cut cost; the USD figure uses the plan's INR 88 per USD unless told otherwise |
| G2 | The AWS accounts, SSO groups, account email addresses (D-16), AWS Support plan (D-11) | Product owner, before 4.1 can run |
| G3 | Terraform and AWS provider versions to pin, and the ElastiCache Valkey engine version and OpenSearch instance details | Confirm current versions at implementation time |
| G4 | **Agreed 2026-12-09:** placeholder images (a tiny image answering `/healthz`, plus the paths the first backend and AI tasks need) are built once and pushed to ECR by hand | Closed; the exact image and its health paths (`/actuator/health` for backend, `/health` for ai, `/healthz` for web and admin) go in the runbook |
| G5 | **Decided 2026-12-09: ECS Service Connect** for `valuex-ai` (name `valuex-ai`, port 8000; `AI_GATEWAY_BASE_URL` points at it). The Service Connect proxy adds a little CPU and memory to each task; size the `ai` and `backend` tasks after measuring in Dev | Closed |
| G6 | **Decided 2026-12-09:** the nightly stop is part of US-134 for Dev, but **no schedule ever starts anything**; users start Dev or Staging by hand (workflow or CLI) | Closed. Note: the shared RDS serves both Dev and Staging, so starting either environment starts it for both |
| G12 | **Decided 2026-12-09:** the nightly stop runs at 22:00 IST, every day including weekends (EventBridge Scheduler timezone `Asia/Kolkata`) | Closed |
| G7 | **Closed:** `valuex-ai` added (section 4.4a). Findings: health route is `/health`, no Dockerfile `HEALTHCHECK`, startup fails without `INTERNAL_API_KEY` and `BACKEND_INTERNAL_API_KEY`; the backend and AI variable names for the two shared keys differ and the pairing must be verified (section 4.4a) | Verify the pairing during implementation |
| G8 | **Agreed:** the backend `LOG_FORMAT` and JSON logging in AWS Dev belong to OBS-US-002; until then Dev logs are plain text at the `dev` profile's level | Closed |
| G9 | **Agreed:** other Redis users and index-name literals are found by search at implementation time; the list in 4.4 may grow | Closed |
| G10 | **Agreed:** the Documents worktree is based on the local docs branch, which is not yet pushed; documents are pushed or merged before the story branch is pushed | Closed; the push itself is asked at the end of implementation |
| G11 | **Agreed:** Application Signals and ADOT sidecars are created disabled or as placeholders here; their enabling is OBS-US-002 | Closed |


## 8. Implementation deviations (recorded 2026-12-10)

| # | Planned | Implemented | Why |
|---|---|---|---|
| 1 | `RedisKeys` helper used at every call site (T8, T9) | `PrefixedStringRedisSerializer` is the key serializer of `stringRedisTemplate` and `redisTemplate`; `prefixCacheNameWith` for the Spring cache; the realtime subscriber pattern is prefixed in `RedisRealtimeBus`. Tests: serializer unit tests, `RedisConfigTest`, `RedisKeyPrefixIntegrationTest` (Testcontainers) | One point covers every Redis user (cache service, call heartbeats, quote cache, Shiprocket token, realtime); no call site can be missed, so no source-scan test is needed |
| 2 | Not planned | The hand-built Lettuce connection factory now honours `spring.data.redis.ssl.enabled` (it ignored the Boot property) | Needed for Valkey TLS |
| 3 | One ECS cluster | One cluster and one Service Connect namespace per environment | Dev and Staging share an account; separate isolation and stop scheduling |
| 4 | Separate SES modules | One `ses` module (identity, configuration set, SNS to SQS feedback, DLQ) | Smaller surface |
| 5 | Not planned | `modules/environment` composes one environment | Dev and Staging are generated from one definition |
| 6 | Secret containers only | Redis auth token, OpenSearch master password and origin header are generated by Terraform and live in the encrypted state | No manual step for values only AWS needs |
| 7 | RDS Performance Insights | Not enabled | Unsupported on db.t4g.micro and small |
| 8 | ECR | Images immutable; placeholder tag `placeholder` | Avoids tag overwrite |
| 9 | checkov with no high findings | 0 failures; real findings fixed (default security group, RDS log exports, multipart upload lifecycle); other checks suppressed with reasons in `.checkov.yaml` | Plan T2 |

Verification results: backend `mvn clean verify` 5,505 tests, 0 failures; Sonar coverage 93.6 percent, no issue in changed files (7 pre-existing issues elsewhere); Terraform fmt, validate (6 roots) and checkov (799 passed, 0 failed) clean; tflint warnings only (missing `required_version` in modules).

### New open gap
| G13 | Which AI provider and tier configuration and keys (for example `GOOGLE_API_KEY`) valuex-ai needs in AWS; only `OPENAI_API_KEY` and the internal keys are provisioned | Open, needs the product owner |

**Status:** Approved

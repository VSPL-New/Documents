# US-136 Implementation Plan: Continuous Deployment to Dev, Staging and Prod

## 1. Header

| Item | Value |
|---|---|
| Story | US-136, Continuous Deployment to Dev, Staging and Prod |
| Sprint | 6A, Deployment and Observability (proposed) |
| Story points | 8 |
| Dependency | US-134 (merged); US-135 also merged |
| Repos | valuex-infra, valuex-backend, valuex-ai, valuex-mobile (`valuex-web` and `admin-web` adopt the pipeline later, see G1) |
| Documents worktree | `C:\ValueX-Code\worktrees\US-136\Documents`, branch `docs/US-136-cd-dev-staging-prod` |
| valuex-infra worktree | `C:\ValueX-Code\worktrees\US-136\valuex-infra`, branch `feature/US-136-cd-dev-staging-prod` |
| valuex-backend worktree | `C:\ValueX-Code\worktrees\US-136\valuex-backend`, branch `feature/US-136-cd-dev-staging-prod` |
| valuex-ai worktree | `C:\ValueX-Code\worktrees\US-136\valuex-ai`, branch `feature/US-136-cd-dev-staging-prod` |
| valuex-mobile worktree | `C:\ValueX-Code\worktrees\US-136\valuex-mobile`, branch `feature/US-136-cd-dev-staging-prod` |
| Base | `origin/main` at 2026-12-10 |

## 2. Story Recap

**As a** developer **I want** a pipeline that deploys a tested build to each environment **so that** releases are repeatable and can be rolled back.

Acceptance criteria (`user-stories.md`):
1. AC1: a merge to `main` that passes CI pushes the backend and AI images to ECR and deploys them to Dev.
2. AC2: the same image digest is promoted to Staging and then Prod, never rebuilt; Prod needs approval.
3. AC3: CI adds image and dependency scanning.
4. AC4: Android has `dev`, `staging` and `prod` flavors with different application ids.
5. AC5: GitHub Actions uses short-lived AWS credentials (OIDC), no stored access keys.
6. AC6: database migrations run once per deployment; a failed health check rolls the service back.
7. AC7: mobile builds per environment point to that environment's API and Firebase project.
8. AC8: the same pipeline builds, scans and deploys the `web` and `admin` container images, validated with a placeholder container until the apps exist.
9. AC9: Staging and Prod promotions both need approval (GitHub Team environments); Terraform applies need approval in all three environments (already built in US-134).

Out of scope: Play Store and App Store release (US-139, US-140); building the web and admin apps and their release (US-147); iOS flavors (O-12).

## 3. Design Reference

Sprint 6A LLD (`LLD/Sprint-6A-Deployment-Observability-LLD.md`): section 8.3 (CD flow), 5.1 (mobile flavors), 8.2 (Terraform pipeline), 9.1 and 9.2, open items O-8, O-9, O-12, O-15. AWS Deployment Plan sections 9.1 to 9.8.

Already in place (read from the merged code):

| Area | State |
|---|---|
| Terraform | `modules/ecr`: `justqlic-<name>` repositories in both accounts, immutable tags. `modules/github-oidc`: roles `gha-ecr-push`, `gha-deploy-dev` (trust `refs/heads/main`, repositories `valuex-backend`, `valuex-ai`, `valuex-web`), `gha-env-power`. `modules/ecs-service`: rolling update 100/200 percent, circuit breaker with rollback, health grace period, and `ignore_changes = [task_definition, desired_count]` so deploys do not fight Terraform. Terraform apply pipeline with approval per environment. |
| Backend CI | `backend-ci.yml`: `mvn verify` (checkstyle, tests, 65 percent gate), Sonar, and a `docker` job on `main` that builds a local image only; no push. Dockerfile has a `HEALTHCHECK`. Flyway runs at start. |
| AI CI | `ai-ci.yml`: ruff, pytest with coverage, image build only. Image has no `curl`; its health route is `/health` on 8000. |
| Mobile | `mobile-ci.yml` (85 percent coverage gate, debug APK with `config/dev_android.json`, iOS debug build). `android/app/build.gradle.kts` still has `applicationId = "com.valuex.valuex_mobile"`, debug signing for release, no flavors, and applies the Google Services plugin only if `google-services.json` exists. `config/staging.json` and `prod.json` hold placeholder `.invalid` hosts. |
| Web | `valuex-web` holds a static coming-soon page and no Dockerfile; there is no admin repository. |

Key design decisions (from the LLD, applied here):
- Build once, tag `sha-<commit>`, scan, push to the nonprod ECR; Dev deploys automatically after the build; Staging and Prod are promoted by `workflow_dispatch` or tag with the same digest.
- Deploy by describing the service's current task definition, replacing only the image (by digest), registering a new revision and updating the service. Terraform keeps owning everything else.
- Health: wait for the service to reach a steady state (the circuit breaker rolls back on failure), then run the smoke script. Flyway runs at backend start, so a migration runs once per deployment; a failed migration fails the health check and triggers the rollback.
- Prod: copy the same digest from the nonprod ECR to the Prod ECR (registry-to-registry copy that keeps the digest), then deploy with the Prod role.

## 4. Implementation Steps

### 4.0 Manual prerequisites (product owner, before the pipelines can run)
- [ ] GitHub environments in each service repository: `staging` and `production` with required reviewers (Team plan, D-05); `production` limited to tags `v*`.
- [ ] Repository variables per service repository: role ARNs and account ids (`AWS_REGION`, `ECR_PUSH_ROLE_ARN`, `DEPLOY_DEV_ROLE_ARN`, `DEPLOY_STAGING_ROLE_ARN`, `DEPLOY_PROD_ROLE_ARN`, and the account ids).
- [ ] Firebase projects for dev, staging and prod and their `google-services.json` files (G6); upload keystore and its passwords (G7).
- [ ] US-134 stacks applied so that clusters, services and ECR repositories exist.

### 4.1 valuex-infra
- [x] `modules/github-oidc`: add `gha-deploy-staging` (nonprod account; trust `environment:staging` of the service repositories), `gha-deploy-prod` and `gha-ecr-push` for the Prod account (trust `environment:production`), and `gha-ecr-pull` in nonprod for the Prod promotion (read-only on `justqlic-*`, trust `environment:production`). Policies limited to the environment's cluster and `iam:PassRole` on its task roles, as `gha-deploy-dev`. Add `admin-web` and keep `valuex-web` in `service_repositories` so their roles are trusted from day one (G1).
- [x] Wire the new roles in `live/nonprod/shared` and `live/prod/all`; outputs list the role ARNs for the repository variables.
- [x] Shared reusable workflows (G2): `_build-image.yml` (build once, Trivy image scan, push `sha-<commit>`, SBOM artifact, output digest), `_deploy.yml` (assume role, render task definition with the digest, register, update service, wait for steady state, smoke script, rollback on failure and a clear summary), `_promote.yml` (verify the digest runs in the previous environment, copy to the Prod ECR when promoting to Prod), `_rollback.yml`.
- [x] `scripts/render-task-definition.sh` (jq: strips read-only fields, replaces the container image), `scripts/smoke.sh` (health, public listing search, listing detail, AI health through the backend; login and realtime ticket only with a configured test account, G5), `scripts/copy-image.sh` (digest-preserving copy).
- [x] Placeholder `web` and `admin` image (G1): `placeholder/` with a tiny server answering `/healthz`, built and promoted through the same shared workflows so the path is proven before the React apps are deployable. The shared workflows take `context` and `dockerfile` inputs so `valuex-web` and `admin-web` only need a thin caller workflow once their React apps have a Dockerfile (US-147); no change is made to either repository in this story.
- [x] `terraform fmt`, `validate`, `tflint`, `checkov` clean; `actionlint` and `shellcheck` on workflows and scripts.

### 4.2 valuex-backend
- [x] `backend-ci.yml`: add dependency scan (Trivy filesystem scan of `pom.xml`, fail on fixable HIGH and CRITICAL, G4) and keep the existing gates. The `docker` job becomes the call to the shared build-image workflow on `main`.
- [x] New workflows `deploy-dev.yml` (after the build on `main`), `promote.yml` (`workflow_dispatch`: `environment`, `image_sha`), `release.yml` (tag `vX.Y.Z`: GitHub Release with image digests and notes, then promote to Prod through the `production` environment), `rollback.yml` (`environment`, `task_definition_revision`), all calling the shared workflows.
- [x] A PR template checklist line: "migration is backward compatible with the previous version" (O-15).
- [ ] Confirm the Dockerfile and health grace period suit ECS (measure start-up in Dev, set `health_check_grace_seconds` through Terraform if needed). Needs a running Dev service (4.6).

### 4.3 valuex-ai
- [x] Same workflow set as the backend; dependency scan of `requirements*.txt` with Trivy; image health check by the task definition's Python one-liner (already in Terraform).

### 4.4 valuex-mobile (Android only)
- [x] `android/app/build.gradle.kts`: product flavors `dev`, `staging`, `prod` with application ids `com.justqlic.app.dev`, `com.justqlic.app.staging`, `com.justqlic.app`, labels per flavor, flavor source sets for `google-services.json` (G6), release signing from `key.properties` or environment (no keystore in Git, debug signing removed for release).
- [x] `config/dev.json`, `config/staging.json`, `config/prod.json` with the environment's API host and keys (G8); local `dev_*` files stay.
- [x] `tool/check_env_configs.sh`: each file is valid JSON, `ENV` matches the file name, `API_BASE_URL` is https and not `.invalid` for AWS environments; run in CI.
- [x] `mobile-ci.yml`: `build-<env>` jobs run `flutter build apk --flavor <env> --dart-define-from-file=config/<env>.json` (and `appbundle` for prod), upload the signed APK as an artifact; PR builds use the debug-signed `dev` flavor.
- [x] Update the README with the flavor commands.

### 4.5 Documents
- [x] Testing guide `US-136-Testing-Guide.md` (pipeline dry run, promotion, rollback, mobile flavors).
- [x] LLD 8.3 and 5.1 change-log row for deviations; update the Deployment Plan if role names or workflow names differ.

### 4.6 Verification against AWS (manual, after the prerequisites)
- [ ] Merge to `main` of backend and AI deploys to Dev automatically; the service reaches a steady state; smoke passes.
- [ ] Promote the same `image_sha` to Staging (approval requested) and to Prod by tag (approval requested); the running digests are identical in all three.
- [ ] Force a failing health check in Dev: the circuit breaker rolls back and the workflow fails.
- [ ] `rollback` to the previous revision works.
- [ ] No long-lived AWS key exists in any repository secret.

## 5. Test Plan

Workflows cannot be unit tested against AWS locally, so the plan combines static checks, script tests and a real run.

| # | Test | Maps to |
|---|---|---|
| T1 | `actionlint` and `shellcheck` pass for every workflow and script | AC1, AC2 |
| T2 | `render-task-definition.sh` test (bats or a shell test with fixture JSON): image replaced by digest, read-only fields removed, other fields unchanged | AC1, AC2 |
| T3 | `copy-image.sh` and `promote` logic tested with a mock `aws` and `docker` on the path: refuses when the digest is not running in the previous environment; copies when it is | AC2 |
| T4 | `smoke.sh` tested against a local stub server: passes, fails on a bad status, skips login steps when no account is configured | AC1, AC6 |
| T5 | Trivy scans run in the backend and AI CI and fail on a seeded fixable HIGH vulnerability (checked once on a scratch branch, not kept) | AC3 |
| T6 | Terraform: `fmt`, `validate`, `tflint`, `checkov` for the new roles; `terraform plan` shows only the new roles and outputs | AC5, AC9 |
| T7 | Trust policy review: Dev role trusts `refs/heads/main`; Staging and Prod roles trust only their environments; no `*` subject | AC5 |
| T8 | Mobile: `flutter build apk --flavor dev|staging|prod` in CI; `tool/check_env_configs.sh`; a test that reads the merged manifest and asserts the three application ids and labels | AC4, AC7 |
| T9 | Existing mobile checks (format, analyze, tests, 85 percent coverage) stay green | project rule |
| T10 | Section 4.6 on Dev and Staging (and Prod when it exists): deploy, promote, rollback, forced failure | AC1, AC2, AC6, AC8 |
| T11 | Backend and AI existing builds, checkstyle, Sonar and coverage stay green | project rule |

## 6. Validation Checklist

- [ ] AC1: merge to `main` builds, scans, pushes and deploys backend and AI to Dev.
- [ ] AC2: the same digest runs in Dev, Staging and Prod; nothing is rebuilt; Staging and Prod ask for approval.
- [ ] AC3: dependency scan and image scan run in CI and gate the build.
- [ ] AC4: three Android flavors with the three application ids; the old `com.valuex.valuex_mobile` is gone.
- [ ] AC5: no stored AWS keys; role trusts are as designed.
- [ ] AC6: migrations run once per deployment (Flyway at start); a failed health check rolls back (circuit breaker and the workflow result).
- [ ] AC7: each flavor builds with its own config and Firebase file.
- [ ] AC8: web and admin placeholder images go through build, scan, deploy and promote.
- [ ] AC9: approvals configured for Staging and Prod; Terraform apply approvals unchanged.
- [ ] Edge cases: promotion of a digest that was never deployed to the previous environment is refused; two promotions at once are serialized (`concurrency` per environment); failed deploy leaves the previous revision serving traffic.
- [ ] Error scenarios: expired or missing role, ECR scan finding, unhealthy tasks, smoke failure, copy failure to the Prod ECR; each fails the workflow with a readable message and no partial promotion.
- [ ] Testing guide written; LLD and Deployment Plan updated for deviations.

## 7. Open Gaps / Questions

| # | Gap | Proposed handling |
|---|---|---|
| G1 | `valuex-web` will become a React application (development about to start) and `admin-web` is a new React repository that currently holds only a README. Neither has a Dockerfile or build yet. | **Decided by the product owner:** both are real repositories. This story proves the web and admin path with a placeholder image in `valuex-infra/placeholder/` and makes the shared workflows reusable by both through `context` and `dockerfile` inputs. Their thin caller workflows are added with the React apps (US-147); both repositories are already trusted by the OIDC roles. |
| G2 | Where the workflow logic lives. The LLD says one set per service repository. | Put the logic once in reusable workflows in `valuex-infra` and keep thin caller workflows in each service repository. Needs the Actions setting that allows the organization's repositories to use `valuex-infra` workflows (private repository). Otherwise the logic is copied into each repository. |
| G3 | The LLD says the Prod role trusts the `production` environment and tags `v*`. An OIDC subject cannot be both `environment:production` and a tag ref. | Trust `environment:production` and enforce the tag rule in the GitHub environment (deployment tag policy `v*`) and tag protection. |
| G4 | Scan thresholds are not stated. | Trivy: fail on fixable HIGH and CRITICAL for both the filesystem and the image, with a reviewed `.trivyignore` for accepted findings. If the first run finds existing issues, report them before relaxing anything. |
| G5 | O-9: automated login in Staging and Prod needs a real MSG91 number or test mode. | Smoke covers health, public search, listing detail and AI health; the login and realtime steps run only when a test account is configured as secrets. |
| G6 | Firebase `google-services.json` per flavor: commit it or inject it in CI. | Keep it out of Git (ignored) and write it from a GitHub secret at build time; local developers keep their own file. Needs confirmation and the Firebase projects. |
| G7 | Upload keystore and passwords for signed builds. | Stored as repository secrets; created by the product owner; never in Git. The Prod application id `com.justqlic.app` cannot change after the first store release. |
| G8 | Values for `config/<env>.json`: API hosts, Google client ids, MSG91 widget id and token, PostHog keys. | API hosts from Terraform (`api` host of each environment); the rest supplied by the product owner. Until then the checker allows `.invalid` only for the keys that are not yet known and fails for `API_BASE_URL`. |
| G9 | SBOM format and storage. | Trivy CycloneDX file kept as a workflow artifact and attached to the GitHub Release (no OCI attestation, so the image digest stays a plain manifest). |
| G10 | Notifications (plan 9.8: SNS email on failures and Prod deploys) are not in the story. | Not included; the GitHub Release records each Prod deploy. Add later if wanted. |
| G11 | O-15: enforcing backward-compatible migrations in CI. | A PR template checklist item only, as the LLD proposes. |
| G12 | Real pipeline behavior needs AWS accounts, applied stacks, GitHub environments and variables. | Static and script tests prove the code; section 4.6 is run by hand once the prerequisites exist. |

## 8. Implementation Notes (deviations from the plan, found while building)

| # | Plan said | Built | Why |
|---|---|---|---|
| D1 | Separate `_promote.yml`; `deploy-dev.yml` file in each repository | One `_deploy.yml` (target `dev`, `staging` or `prod`); `deploy-dev` is a job of `backend-ci.yml` and `ai-ci.yml`; `promote.yml`, `release.yml`, `rollback.yml` are the other callers | Promotion is a deploy with a gate and a check; a job in the CI workflow passes the build straight on, so no extra trigger is needed |
| D2 | Repository variables for each role ARN | `NONPROD_ACCOUNT_ID` and `PROD_ACCOUNT_ID` only; the workflows build the ARNs from the fixed role names | Fewer settings to get wrong |
| D3 | Scripts read by the workflows from a checkout of `valuex-infra` | Composite actions `scripts` and `deploy` in `valuex-infra/.github/actions` | A reusable workflow cannot read files of the repository it lives in, and a checkout with the caller's token cannot read a second private repository; an action's folder is available through `github.action_path` |
| D4 | Smoke: health, search, detail, AI health through the backend | Health, search, detail and an optional login. AI is checked by its ECS container health check and steady state | The backend has no AI health route and the AI service has no public host; the realtime ticket needs a logged-in user and so waits for the test account (G5) |
| D5 | Dependency scan as a separate step | Backend: a step after `mvn verify`, reusing its Maven cache (Trivy against Maven Central was rate limited with HTTP 429). AI: the runtime requirements are installed in a clean environment and the frozen versions scanned, because `requirements.txt` holds ranges that Trivy cannot judge | Found by running Trivy locally: the range file gave "no packages scanned" |
| D6 | Nothing about the Google Places key restriction | `AppConstants.androidPackage` now comes from `ANDROID_PACKAGE` in each config file (default `com.justqlic.app`) | The `X-Android-Package` header must match the application id of the flavor; a fixed old id would break address search in every flavor |
| D7 | `build-<env>` jobs | `android-build` matrix (debug, every pull request), `android-release` matrix (signed, `main` and manual runs, skipped without the keystore secret), `env-configs` job | Debug builds need no secrets, so fork pull requests can run them |
| D8 | Dev deploy role without registry access | `gha-deploy-dev` also gets `ecr:DescribeImages` and `GetAuthorizationToken` | The deploy workflow resolves the tag to a digest itself, so build and deploy stay separate |
| D9 | `flutter run` unchanged | Android needs `--flavor`; no `default-flavor` in `pubspec.yaml` | `default-flavor: dev` was tried first and broke the iOS CI build, because Flutter applies it to iOS, which has no `dev` scheme. Local start scripts and VS Code launch configs pass `--flavor` for Android |
| D10 | `concurrency: cancel-in-progress: true` in the CI workflows | `false` on `main` | A second merge must not cancel a deployment in progress |
| D11 | Hand-off from US-134 (`modules/ecr`: keep released images "when releases start (US-136)") | `keep_images` raised from 50 to 100; the Prod registry only ever receives released images, and a nonprod image must be promoted before 100 newer builds exist or the promotion is refused with "does not exist" | Staging and Prod promote by digest, so the image has to stay in the nonprod registry until then; a tag-based keep rule was not added because the release only tags Git |

Hand-offs checked: no other story defers work to US-136 except US-137 (Prod go-live), US-139 and US-140 (store release) and US-147 (web and admin builds), all out of scope.

**Status:** Approved

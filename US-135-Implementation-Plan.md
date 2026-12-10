# US-135 Implementation Plan: Media Storage on Amazon S3 and CloudFront

## 1. Header

| Item | Value |
|---|---|
| Story | US-135, Media Storage on Amazon S3 and CloudFront |
| Sprint | 6A, Deployment and Observability (proposed) |
| Story points | 5 |
| Dependency | US-134 (merged 2026-12-10) |
| Repos | valuex-backend, valuex-infra (valuex-ai: no change, see 4.3) |
| Documents worktree | `C:\ValueX-Code\worktrees\US-135\Documents`, branch `docs/US-135-s3-cloudfront-media-storage` |
| valuex-backend worktree | `C:\ValueX-Code\worktrees\US-135\valuex-backend`, branch `feature/US-135-s3-cloudfront-media-storage` |
| valuex-infra worktree | `C:\ValueX-Code\worktrees\US-135\valuex-infra`, branch `feature/US-135-s3-cloudfront-media-storage` |
| Base | `origin/main` at 2026-12-10 (includes the merged US-134 work) |

## 2. Story Recap

**As a** platform engineer **I want** media stored in Amazon S3 and delivered through CloudFront **so that** storage and delivery run on AWS with the rest of the platform.

Acceptance criteria (`user-stories.md`):
1. AC1: an S3 configuration replaces the Cloudflare R2 provider (adapter name, properties, defaults), using the ECS task role instead of static keys; adapter `S3ObjectStorageAdapter`, provider value `s3`, `r2` stays accepted as an alias.
2. AC2: six buckets per environment named `justqlic-{env}-*` (`listing-media`, `listing-variants`, `profile-media`, `search-input`, `support-media`, `evidence`), private and environment-isolated, with CORS and lifecycle rules.
3. AC3: existing `storage_provider = 'r2'` records are handled.
4. AC4: listing variants are delivered through CloudFront; evidence stays private with short-lived signed access.
5. AC5: uploads, variant generation and AI media reads work unchanged for the app.
6. AC6: local development keeps the S3-compatible RustFS store.

Edge cases: expired upload authorization; existing test objects in R2 (confirm whether any must be copied).

## 3. Design Reference

Sprint 6A LLD (`LLD/Sprint-6A-Deployment-Observability-LLD.md`): section 4.1 (S3 storage adapter), 2.2 (media provider rows), 8.1 (CloudFront, buckets), open items O-14 and O-16, test row for the S3 adapter (section 10).

What is already in place, found by reading the code and the merged US-134 Terraform:

| Area | State today |
|---|---|
| Adapter | `CloudflareR2ObjectStorageAdapter` (S3 SDK v2), conditional on `valuex.media.storage.provider=r2` (default, `matchIfMissing`). Always uses `StaticCredentialsProvider` and `endpointOverride(URI.create(endpoint))`, so a blank endpoint and the task role cannot work yet. |
| Properties | `MediaStorageProperties` under `valuex.media.storage.*`: provider (default `r2`), endpoint, public-endpoint, path-style (default true), region (default `auto`), keys, bucket-prefix, cdn-base-url, upload TTL 15 min, download TTL 10 min. `application.yml` defaults the endpoint to an R2 URL and the keys to dev values; `application-dev.yml` points at RustFS. |
| Stored provider | `MediaAssetService` writes `properties.getProvider()` into `media_asset.storage_provider` (V10, `VARCHAR(50) NOT NULL`). Nothing reads the column back to choose a provider, so old `r2` rows keep resolving by bucket and key. |
| Terraform (US-134) | `modules/storage-media`: the six buckets, lifecycle, CORS on the five upload buckets, TLS-only policy. `modules/edge-web`: media CloudFront with Origin Access Control on `listing-variants` only. `modules/environment`: backend task role with S3 object and list rights on the six buckets, and env vars `MEDIA_CDN_BASE_URL`, `OBJECT_STORAGE_BUCKET_PREFIX`, `OBJECT_STORAGE_REGION`, `OBJECT_STORAGE_PATH_STYLE=false`. |
| AI service | No direct object-store client in `valuex-ai`; no change expected (4.3). |

Decisions carried from the LLD: provider `s3` is the new default; `r2` is an alias; blank access key means the SDK default credential chain; blank endpoint means real S3; evidence reads are presigned GET URLs with an expiry of 15 minutes or less; variants are returned as CDN URLs.

## 4. Implementation Steps

### 4.1 valuex-backend
- [x] Rename `CloudflareR2ObjectStorageAdapter` to `S3ObjectStorageAdapter` (and its test class); the condition accepts provider `s3` (default, `matchIfMissing`) or `r2`.
- [x] `MediaStorageProperties`: default provider `s3`; default region `ap-south-1`; endpoint, public endpoint and keys default to blank; path-style stays configurable.
- [x] Adapter clients and presigners: apply `endpointOverride` only when the endpoint is not blank; when `accessKeyId` is blank use `DefaultCredentialsProvider` (task role), otherwise static credentials; the offline "public endpoint" presigner falls back to the normal presigner when blank.
- [x] `application.yml`: provider default `s3`, endpoint default blank, key defaults blank, path-style default `false`, region `ap-south-1`, CDN base URL default unchanged for non-AWS use. `application-dev.yml` keeps the RustFS endpoint, keys and `path-style` true (AC6) and sets provider `s3`.
- [x] Alias handling: `r2` in `OBJECT_STORAGE_PROVIDER` still starts the adapter; new rows record the configured value; existing rows with `r2` need no SQL (LLD 2.2). Record this in a code comment and the testing guide.
- [x] Confirm the evidence and download TTL (10 minutes) is at or below 15 minutes and applies to evidence; add a startup validation or a test that fails if a TTL above 15 minutes is configured for downloads.
- [x] Update `README.md` (storage variables, new defaults, `r2` alias) and `docker-compose.yml` if it names the R2 provider.
- [x] Search for other R2 or Cloudflare wording in main code (`OrderProgress.java` matched the search: check whether it is only a name match) and fix real references.

### 4.2 valuex-infra
- [x] `modules/environment`: set `OBJECT_STORAGE_PROVIDER=s3` and leave `OBJECT_STORAGE_ENDPOINT`, access key and secret key unset so the task role is used; remove the "S3 adapter is US-135" comment.
- [x] Confirm each bucket is private, server-side encrypted, versioned where the design says so, and that lifecycle rules cover multipart aborts and `search-input` expiry (read `storage-media` against LLD 8.1; fix gaps).
- [x] CORS: allowed origins are the environment's web and admin hosts; add the mobile web-view origins if the app uses any (gap G3).
- [x] Task role: confirm it can sign presigned PUT and GET for all six buckets, and has no rights outside `justqlic-{env}-*` (environment isolation, AC2). Dev and Staging share one account, so the resource ARNs must carry the environment prefix.
- [x] Media CloudFront: confirm `listing-variants` only, Origin Access Control, no access to `evidence` or `search-input` (AC4); output the media host DNS record.
- [x] `fmt`, `validate`, `tflint`, `checkov` clean for every root.

### 4.3 valuex-ai
- [x] Confirm there is no direct object-store access (searched: no S3 client in application code). No code change; record the finding in the plan on completion.

### 4.4 Documents
- [x] Testing guide `US-135-Testing-Guide.md`.
- [x] LLD section 4.1: record deviations (property names, alias behaviour) in a change-log row.

### 4.5 Manual verification against Dev (after the US-134 stacks are applied)
- [ ] Upload a listing photo through the app: presigned PUT to `justqlic-dev-listing-media` works with the CORS rule; metadata check and variant generation write to `justqlic-dev-listing-variants`.
- [ ] The variant URL is a CDN URL and loads through CloudFront; the same object via the S3 URL is denied.
- [ ] Evidence: a presigned GET works and expires; a request without a signature is denied; the CDN does not serve evidence.
- [ ] Expired upload authorization returns the existing media error.

## 5. Test Plan

Target: more than 90 percent coverage on new and changed code.

| # | Test | Maps to |
|---|---|---|
| T1 | Adapter condition: `s3` and `r2` start the S3 adapter; the default is `s3`; an unknown value starts none | AC1 |
| T2 | Credentials: blank key uses the default provider chain; set keys use static credentials | AC1 |
| T3 | Endpoint: blank endpoint builds clients and presigners without an override (presigned URL host is the regional S3 host, virtual-hosted style); set endpoint keeps path-style and the override | AC1, AC6 |
| T4 | Public-endpoint presigner falls back correctly when blank | AC1, AC6 |
| T5 | Existing adapter tests (upload, head, range read, download, copy, delete, presigned URLs, error mapping to `StorageException`) pass under the new name | AC5 |
| T6 | `MediaAssetService` stores the configured provider; a stored `r2` row still resolves for read and delete | AC3 |
| T7 | Presigned PUT expiry equals the request validity; expired authorization returns the existing media error code | edge case |
| T8 | Download TTL above 15 minutes is rejected (or test shows evidence TTL at or below 15 minutes) | AC4 |
| T9 | Integration test against RustFS or Testcontainers MinIO if the existing media integration tests already use one: upload, presign, variant copy | AC5, AC6 |
| T10 | Properties binding for the new defaults and env var names | AC1 |
| T11 | Terraform static checks and `terraform plan` for `nonprod/dev` show only the intended changes | AC2, AC4 |
| T12 | Backend `mvn clean verify`, Checkstyle, SonarQube scan, coverage above 90 percent on new code | project rule |

## 6. Validation Checklist

- [ ] AC1: adapter renamed, provider `s3` default, `r2` alias works, no static keys in AWS.
- [ ] AC2: six buckets per environment, private, isolated, CORS, lifecycle (checked in Terraform).
- [ ] AC3: `r2` rows handled; no data migration needed; stated in the testing guide.
- [ ] AC4: variants via CloudFront only; evidence and search input never exposed; evidence URL expiry at most 15 minutes.
- [ ] AC5: upload, variants, AI media reads unchanged (existing media tests green).
- [ ] AC6: local RustFS profile still works (dev profile, docker compose).
- [ ] Edge cases: expired upload authorization; R2 test objects (decision recorded in G2).
- [ ] Error scenarios: missing task role rights return `StorageException`, not a stack trace to the client; blank endpoint plus blank keys does not fail at startup.
- [ ] Checkstyle and Sonar clean; plan and LLD updated; testing guide written.

## 7. Open Gaps / Questions

| # | Gap | Proposed handling |
|---|---|---|
| G1 | The LLD says properties move to `valuex.storage.s3.*` and old names are read as fallbacks for one release. The code uses `valuex.media.storage.*` and the env vars `OBJECT_STORAGE_*` (the same names Terraform already sets). | Keep the existing property prefix and env var names (code wins, no breaking change); update the LLD. Needs the product owner or tech lead to agree. |
| G2 | O-14: must test objects in R2 be copied to S3? | Default in the LLD is no copy. Confirm. If yes, a one-off `aws s3 sync` is run by hand and recorded in the testing guide. |
| G3 | LLD 4.1 lists "mobile web-view origins" in the CORS allow list; Terraform allows only the web and admin hosts. Presigned PUT from the native app has no browser origin. | Add origins only if a web view uploads; otherwise leave. Needs a decision. |
| G4 | "Short-lived signed access" for evidence: the LLD means presigned S3 URLs (already the design), not CloudFront signed URLs. | Keep presigned S3 URLs, expiry 10 minutes today. Confirm. |
| G5 | O-16 evidence retention: the LLD says per the order design, no new value. | Confirm that existing lifecycle on `evidence` stays as built in US-134. |
| G6 | Real S3 behaviour (task role, CORS, OAC) can only be proven after the first apply to Dev, which depends on the manual prerequisites of US-134. | Unit and integration tests prove the code paths; section 4.5 is run by hand after the apply. |

All gaps G1 to G6 were agreed on 2026-12-10 with the proposed handling: keep the existing property prefix and env var names (LLD updated), no R2 copy, no extra CORS origins unless a web view uploads, presigned S3 URLs for evidence, evidence lifecycle as built, real-S3 checks done by hand after the Dev apply.

## 8. Implementation results and deviations (recorded 2026-12-10)

| # | Planned | Implemented | Why |
|---|---|---|---|
| 1 | Evidence TTL check by startup validation or test | `MediaStorageProperties.setDownloadUrlTtl` rejects a value above 15 minutes (fails at binding), plus tests | Fails fast on misconfiguration |
| 2 | T7: expired upload returns the existing media error | The app has no expiry error of its own; S3 rejects an expired signed URL. Tested that the signed URL and `expiresAt` carry the requested validity | Plan wording was inaccurate |
| 3 | T6: a stored `r2` row still resolves | `MediaReadAccessServiceTest` and `MediaAssetServiceTest` already use `r2` rows; reads never branch on the stored provider, so no new test | Already covered |
| 4 | T9: integration test against a store | `ListingPhotoVariantsIntegrationTest` and the media suite run unchanged and pass | Already covered |
| 5 | Path style default | Default is now `false` (real S3); `application-dev.yml` sets `true` for RustFS; existing adapter tests set it explicitly | Matches AWS and local settings |
| 6 | Not planned | HLD text, the Sprint 2 LLD and two testing guides that named `CloudflareR2ObjectStorageAdapter` or said "until US-135" were updated | Hand-off closure |
| 7 | CORS and bucket rules in Terraform | Reviewed against the LLD, no change needed (private buckets, SSE, versioning, lifecycle, CORS on upload buckets, OAC on variants only, task role limited to the environment's buckets). Only change: `OBJECT_STORAGE_PROVIDER = "s3"` in `modules/environment` | US-134 already built them |

Results: backend `mvn clean verify` passes with 0 failing tests and checkstyle clean; Sonar coverage 93.7 percent and no issue in the files changed here (8 issues remain in other files: 7 older ones and one in `RedisKeyPrefixIntegrationTest` from US-134); Terraform fmt, validate, tflint and checkov (799 passed, 0 failed) clean. Section 4.5 (checks against AWS Dev) is still to be done by hand after the first apply.

**Status:** Approved

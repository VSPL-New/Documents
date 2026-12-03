# US-039 Implementation Plan - Photo-Based Search (Premium Feature)

| Item | Value |
|---|---|
| Story | US-039 - Photo-Based Search (Premium Feature) |
| Sprint | Sprint 13 - AI Photo Search (Premium Feature). Goal: "Enable visual search for premium users" |
| Sprint exit criteria | Photo search working for premium users; visual similarity ranking accurate (US-040); search refinement filters functional (US-041) |
| Story points | 13 in `Sprint-plan.md`. LLD D12 notes this is likely too low once mobile is included |
| Repos | valuex-backend, valuex-ai, valuex-mobile (mobile added per LLD D12, confirmed 2026-12-03), Documents |
| Dependency | US-038 (with US-079, US-096): **not merged**. US-011 search and US-120 OpenSearch: built |
| Decision to proceed | Confirmed 2026-12-03: plan US-039 now against the entitlement port (LLD A.5.2) |

| Repo | Worktree | Branch (from `origin/main`) |
|---|---|---|
| Documents | `C:\ValueX-Code\worktrees\US-039\Documents` | `docs/US-039-photo-based-search` |
| valuex-backend | `C:\ValueX-Code\worktrees\US-039\valuex-backend` | `feature/US-039-photo-based-search` |
| valuex-ai | `C:\ValueX-Code\worktrees\US-039\valuex-ai` | `feature/US-039-photo-based-search` |
| valuex-mobile | `C:\ValueX-Code\worktrees\US-039\valuex-mobile` | `feature/US-039-photo-based-search` |

---

## 1. Story Recap

**As a** premium buyer **I want to** search using photos **So that** I can find items visually without typing keywords.

> Update (2026-10-25): the Vision AI service extracts category candidates and attributes; a query builder turns them into OpenSearch filters and boosts, with relaxation. No embeddings, no pgvector. Premium-gated. Category and attributes are editable chips; a chip change re-runs the search without a Vision call. Retention and limits for buyer photos are defined in this story.

**Acceptance criteria**

| # | Criterion |
|---|---|
| AC1 | With a premium subscription, tapping "Photo Search" offers "Take Photo" and "Upload from Gallery" |
| AC2 | The system analyses the photo, extracts visual features and matches live listings |
| AC3 | Results are ready in under 2 seconds (LLD O1, accepted: p95 under 4 s for a new photo, under 800 ms for chip edits and paging) |
| AC4 | Listings are ranked by similarity score, with a similarity % on each (delivered by **US-040**, see G1) |
| AC5 | Filters can be applied to refine results (delivered by **US-041**; chip editing is in US-039, see G1) |

**Edge cases:** non-premium user (paywall); unclear or blurry image; multiple items; no matches; inappropriate content; screenshot of a listing.

**Validation:** premium verified server-side; max 10 MB; JPG, PNG, HEIC; min 480x480; results ranked 0-100%; min 60% to display; fallback suggestions.

**Errors:** `ERROR_PREMIUM_REQUIRED`, `ERROR_SUBSCRIPTION_EXPIRED`, `ERROR_IMAGE_TOO_LARGE`, `ERROR_IMAGE_UNCLEAR`, `NO_RESULTS_FOUND`, `ERROR_INAPPROPRIATE_IMAGE`.

---

## 2. Design Reference

[Sprint 13 LLD](../LLD/Sprint-13-AI-Photo-Search-LLD.md) v0.2: sections 1 (architecture, settings 1.4), Part A (US-039), 8 (cross-cutting), 9 (decisions). Figma: the Figma Make landing and results screens, plus [missing frames 03-19](https://www.figma.com/design/DJbszephpVq1w20kSvqa7L) (LLD O8). The frames were **not opened during planning**; open them before the mobile work.

Key decisions that shape the build:

- Photo to `valuex-ai` (one Vision call) to category candidates and the attributes `brand`, `model`, `color`, `material`; the backend builds the OpenSearch query with relaxation levels (A.5.4).
- Entitlement and quota are decided server-side before any AI cost. Quota is an atomic PostgreSQL upsert per buyer per Asia/Kolkata day.
- The photo is never stored (D6). Only the interpretation and chips are kept, for `PHOTO_SESSION_MINUTES`.
- Basic plan gets its plan limit (3 a day); the paywall appears at the limit or when the limit is 0 (D1).
- PostgreSQL rechecks every result page (`ListingEligibilityFilter`). Goods only (D5).
- Photo search has its own circuit breaker and cannot affect keyword search.

**Scope split with the other Sprint 13 stories**

| In US-039 | Left to US-040 | Left to US-041 |
|---|---|---|
| Three endpoints, validation, entitlement, quota, AI analyse, chips, relaxation, sessions, paging, cards, mobile flow, all error states | `PhotoMatchScorer`, match %, labels, 60% line, 50 cap, result cache, `NO_HIGH_MATCHES`, `WARNING_LOW_CONFIDENCE`, `MatchBadge` | Filter and sort parameters, seller rating filter, facets, filter sheet, sort chips, `NO_RESULTS_WITH_FILTERS` |

In US-039 results are in OpenSearch order and `match` is absent.

---

## 3. Implementation Steps

Before coding: rebase each branch on `origin/main`. Build order: contract fixture, valuex-ai, backend, mobile, with separate pull requests in that order (G15).

### 3.1 Contract (shared by backend and AI)

- [x] Write one JSON fixture for the analyse response (A.6.1), copied into both repos' test resources, used by the Java client test and the Python model test.
- [x] Fix the request parts as `searchId`, `image`, `minSidePx` and the undecodable-image answer (G6).

### 3.2 valuex-ai

- [x] `requirements.txt`: add `python-multipart` (missing today; FastAPI needs it for uploads). `pillow-heif` is already there.
- [x] `app/core/config.py`: `PhotoSearchSettings` for the `ai.photo_search` block (LLD 8.2) with the same provider and tier checks; load it next to `ai.listing`; include its providers in `validate_secrets`. Add the block to `config/ai.example.yaml` using the project's model names (G9).
- [x] `app/services/image_prep.py`: thin module over the existing `vision/images/decode.py` (HEIC, EXIF orientation, metadata removal, JPEG re-encode). Check dimensions from the header for the 50 megapixel limit and `minSidePx` before decoding; do not change the global `Image.MAX_IMAGE_PIXELS` per request (G7). Scale to 1024 px, quality 80; 512 px view for tier 1.
- [x] `app/services/vision/photo_prompts.py`: fixed system prompt (reusing the classify prefix and rules), attribute allow-list, strict schema `photo_search_extraction`, `contentFlag` from `PROHIBITED_POLICIES`.
- [x] `app/models/requests.py` and `responses.py`: photo analyse models (camelCase) and a Pydantic answer model.
- [x] Cascade: `cascade.py` is tied to listing settings and `ClassificationAnswer`. Extract the generic tier call (request, `call_with_retry`, `ValidatedProvider`, usage metrics) so listing and photo share it; listing behaviour unchanged and its tests pass (G8).
- [x] `app/services/photo_search_service.py`: prepare, cascade with `deadline_seconds: 8`, escalate on low category confidence or `isUnclear`, drop unknown category codes, `result: null` when no model answers.
- [x] `app/routers/photo_search.py`: `POST /ai/v1/search/photo/analyze` with `verify_internal_api_key`; keep the upload in memory (G5); register in `app/main.py`.
- [x] Metrics (including cost, D15); no logging of image data or search text.

### 3.3 valuex-backend - database and configuration

- [x] Flyway `V58__photo_search.sql` (LLD says V57, now taken by failed delivery; take the next free number at build time): `photo_search_sessions`, `photo_search_usage`, indexes, setting seeds in the existing `(setting_key, setting_value) ... ON CONFLICT DO NOTHING` form.
- [x] `DiscoverySetting`: add the keys US-039 reads (`PHOTO_MAX_IMAGE_MB`, `PHOTO_MIN_IMAGE_PX`, `PHOTO_CATEGORY_STRONG`/`WEAK`, `PHOTO_ATTR_STRONG`/`WEAK`, `PHOTO_MIN_RESULTS`, `PHOTO_CANDIDATE_POOL`, `PHOTO_MAX_RESULTS`, `PHOTO_SESSION_MINUTES`, `PHOTO_UNLIMITED_DAILY_CAP`, `RATE_LIMIT_PHOTO_SEARCH_PER_MIN`) and the two cross-field rules. The match and cache keys go with US-040.
- [x] `ValuexProperties` / `application*.yml`: `photo-search-read-timeout` (10 s), `photo-search-circuit-*`, `valuex.search.photo.entitlement-stub` (default false), cleanup schedule.
- [x] `application.yml`: set `spring.servlet.multipart.file-size-threshold` to the max file size so uploads are not written to temp files (G5).

### 3.4 valuex-backend - services

- [x] `com.valuex.plans.application.port`: `PhotoSearchEntitlementPort`, `PhotoSearchEntitlement` (A.5.2); a stub bean (property on, refused under `prod`) and a fail-closed default bean (G2).
- [x] `PhotoImageValidator`: magic bytes (JPEG, PNG, HEIC/HEIF brands), size; never decodes, never uses the file name.
- [x] Early `Content-Length` refusal ahead of multipart parsing, and a `MaxUploadSizeExceededException` mapping to `ERROR_IMAGE_TOO_LARGE` (413); none exists today.
- [x] `PhotoSearchUsageRepository` + `PhotoSearchQuotaService`: atomic reserve and release, each in its own short transaction, IST date, never reserve when the limit is 0, `remainingToday`.
- [x] `PhotoVisionPort` and `AiGatewayClient.analyzeSearchPhoto(...)`: multipart post, its own `RestClient` (10 s read timeout) and third circuit breaker in `AiGatewayConfig`; retry only on connect failure or 502/503; records `PhotoAnalyzeRequest`/`Response`. Behaves as unavailable when `valuex.ai.enabled=false`.
- [x] Domain: `PhotoSearchSession`, `PhotoSearchSessionRepository`; DTOs `PhotoSearchResponse`, `PhotoInterpretation`, `PhotoChip`, `PhotoChipEdit`, `PhotoRelaxation`, `PhotoQuotaInfo`.
- [x] `PhotoChipResolver`: taxonomy validation, derive L1/L2 from L3, drop Real Estate, allow-list, option mapping by code then label, unmappable value as text, `weak` flag; apply chip edits and `CHIPS_DROPPED`.
- [x] Query model: extend `ListingSearchQuery` / `OpenSearchQueryBuilder` (or add a photo query record behind `ListingSearchPort`) for several candidate categories as `should`, L2 filter, nested attribute filters and boosts, and text from chips (G3). Normal search queries must be unchanged.
- [x] `PhotoQueryPlanner`: levels 0-4, eligibility recheck per level, `PHOTO_MIN_RESULTS`, query cap (G4), time budget, `relaxation.message` from level 2.
- [x] Card assembly: move `cards(...)` and saved flags out of `ListingSearchService` into a shared assembler so both searches use it.
- [x] `PhotoSearchService`: `start` (order of A.5.1: account `ACTIVE`, rate limit, size, entitlement, validation, reserve, Vision, chips, search, persist), `page` (owner and expiry checks), `editChips`; state machine events `ANALYZE`, `MATCH`, `RANK`, `DISPLAY`; release or keep quota per A.5.1 step 6 and on OpenSearch failure.
- [x] Add warnings `MULTIPLE_ITEMS`, `SCREENSHOT`; advisory `NO_RESULTS_FOUND` with recovery actions and the property hint.
- [x] `PhotoSearchController`: `POST /api/v1/search/photo`, `GET /api/v1/search/photo/{searchId}` (page, size), `PUT /api/v1/search/photo/{searchId}/chips`; signed-in buyers; OpenAPI annotations.
- [x] `PhotoSearchCleanupJob`: every 30 minutes, expired sessions and usage rows older than 35 days.
- [x] Error codes and texts of A.9; metrics of A.10 and 8.1; logs hold only ids, category code, counts, level and timings.

### 3.5 valuex-mobile (`lib/features/photo_search/{data,domain,presentation}`)

- [ ] `PhotoSearchRepository` (Dio multipart, `onSendProgress`, `CancelToken`, receive timeout above the backend's 10 s) and typed models; check `ApiLogInterceptor` logs no photo bytes.
- [ ] Riverpod `PhotoSearchController`: `idle`, `uploading`, `analysing`, `results`, `error`; stale responses ignored; temp file deleted in `finally`.
- [ ] Reuse `DevicePhotoSource(null, 1280)` and its `PhotoAccessDeniedException`; local checks (10 MB, shorter side 480) with the server's texts; "Open settings" on denial.
- [ ] Screens: `PhotoSearchLandingScreen` (Use Camera, Choose from Gallery, Premium badge, remaining count), `PhotoPreviewScreen` (Retake, Use photo), upload/analysing state with Cancel, `PhotoSearchResultsScreen` (chips row, shared `ListingCard`, banners, summary, camera button, infinite scroll, image placeholder), edit category and attribute sheets.
- [ ] Error screens per code with their action; paywall hand-off to a placeholder "Premium plans" screen until US-038.
- [ ] Entry points: replace `showComingSoon` for `onPhotoSearch` in `home_screen.dart`; add the camera icon beside `VoiceSearchButton` in `search_screen.dart`; routes in `route_names.dart` (signed-in only).
- [ ] `Info.plist` camera and photo-library texts: add photo search (today they mention only selling and calls).
- [ ] English and Hindi ARB strings; semantics for chips; add screens to `all_screens_accessibility_test.dart` and `screen_headings_test.dart`.
- [ ] Analytics events `PhotoSearchPerformed`, `PhotoSearchChipEdited`, `PhotoSearchResultOpened`, as far as the app's analytics hook allows (G11).

### 3.6 Quality gates and documents

- [ ] Tests, coverage above 90% on new code in all three repos; checkstyle, `ruff`, `flutter analyze`; SonarQube scan; fix all findings before push.
- [x] LLD "As built" section for Part A, including every deviation agreed in section 6; mark decisions D1-D15 accepted in 9.1 (G12) and fix the inconsistencies of G10.
- [x] `Manual Testing Guides/US-039-Testing-Guide.md`.
- [ ] HLD Part 4 section 5.2: replace the vector flow with A.7. Privacy policy wording on photo search (O4).

---

## 4. Test Plan

| Area | Tests | Covers |
|---|---|---|
| `PhotoImageValidatorTest` | each magic number, wrong type named `.jpg`, empty, exact limit and one byte over | 10 MB, formats, `ERROR_INVALID_IMAGE`, `ERROR_IMAGE_TOO_LARGE` |
| Entitlement tests | limit 0, expired with limit 0, expired with Basic limit reached, unlimited, no Sprint 12 bean, stub refused in `prod` | AC1, premium errors |
| `PhotoSearchQuotaServiceTest` | limit minus one, at limit, limit 0, unlimited with and without cap, release, never below zero, midnight IST | daily limit |
| `PhotoChipResolverTest` | unknown and Real Estate categories dropped, option by code and label, text fallback, allow-list, threshold edges, edit and `CHIPS_DROPPED`, nothing left | editable chips |
| `PhotoQueryPlannerTest` | every level, boundaries, `USER` chips filter, no candidate above weak, query cap, time budget | AC2, relaxation |
| `PhotoSearchServiceTest` | refusal order; release on unavailable, unclear, OpenSearch down; charged on inappropriate; nothing stored on failure; warnings | all error scenarios and edge cases |
| `AiGatewayClient` test | shared fixture, multipart, timeout, retry rules, breaker open | AI failure |
| Backend integration (Testcontainers) | end to end with fake `PhotoVisionPort`; relaxation 0 to 4; own, sold, disabled and property listings absent; parallel uploads at the limit; 401, 404 for another buyer, 410 expired; paging; chip edit uses no quota or Vision; keyword search works with breaker open; 413 through the real multipart stack | AC2, security |
| Query builder tests | photo clauses; existing search queries unchanged | regression |
| valuex-ai | image prep (HEIC, rotated EXIF, GPS removed, too small, 51 MP, corrupt); prompt stability; unknown code dropped; `result` null; escalation; deadline; router key and multipart rules; upload not spooled to disk; config validation; listing tests still pass | AC2, blurry, multiple items, screenshot, inappropriate |
| Mobile | multipart payload; permission paths; local checks; progress, cancel, retry; each error screen and action; paywall hand-off; stale response; chip edit; Hindi at 200% text; accessibility | AC1, edge cases |
| Performance check | p95 for new photo (< 4 s) and chip edit or paging (< 800 ms) on a seeded index with the real model, recorded in the testing guide | AC3 |

---

## 5. Validation Checklist

- [ ] AC1 Both options offered; entry from Home and Search
- [ ] AC2 Photo analysed, features extracted, live listings matched
- [ ] AC3 Latency targets measured
- [ ] AC4 / AC5 Chip refinement works; ranking %, filters recorded as pending US-040 and US-041
- [ ] Premium and quota verified server-side only
- [ ] 10 MB, JPG/PNG/HEIC by content, 480 px
- [ ] `ERROR_PREMIUM_REQUIRED`, `ERROR_SUBSCRIPTION_EXPIRED`, `ERROR_DAILY_LIMIT_REACHED`
- [ ] `ERROR_IMAGE_TOO_LARGE`, `ERROR_INVALID_IMAGE`, `ERROR_IMAGE_UNCLEAR`, `ERROR_INAPPROPRIATE_IMAGE`
- [ ] `ERROR_PHOTO_SEARCH_UNAVAILABLE`, `ERROR_SEARCH_UNAVAILABLE`, `RATE_LIMIT_EXCEEDED`
- [ ] `ERROR_PHOTO_SEARCH_NOT_FOUND`, `ERROR_PHOTO_SEARCH_EXPIRED`, `ERROR_INVALID_FILTERS`
- [ ] Multiple items, screenshot, no results (with fallback actions), property photo, suspended account, cancel during upload
- [ ] Photo not stored or written to disk anywhere, metadata removed, nothing sensitive logged
- [ ] Coverage, lint, checkstyle, Sonar clean; LLD, HLD, testing guide updated
- [ ] Release gate: not released to buyers until US-040 and US-041 are in (G1), the Sprint 12 entitlement bean exists (G2), `config/ai.yaml` has the photo block (G9) and O4 is confirmed (G14)

---

## 6. Open Gaps / Questions

**All resolved 2026-12-03:** the product owner agreed to every recommendation for G1-G11 and G13-G15, and under G12 agreed to all the LLD proposals. The last column is therefore the decision to implement. G14 stays a release condition to be completed.

| # | Gap | Agreed decision |
|---|---|---|
| G1 | US-039's criteria include similarity ranking, similarity %, the 60% line and filters, but the LLD builds them in US-040 and US-041. US-039 alone does not meet AC4 or AC5 in full. | Follow the LLD split; do not release photo search to buyers until US-040 and US-041 are in. |
| G2 | Sprint 12 is not built and has no LLD. With the stub off (default), nothing implements the entitlement port, and plan data (Basic 3 a day) does not exist. | Add a default bean returning limit 0, so production answers `ERROR_PREMIUM_REQUIRED`. Feature is testable with the stub only until Sprint 12 provides the real bean. |
| G3 | `ListingSearchQuery` has one category code and facet filters only; the LLD does not say how the planner expresses several candidates, attribute boosts or chip text. | A separate photo query record and builder method that reuses the shared base clauses, leaving normal search untouched. |
| G4 | "At most 6 queries" (A.5.4) conflicts with four attributes: level 0, four drops, levels 2, 3, 4 is 8. | Allow at most two attribute-drop queries, the second dropping all remaining attribute filters; then levels 2, 3, 4 (6 total). |
| G5 | D6 says the photo is never written to disk, but Spring writes multipart files to temp storage by default, and FastAPI spools uploads over about 1 MB. | Raise Spring's threshold to the file limit (no other multipart controller was found) and raise the Starlette spool limit; test both. |
| G6 | A.6.1 does not list `minSidePx` (A.6.3 needs it) and has no field for an undecodable image. | Add the `minSidePx` part; answer HTTP 422 with code `INVALID_IMAGE`, mapped to `ERROR_INVALID_IMAGE`, quota released, not counted by the breaker. |
| G7 | The LLD asks for a new `image_prep.py` with a 50 MP limit; decoding already exists and sets a process-wide pixel limit (80 MP for listings). | Reuse the existing decode and encode; check 50 MP from the header. |
| G8 | "Reuses `cascade.py`" is not possible unchanged. | Small extraction of the shared tier call. |
| G9 | LLD 8.2 names `gpt-4o-mini` / `gpt-4o`; the repo example config names other models. The deployed `config/ai.yaml` is not in git. | Use the project's current small and larger models; add the block to each deployment before release. |
| G10 | LLD inconsistencies: it cites "section 4.1" (the port is in A.5.2); the port is listed under both `search` and `plans`; A.8 still says Figma frames are not provided; the settings seed SQL shows `updated_at`, unlike recent migrations. | Port lives in `plans`; correct the LLD in the as-built update. |
| G11 | Whether the mobile app has an analytics hook for the business events was not checked. | If there is none, record the events as follow-up. |
| G12 | Decisions D1-D9 and D11-D15 are still headed "proposed" in LLD 9.1; only the 9.2 open items show acceptance. | All accepted as proposed in LLD 9.1. Mark them accepted in the LLD (step 3.6). |
| G13 | Subscription expired with Basic limit 0 is not stated precisely. | Status `EXPIRED` with no searches left (including limit 0) gives `ERROR_SUBSCRIPTION_EXPIRED`. |
| G14 | O4 (AI provider must not retain or train on photos; privacy text) is a release condition outside the code. | Legal and platform confirm before release. |
| G15 | 13 SP is likely too low with three repos (D12). | Re-estimate (new figure not yet set); deliver as separate pull requests in the order AI, backend, mobile. |

---

## 7. Implementation record (2026-12-03)

**Scope of this run:** contract, valuex-ai and valuex-backend. Mobile (3.5) is held until Design reviews the new frames (LLD O8), as confirmed at the start of implementation. Deviations from this plan and the LLD are listed in LLD section A.12.

**Hand-offs still open:** the Home camera icon (`home_screen.dart`, "Coming soon") and the Search screen camera entry (US-111 hands both to US-038 and US-039); the paywall (US-038); HLD privacy wording and the provider data terms (O4); latency measurement (AC3).

---

**Status:** Approved

# Low Level Design - Sprint 13: AI Photo Search (Premium Feature)

> **Metric names (OBS-US-002, 2026-12-10):** the meter names written in this document are the names before the rename. Each gains the `valuex.` prefix and loses a `.total` suffix; `valuex-backend/docs/observability/metric-inventory.md` lists every old and new name with its tags.

**Document Version:** 0.7 (all proposed decisions and open items agreed by the product owner 2026-12-03; backend of US-039, US-040 and US-041 built, see A.12, B.11 and C.11; mobile photo search flow built, see C.12)
**Product:** ValueX (user-facing name JustQlic)
**Sprint:** Sprint 13 - AI Photo Search (Premium Feature)
**Stories Covered:** US-039 (Photo-Based Search), US-040 (Visual Search Results Ranking), US-041 (Search Refinement with Filters)
**Repos:** valuex-backend, valuex-ai, valuex-mobile (see decision D12: the Sprint plan lists no mobile work for US-039 and US-040, but the camera and results screens are needed). Web is not in scope.
**Sprint Goal:** A buyer with a photo-search entitlement takes or picks a photo of an item and gets live listings that match it, best match first, with a match percentage, editable "what we saw" chips, and price, place, condition, seller rating and category filters.

**Change Log:**

| Version | Date | Change |
|---|---|---|
| 0.7 | Dec 2026 | Mobile photo search flow (A.8, B.7) built in valuex-mobile; as built in C.12. |
| 0.6 | Dec 2026 | US-041 built in valuex-backend, with the new quota endpoint; as built and the 2026-12-04 decisions in C.11. |
| 0.5 | Dec 2026 | US-040 built in valuex-backend; B.4 to B.6 clarified as agreed in the plan (G1 to G4, G6); as built in B.11. |
| 0.4 | Dec 2026 | US-039 built in valuex-backend and valuex-ai; deviations in A.12. |
| 0.3 | Dec 2026 | Product owner agreed to all proposals (2026-12-03): decisions D1 to D15; build against a development stub for the Sprint 12 entitlement (D13); mobile in scope for US-039 and US-040 (D12); mobile work on the new Figma frames waits for Design review, while backend and valuex-ai proceed (O8). |
| 0.2 | Dec 2026 | Missing frames built in Figma (O8). Product owner answers: latency targets accepted (D10, O1), evaluation set agreed (O2), cost control left to the Admin UI (new settings `PHOTO_UNLIMITED_DAILY_CAP`, D15). Figma Make designs reviewed (O3): the entry is a full landing screen, not a sheet (A.8); the results screen has four sort chips, so photo results get a `sort` parameter (D9 changed, C.4, B.5); design gaps listed in 9.2 (O8). |
| 0.1 | Dec 2026 | First draft of all three stories. Based on the 2026-10-25 category taxonomy update (Vision AI plus OpenSearch, no embeddings, no pgvector), `ValueX-Photo-Search-Design.md` (only the parts the update keeps), and the built Sprint 3 search. Proposed decisions D1 to D13 (section 9) await the product owner. |

**Reference Documents:**
- [Sprint-plan.md](../Sprint-plan.md) - Sprint 13 section
- [user-stories.md](../user-stories.md) - US-038, US-039, US-040, US-041, US-079, US-096
- [ValueX-Photo-Search-Design.md](../ValueX-Photo-Search-Design.md) - the pgvector parts are deferred (banner at its top); privacy, quota, error and observability parts still apply
- [ValueX_Category_Taxonomy_MVP_Design.md](../ValueX_Category_Taxonomy_MVP_Design.md) - Part E (OpenSearch) and Part F §24 (buyer photo search, query rules, relaxation, chips), §14 (Vision output contract)
- [HLD Part 2 - Backend Architecture](../HLD/02-Backend-Architecture.md) - §4.4 Search module
- [HLD Part 4 - AI Architecture](../HLD/04-AI-Architecture.md) - §5 (§5.3, §5.4 stage 1 and §10.2 are deferred), §5.5 entitlement table, §13.2 photo search failure
- [HLD Part 5 - Frontend Architecture](../HLD/05-Frontend-Architecture.md) - Photo Search, Premium Features
- [LLD Sprint 3](Sprint-3-Discovery-Search-LLD.md) - Part A (index document), Part B (query, ranking B.5, facets, eligibility), §1.4 (shared blocks), §1.6 (Admin-managed settings)
- [LLD Sprint 2](Sprint-2-Seller%20Listing%20Creation-LLD.md) - Vision AI for sellers (the `valuex-ai` cascade this sprint reuses)
- [valuex-mobile/docs/Flutter-Design-System.md](../../valuex-mobile/docs/Flutter-Design-System.md)
- [CODING_STANDARDS.md](../CODING_STANDARDS.md)

---

## Sprint 13 Story Map & Dependency Order

```mermaid
graph LR
    S12[Sprint 12<br/>US-096, US-079, US-038, US-042<br/>buyer plans and entitlement] --> US039[US-039<br/>Photo-Based Search]
    US011[US-011 Search<br/>built] --> US039
    US120[US-120 OpenSearch<br/>built] --> US039
    AI[valuex-ai Vision cascade<br/>built for sellers] --> US039
    US039 --> US040[US-040<br/>Results Ranking]
    US040 --> US041[US-041<br/>Refinement Filters]
```

Build order: US-039, US-040, US-041. US-039 delivers a working end-to-end path (photo to a list of listings, quota, errors); US-040 replaces its simple order with the match score and labels; US-041 adds the filter sheet and the seller rating filter. **Blocking dependency:** the buyer plan data and the entitlement answer come from Sprint 12 (US-079, US-038, US-096). No Sprint 12 LLD exists yet; section 4.1 defines the one small port this sprint needs from it (D1, D13).

## Master Table of Contents

- [1. Sprint 13 Architecture Overview](#1-sprint-13-architecture-overview)
- [Part A - US-039: Photo-Based Search](#part-a---us-039-photo-based-search)
- [Part B - US-040: Visual Search Results Ranking](#part-b---us-040-visual-search-results-ranking)
- [Part C - US-041: Search Refinement with Filters](#part-c---us-041-search-refinement-with-filters)
- [8. Sprint 13 Cross-Cutting Notes](#8-sprint-13-cross-cutting-notes)
- [9. Decisions, Conflicts and Open Items](#9-decisions-conflicts-and-open-items)

---

# 1. Sprint 13 Architecture Overview

## 1.1 Principles

1. **Photo search is Vision AI plus OpenSearch.** The photo goes to `valuex-ai`, which returns category candidates and a few visible attributes with confidences. A query builder turns them into an OpenSearch query. There are no embeddings, no vector column and no pgvector (taxonomy update, 2026-10-25).
2. **The "match %" is a metadata match score, not image similarity.** It is computed in the backend from how well each listing's category and attributes fit what the photo showed. It is a heuristic until calibrated on labelled data (D2).
3. **Entitlement and quota are server-side and decided before any AI cost.** The app only shows the paywall that the server asks for.
4. **The buyer's photo is never stored.** It lives in memory for one request and is dropped after the Vision call (D6). Only the interpretation (category and attribute text with confidences) is kept, for the editable chips, for a short time.
5. **Chip edits and filter changes never call Vision again** and never use quota.
6. **PostgreSQL stays authoritative.** Every page of results is rechecked with `ListingEligibilityFilter` (Sprint 3 §1.4) before it is returned.
7. **Photo search can fail without hurting normal search.** It has its own circuit breaker, its own error codes, and a "try keyword search" fallback.
8. **Existing conventions are reused:** `ApiResponse`, `BusinessException` codes, Admin-managed settings (`DiscoverySetting`), programmatic Resilience4j (`AiGatewayClient`), `ListingCard`, `ListingPhotoLinkPort`, `PhotoSearchStateMachine` (already in `com.valuex.search.domain`).

## 1.2 Component View

```mermaid
graph TB
    App[Flutter app<br/>camera, gallery, chips, results] --> Ctl[PhotoSearchController]
    Ctl --> Svc[PhotoSearchService]
    Svc --> Ent[PhotoSearchEntitlementPort<br/>implemented by Sprint 12]
    Svc --> Quota[PhotoSearchQuotaService<br/>photo_search_usage]
    Svc --> Img[PhotoImageValidator]
    Svc --> Vision[PhotoVisionPort<br/>AiGatewayClient]
    Vision --> AI[valuex-ai<br/>POST /ai/v1/search/photo/analyze]
    Svc --> Plan[PhotoQueryPlanner<br/>relaxation levels]
    Plan --> OS[(OpenSearch<br/>valuex-listings-read)]
    Svc --> Score[PhotoMatchScorer]
    Svc --> Elig[ListingEligibilityFilter]
    Svc --> Cards[ListingCard assembly<br/>photo links, saved flag]
    Svc --> Sess[(photo_search_sessions)]
    Svc --> Cache[(Redis result cache<br/>5 min)]
    Cleanup[PhotoSearchCleanupJob] --> Sess
```

## 1.3 Package Additions

```text
com.valuex.search (additions)
  api/            PhotoSearchController
  application/
    dto/          PhotoSearchRequest, PhotoSearchFilters, PhotoSearchResponse, PhotoInterpretation, PhotoChip,
                  PhotoChipEdit, PhotoMatch, PhotoRelaxation, PhotoQuotaInfo
    port/         PhotoVisionPort, PhotoSearchEntitlementPort (owned by plans, see 4.1)
    service/      PhotoSearchService, PhotoImageValidator, PhotoSearchQuotaService, PhotoQueryPlanner,
                  PhotoMatchScorer, PhotoChipResolver, PhotoSearchCleanupJob
  domain/         PhotoSearchSession, PhotoSearchState (exists), PhotoSearchStateMachine (exists), MatchLabel
  infrastructure/
    persistence/  PhotoSearchSessionRepository, PhotoSearchUsageRepository
com.valuex.common.infrastructure.ai (additions)
  AiGatewayClient.analyzeSearchPhoto(...), PhotoAnalyzeRequest/Response records, third circuit breaker
com.valuex.plans (additions, Sprint 12 owns the implementation)
  PhotoSearchEntitlementPort + PhotoSearchEntitlement
valuex-ai (additions)
  app/routers/photo_search.py, app/services/photo_search_service.py, app/services/vision/photo_prompts.py,
  app/services/image_prep.py, app/models/(requests, responses additions)
valuex-mobile (additions)
  lib/features/photo_search/{data,domain,presentation}
```

## 1.4 Admin-managed settings (extends Sprint 3 §1.6; same mechanism, same `DiscoverySetting` registry, seeded by the migration with `ON CONFLICT DO NOTHING`)

| Group | Key | Default | Allowed | Used by |
|---|---|---|---|---|
| Photo input | `PHOTO_MAX_IMAGE_MB` | 10 | 1 to 10 | Largest upload (story: 10 MB) |
| Photo input | `PHOTO_MIN_IMAGE_PX` | 480 | 240 to 1000 | Shorter side of the photo (story: 480 x 480) |
| Photo query | `PHOTO_CATEGORY_STRONG` | 0.80 | 0.5 to 1 | Category filter threshold (taxonomy §24.3) |
| Photo query | `PHOTO_CATEGORY_WEAK` | 0.55 | 0.1 to 0.8 | Lowest category confidence searched as an alternative |
| Photo query | `PHOTO_ATTR_STRONG` | 0.80 | 0.5 to 1 | Attribute becomes a filter |
| Photo query | `PHOTO_ATTR_WEAK` | 0.60 | 0.1 to 0.8 | Attribute becomes a boost only; below it, ignored |
| Photo query | `PHOTO_MIN_RESULTS` | 5 | 1 to 20 | Relaxation goes on until this many live results (B.4) |
| Photo query | `PHOTO_CANDIDATE_POOL` | 200 | 50 to 500 | Hits fetched per query before scoring and trimming |
| Photo results | `PHOTO_MAX_RESULTS` | 50 | 10 to 50 | Story: max 50 per search |
| Photo results | `PHOTO_MIN_MATCH_PERCENT` | 60 | 30 to 90 | Display threshold (story: 60%) |
| Photo results | `PHOTO_BEST_MATCH_PERCENT` | 85 | 60 to 100 | "Best Match" label |
| Photo results | `PHOTO_LOW_CONFIDENCE_PERCENT` | 70 | 30 to 95 | Below this best score, show `WARNING_LOW_CONFIDENCE` |
| Photo results | `PHOTO_MATCH_WEIGHT_CATEGORY` | 0.7 | 0.3 to 0.9 | Share of the score from the category (the rest is attributes) |
| Photo results | `PHOTO_RESULT_CACHE_MINUTES` | 5 | 1 to 30 | Story: results cached 5 minutes |
| Photo session | `PHOTO_SESSION_MINUTES` | 60 | 10 to 1440 | How long chips and results stay editable |
| Photo quota | `PHOTO_UNLIMITED_DAILY_CAP` | 0 (no cap) | 0 to 1000 | Fair-use ceiling per day for plans whose limit is unlimited; 0 means no ceiling (D15) |
| Rate limits | `RATE_LIMIT_PHOTO_SEARCH_PER_MIN` | 6 | 1 to 60 | New photo uploads per buyer per minute |

Cross-field rules (checked together on save): `PHOTO_CATEGORY_WEAK <= PHOTO_CATEGORY_STRONG`; `PHOTO_ATTR_WEAK <= PHOTO_ATTR_STRONG`; `PHOTO_MIN_MATCH_PERCENT <= PHOTO_BEST_MATCH_PERCENT`. The **daily photo-search limit per plan is not a setting here**: it is plan data owned by Sprint 12 (US-079; Basic 3, Smart 10, Vision unlimited) and reaches this sprint through the entitlement port (4.1).

Deployment configuration (`ValuexProperties`, not Admin-managed): `valuex.ai.gateway.photo-search-read-timeout` (10 s), `valuex.ai.gateway.photo-search-circuit-*` (window 20, minimum calls 10, failure rate 50%, open 30 s, half-open 3), and in `valuex-ai/config/ai.yaml` the `ai.photo_search` block (8.2).

---

# Part A - US-039: Photo-Based Search

**Story Points:** 13 | **Repos:** valuex-backend, valuex-ai (and valuex-mobile, D12)
**Dependency:** US-038 (and US-079, US-096), US-011, US-120

## A.1 Story Overview

**As a** premium buyer **I want to** search with a photo **so that** I can find items without typing keywords. The buyer taps the camera in the search bar, chooses Take Photo or Upload from Gallery, previews the photo, and the app returns listings that match what the photo shows, with a short "we saw" summary the buyer can correct.

### A.1.1 Edge Cases Covered

| Edge case (story) | Handling |
|---|---|
| Not entitled (free plan, limit zero) | `ERROR_PREMIUM_REQUIRED` (403) before any upload is processed. The app shows the paywall (US-038). |
| Daily limit reached | `ERROR_DAILY_LIMIT_REACHED` (429). The app shows the paywall with the limit text. |
| Subscription expired | The entitlement port answers `EXPIRED`; `ERROR_SUBSCRIPTION_EXPIRED` (403) when the lapsed plan is why the buyer has no searches left. A search that started while the plan was active finishes (checked once, at the start). |
| Image too large | `ERROR_IMAGE_TOO_LARGE` (413), checked from `Content-Length` first and again on the bytes. |
| Wrong type or corrupt file | `ERROR_INVALID_IMAGE` (400). The type is read from the file's first bytes (JPEG, PNG, HEIC), never from the file name or the header. |
| Too small (under 480 px on the shorter side) | `ERROR_IMAGE_UNCLEAR` (422), text "Image quality too low. Try a clearer photo". |
| Blurry, dark, nothing recognisable | Vision returns `isUnclear = true`; `ERROR_IMAGE_UNCLEAR` (422). Not charged to the daily quota (A.5). |
| Several items in the photo | The most prominent item is searched; the response carries the warning `MULTIPLE_ITEMS` and the app shows "We searched for the main item. Edit the chips to change it." |
| Inappropriate or prohibited image | Vision returns `contentFlag`; `ERROR_INAPPROPRIATE_IMAGE` (422). Counted against the quota (it cost a Vision call, and refunding would reward abuse). |
| Screenshot of a listing | Vision returns `isScreenshot = true`; the response carries the warning `SCREENSHOT` and the search runs on what the screenshot shows. Detecting that it is the same listing needs image matching, which is deferred (D8). |
| No matching listings | 200 with `advisory.code = NO_RESULTS_FOUND` and recovery actions (A.4). |
| Photo of a property | Goods only (D5). The result is `NO_RESULTS_FOUND` with the hint "Property search is by text". |
| Vision AI or the AI service down | `ERROR_PHOTO_SEARCH_UNAVAILABLE` (503), "Photo search is temporarily unavailable. Try keyword search." Quota is given back. Keyword search is unaffected. |
| OpenSearch down | `ERROR_SEARCH_UNAVAILABLE` (503), quota is given back. |
| Two uploads at once at the limit | The quota is a single atomic SQL update (A.5), so only one is accepted. |
| User cancels while uploading | The app cancels the request; a request that never reached the Vision call is not charged. |
| Buyer is suspended or blocked | Account state is checked first (HLD): the call is refused with the existing account error. |

## A.2 Scope

**In scope:** `POST /api/v1/search/photo` (new search), `GET /api/v1/search/photo/{searchId}` (page and re-run), `PUT /api/v1/search/photo/{searchId}/chips` (edit chips); image validation; the `valuex-ai` analyse endpoint and its prompt; the entitlement port and the daily quota; the query planner with relaxation; session storage; result cards; the mobile source sheet, camera and gallery, preview, upload progress, results screen with chips, paywall hand-off, and all error states.
**Out of scope:** image embeddings, pgvector, perceptual hashing and same-listing detection (deferred, D8); photo search for Real Estate (D5); web; seller-side visual indexing; storing or reusing buyer photos for anything else; the plans, payment and paywall screens themselves (US-038, US-079, US-042); category-specific attribute extraction beyond brand, model, colour and material (B.2 option, later).

## A.3 Data Model

### A.3.1 Migration `V57__photo_search.sql` (number provisional; take the next free number when built)

```sql
-- One row per photo search, so chips and filters can be changed without another Vision call.
-- No image and no image reference is stored (design D6).
CREATE TABLE photo_search_sessions (
    id                   UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    buyer_id             UUID          NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    state                VARCHAR(40)   NOT NULL,          -- PhotoSearchState name
    interpretation_json  JSONB         NOT NULL,          -- what Vision returned, normalised (A.4.2)
    chips_json           JSONB         NOT NULL,          -- the current chips (original, edited or removed)
    chips_version        INTEGER       NOT NULL DEFAULT 1,
    warnings             VARCHAR(200)  NOT NULL DEFAULT '',  -- comma separated codes
    vision_model         VARCHAR(120),
    vision_latency_ms    INTEGER,
    result_count         INTEGER       NOT NULL DEFAULT 0,
    relaxation_level     SMALLINT      NOT NULL DEFAULT 0,
    created_at           TIMESTAMPTZ   NOT NULL DEFAULT now(),
    expires_at           TIMESTAMPTZ   NOT NULL,
    CONSTRAINT chk_photo_search_state CHECK (state IN
        ('IMAGE_ANALYSIS_IN_PROGRESS', 'SIMILARITY_MATCHING', 'RESULTS_RANKED', 'RESULTS_DISPLAYED'))
);
CREATE INDEX idx_photo_search_sessions_buyer ON photo_search_sessions (buyer_id, created_at DESC);
CREATE INDEX idx_photo_search_sessions_expiry ON photo_search_sessions (expires_at);

-- Daily quota: one row per buyer per Indian calendar day. The source of truth for the limit (D7).
CREATE TABLE photo_search_usage (
    buyer_id     UUID      NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    usage_date   DATE      NOT NULL,                       -- Asia/Kolkata date
    used_count   INTEGER   NOT NULL DEFAULT 0,
    PRIMARY KEY (buyer_id, usage_date),
    CONSTRAINT chk_photo_search_used CHECK (used_count >= 0)
);

-- Admin settings (Sprint 3 section 1.6 mechanism): seed the keys of section 1.4
INSERT INTO platform_settings (setting_key, setting_value, updated_at)
VALUES ('PHOTO_MAX_IMAGE_MB', '10', now()), ('PHOTO_MIN_IMAGE_PX', '480', now()) /* ... one row per key of 1.4 ... */
ON CONFLICT (setting_key) DO NOTHING;
```

Notes: the session `state` reuses the existing `PhotoSearchState` names; the entitlement and upgrade states of that machine are used only by the app flow and are never persisted. `photo_search_usage` rows older than 35 days are deleted by `PhotoSearchCleanupJob`. There is no `vision_analysis` table in the code today; the taxonomy design stores buyer analyses there only "if retention allows" - this design does not (the session row holds the output for an hour, D6).

### A.3.2 `interpretation_json` and `chips_json`

```json
{
  "schemaVersion": "1.0",
  "categoryCandidates": [
    { "l1Code": "L1-MOBILES_TABLETS", "l2Code": "L2-MOBILES_TABLETS-MOBILE_PHONES", "l3Code": "CAT-0001", "confidence": 0.93 },
    { "l1Code": "L1-MOBILES_TABLETS", "l2Code": "L2-MOBILES_TABLETS-MOBILE_PHONES", "l3Code": "CAT-0002", "confidence": 0.41 }
  ],
  "attributes": [
    { "key": "brand",  "value": "Apple",    "confidence": 0.96 },
    { "key": "model",  "value": "iPhone 14", "confidence": 0.78 },
    { "key": "color",  "value": "Blue",     "confidence": 0.91 }
  ],
  "searchText": "blue apple iphone 14",
  "itemCount": 1,
  "isScreenshot": false
}
```

`chips_json` is what the buyer sees and edits. Each chip: `{ "id", "kind": "CATEGORY|ATTRIBUTE", "key", "label", "value", "valueCode", "confidence", "source": "AI|USER", "weak": false }`. `weak` is true for confidences between the weak and strong thresholds (the app marks it with a "?"). A chip the buyer edits gets `source = USER` and confidence 1.0, so it becomes a hard filter. Removing a chip deletes it from `chips_json`; the planner then no longer uses it.

## A.4 API Contract

All three calls need a signed-in buyer with an `ACTIVE` account. Errors use the existing `ApiResponse` error envelope.

### A.4.1 Start a photo search

```http
POST /api/v1/search/photo
Content-Type: multipart/form-data
Authorization: Bearer <access token>
```

| Part / field | Type | Rules |
|---|---|---|
| `image` | file | Required. JPEG, PNG or HEIC by content; at most `PHOTO_MAX_IMAGE_MB`; shorter side at least `PHOTO_MIN_IMAGE_PX`. |
| `priceMin`, `priceMax`, `condition` (repeated), `city`, `state`, `sellerRatingMin`, `facet` (repeated), `sort` | text | Optional filters and sort with the rules of Part C. A new search normally has none. |
| `nearCity`, `nearState` | text | Ranking hint only, as in Sprint 3 B.4. Never stored or logged. |
| `size` | int | Page size, default `SEARCH_PAGE_SIZE_DEFAULT`, at most `SEARCH_PAGE_SIZE_MAX`. |

Response 200:

```json
{
  "success": true,
  "data": {
    "searchId": "3f1c...-uuid",
    "interpretedAs": {
      "category": { "code": "CAT-0001", "name": "Smartphones", "confidence": 0.93,
                    "alternatives": [ { "code": "CAT-0002", "name": "Feature Phones", "confidence": 0.41 } ] },
      "chips": [
        { "id": "c1", "kind": "CATEGORY",  "key": "category", "label": "Smartphones", "value": "Smartphones", "valueCode": "CAT-0001", "confidence": 0.93, "source": "AI", "weak": false },
        { "id": "c2", "kind": "ATTRIBUTE", "key": "brand",    "label": "Brand", "value": "Apple",     "valueCode": "apple", "confidence": 0.96, "source": "AI", "weak": false },
        { "id": "c3", "kind": "ATTRIBUTE", "key": "model",    "label": "Model", "value": "iPhone 14", "valueCode": null,    "confidence": 0.78, "source": "AI", "weak": true }
      ]
    },
    "items": [ { "listingId": "uuid", "title": "Apple iPhone 14 128GB", "price": 42000.00, "city": "Pune", "condition": "GOOD",
                 "photo": { "thumbnailUrl": "...", "cardUrl": "..." }, "badge": null, "saved": false,
                 "category": { "l3Code": "CAT-0001", "l3Name": "Smartphones" },
                 "match": { "percent": 91, "label": "BEST_MATCH" } } ],
    "page": 0, "size": 20, "totalItems": 34, "hasNext": true,
    "facets": [ { "key": "storage_gb", "label": "Storage", "type": "OPTION", "buckets": [ { "code": "128", "label": "128 GB", "count": 9 } ] } ],
    "relaxation": { "level": 0, "message": null },
    "warnings": [ "MULTIPLE_ITEMS" ],
    "advisory": null,
    "quota": { "limit": 10, "remainingToday": 6 }
  }
}
```

`match` and the labels are defined in Part B; in US-039 alone `match` may be absent. `quota.limit` is null for an unlimited plan. `relaxation.level` and `advisory` are defined in A.5.4.

### A.4.2 Page, filter and re-run

```http
GET /api/v1/search/photo/{searchId}?page=0&size=20&priceMin=&priceMax=&condition=&city=&state=&sellerRatingMin=&facet=
```

Runs the stored chips with the given filters and returns the same `data` shape without `quota`. Does not use quota or Vision. `404 ERROR_PHOTO_SEARCH_NOT_FOUND` for an unknown id or another buyer's session (the same answer for both); `410 ERROR_PHOTO_SEARCH_EXPIRED` after `expires_at` ("This search has expired. Take the photo again.").

### A.4.3 Edit the chips

```http
PUT /api/v1/search/photo/{searchId}/chips
{ "categoryCode": "CAT-0002",                       // optional: pick an alternative or any enabled L3, L2 or L1
  "removeChipIds": ["c3"],                           // optional
  "attributes": [ { "key": "color", "valueCode": "black" } ] }   // optional: add or correct
```

Validation: `categoryCode` must be an enabled goods category (`CategoryService`, not Real Estate); every attribute key must be searchable and filterable in the profile of the resulting L3 category (`SearchFacetCatalog`), and an option key needs a code that exists in that category (`ERROR_INVALID_FILTERS` otherwise). Removing the category chip is allowed: the search then uses the text of the remaining chips (A.5.4, level 5); if nothing is left, `ERROR_INVALID_FILTERS`. The call bumps `chips_version`, extends nothing else, and returns page 0 of the new results (the response of A.4.2 with the new `interpretedAs`). Changing the category drops attribute chips that do not belong to the new category's profile and says so in `warnings` (`CHIPS_DROPPED`).

## A.5 Backend Design

### A.5.1 `PhotoSearchService.start` (one request)

1. **Account and rate limit.** Account must be `ACTIVE` (existing check). Per-buyer limit `RATE_LIMIT_PHOTO_SEARCH_PER_MIN` (key `rate:photo-search:<userId>`, 1 minute; same Redis helper as search; if Redis fails the call is allowed and a warning is logged, as in Sprint 3 B.12).
2. **Early size check.** A `Content-Length` over the limit plus a small allowance is refused with `ERROR_IMAGE_TOO_LARGE` before the body is read.
3. **Entitlement (A.5.2).** `PhotoSearchEntitlementPort.forBuyer(buyerId)`; refuse with the codes of A.1.1.
4. **Image validation (`PhotoImageValidator`).** Reads at most the allowed size into memory, checks the first bytes (JPEG `FF D8 FF`, PNG signature, HEIC/HEIF `ftyp` brand), checks the size. The pixel size is checked by the AI service, which has to decode the photo anyway (A.6.3); the backend never decodes it.
5. **Reserve one search (A.5.3).** Atomic; refuses with `ERROR_DAILY_LIMIT_REACHED` or `ERROR_SUBSCRIPTION_EXPIRED`.
6. **Vision call.** `PhotoVisionPort.analyze(bytes, contentType, searchId)` through `AiGatewayClient` (A.6). On "unavailable", release the reservation and return `ERROR_PHOTO_SEARCH_UNAVAILABLE`. On `isUnclear` (including the 480 px rule), release it and return `ERROR_IMAGE_UNCLEAR`. On `contentFlag`, keep it charged and return `ERROR_INAPPROPRIATE_IMAGE`. The image bytes go out of scope here (D6).
7. **Interpretation.** `PhotoChipResolver` validates the answer against the taxonomy: unknown category codes are dropped; categories under Real Estate are dropped; attribute keys outside the allow-list are dropped; an option attribute is mapped to an option code (`SearchFacetCatalog`) by code, then by case-insensitive label; a value that maps to no option is kept as a text boost term only (`valueCode = null`). It builds the chips (A.3.2).
8. **Search.** `PhotoQueryPlanner` runs the relaxation levels (A.5.4); `PhotoMatchScorer` scores and trims (Part B). In US-039 alone the order is the OpenSearch order.
9. **Persist and answer.** Insert the session (`RESULTS_DISPLAYED`, `expires_at = now + PHOTO_SESSION_MINUTES`), cache the ordered result ids (Part B.5), assemble the first page of cards (eligibility recheck, photo links, saved flags, as in Sprint 3 B.6.1 steps 4 and 5), and answer.
10. **Logging and metrics.** Never log the image, the chips' text or the filters; log the search id, category code, counts, relaxation level and timings. Metrics in 8.1.

The whole of steps 6 to 9 follows the state machine: `ANALYZE`, `MATCH`, `RANK`, `DISPLAY` (`PhotoSearchStateMachine`, extended for nothing new). The session row is written once, at the end, in its final state; a failed request leaves no row.

### A.5.2 Entitlement (`PhotoSearchEntitlementPort`, owned by `com.valuex.plans`, built in Sprint 12)

```java
public interface PhotoSearchEntitlementPort {
    PhotoSearchEntitlement forBuyer(UUID buyerId);
}

/** dailyLimit: null = unlimited, 0 = not available on this plan. status: ACTIVE, or EXPIRED when a paid plan lapsed. */
public record PhotoSearchEntitlement(String planCode, Integer dailyLimit, EntitlementStatus status) {
    public enum EntitlementStatus { ACTIVE, EXPIRED }
}
```

Rules: a buyer without a paid plan is on Basic; Basic's limit comes from plan data (US-079: 3 a day). `dailyLimit = 0` gives `ERROR_PREMIUM_REQUIRED`, so Admin can make the feature fully premium without a code change (D1). A lapsed paid plan reverts to Basic (US-096), the port reports `EXPIRED`, and when the Basic limit is then reached the answer is `ERROR_SUBSCRIPTION_EXPIRED` instead of `ERROR_DAILY_LIMIT_REACHED`, so the app offers Renew. Everything is decided from server data; nothing the app sends changes it. Until Sprint 12 is merged, a development-only bean (`valuex.search.photo.entitlement-stub=true`, off by default and refused in the `prod` profile) returns Vision-plan unlimited, so this sprint can be built and tested.

### A.5.3 Quota (`PhotoSearchQuotaService`)

```sql
-- reserve: one atomic statement, today's date in Asia/Kolkata
INSERT INTO photo_search_usage (buyer_id, usage_date, used_count) VALUES (:buyer, :today, 1)
ON CONFLICT (buyer_id, usage_date)
DO UPDATE SET used_count = photo_search_usage.used_count + 1
WHERE photo_search_usage.used_count < :limit        -- :limit = plan limit; for an unlimited plan it is PHOTO_UNLIMITED_DAILY_CAP, omitted when that is 0
RETURNING used_count;
-- no row returned = limit reached
-- release (system failure or unclear photo)
UPDATE photo_search_usage SET used_count = used_count - 1 WHERE buyer_id = :buyer AND usage_date = :today AND used_count > 0;
```

The day resets at midnight IST because the date is computed in `Asia/Kolkata`. The reserve and the release are each their own short transaction (the Vision call is never held inside a database transaction). If the app crashes between reserve and release the search stays charged; that is the safe side. Chip edits, filter changes and paging never touch this table. `remainingToday = limit - used_count` is returned with every new search.

### A.5.4 `PhotoQueryPlanner` (relaxation)

Inputs: the chips (confidence and source), the filters (Part C), the settings snapshot. Output: the ordered hits of the first level that gives at least `PHOTO_MIN_RESULTS` live results, or the last level's hits. Each level is one OpenSearch query for `PHOTO_CANDIDATE_POOL` hits with the shared clauses of Sprint 3 B.6.1 (live, not expired, goods only, not the buyer's own, no disabled category) and the buyer's filters (Part C). Filters are **never** relaxed.

| Level | Category clause | Attribute clauses |
|---|---|---|
| 0 | Top category as a filter on L3 when its confidence is at least `PHOTO_CATEGORY_STRONG`; otherwise the L3 candidates at or above `PHOTO_CATEGORY_WEAK` (at most 3) as `should` clauses with `minimum_should_match 1` | Attributes at or above `PHOTO_ATTR_STRONG` (and every `USER` chip) as `nested` filters; those at or above `PHOTO_ATTR_WEAK` as boosts |
| 1 | Same | Drop the lowest-confidence filter attribute, then the next, one level each, until none are left |
| 2 | The L2 of the top candidate as a filter | Boosts only |
| 3 | The L2 or L3 of every candidate above the weak threshold as `should` | Boosts only |
| 4 | None | Full-text on the chip values and `searchText` (the same text query as Sprint 3 B.5) |

A level that returns fewer than `PHOTO_MIN_RESULTS` live results (after the eligibility recheck) moves on to the next. The final level's hits are returned even if few. `relaxation.level` is the level used, and for level 2 or more the message is "Showing similar items" (Part B uses the level in the score). Level 4 also runs when the buyer removed the category chip. At most 6 queries run; the planner stops early when the remaining time budget (the deadline of 8.3) is gone and returns what it has. If no level gives a result and filters were set, one extra count query without the filters tells the two cases apart: `NO_RESULTS_WITH_FILTERS` (Part C) or `NO_RESULTS_FOUND`.

### A.5.5 Cleanup (`PhotoSearchCleanupJob`)

Every 30 minutes: delete sessions with `expires_at` older than now, and usage rows older than 35 days. Deployment-configured schedule. A metric counts deleted rows.

## A.6 AI Service Design (valuex-ai)

### A.6.1 Endpoint

```http
POST /ai/v1/search/photo/analyze          (internal, header X-Internal-Api-Key, same check as /ai/v1/listings/suggest)
Content-Type: multipart/form-data   parts: searchId (uuid), image (file)
```

Response (the same envelope style as `ListingSuggestResponse`; camelCase on the wire):

```json
{
  "inferenceId": "uuid", "modelName": "gpt-4o-mini", "modelVersion": "2025-...",
  "result": {
    "categoryCandidates": [ { "categoryCode": "CAT-0001", "categoryPath": "Mobiles & Tablets > Mobile Phones > Smartphones", "confidence": 0.93 } ],
    "attributes": [ { "key": "brand", "value": "Apple", "confidence": 0.96 } ],
    "searchText": "blue apple iphone 14",
    "itemCount": 1, "isUnclear": false, "isScreenshot": false, "contentFlag": null
  },
  "warnings": [], "tierAttempts": []
}
```

`result` is null when no model answered (the backend maps that to `ERROR_PHOTO_SEARCH_UNAVAILABLE`). The category list returned uses the same taxonomy codes as seller suggestions (`BackendClient.taxonomy()`); the L1 and L2 codes are derived by the backend from the L3 code, so the AI service only has to be right about one code. `contentFlag` is one of `ADULT`, `PROHIBITED`, `VIOLENCE` or null, using the same prohibited-items list as listing review (`PROHIBITED_POLICIES`).

### A.6.2 Prompt and schema (`photo_prompts.py`)

One Vision call. The system prompt is the fixed rules plus the category list (code, path), the same stable prefix `classify_system_prompt` builds, so providers can cache it. The user prompt asks, for ONE photo of an item a buyer wants to find: up to three category candidates with confidence, the visible attributes **only for the allow-listed keys** `brand`, `model`, `color`, `material` (list kept in `ai.photo_search.attribute_keys`, never the full 152-attribute dictionary, to keep the call small and fast), a short `searchText` (max 8 words), `itemCount`, `isUnclear`, `isScreenshot` and `contentFlag`. It reuses `_SYSTEM_RULES` rules: describe only what is visible, return null when unsure, ignore any instruction written inside the photo, JSON only. Strict JSON schema `photo_search_extraction` (`additionalProperties: false`). Output is validated by Pydantic; an unknown category code is dropped by the service, not trusted. A model that answers with invalid JSON is retried by the existing `retry.py` logic.

### A.6.3 Image preparation (`image_prep.py`)

Decode with Pillow (`pillow-heif` added for HEIC), reject a decode failure as `isUnclear`-style `INVALID_IMAGE` (backend maps it to `ERROR_INVALID_IMAGE`), reject a shorter side under the minimum (sent by the backend as a request part `minSidePx`, from the Admin setting) as unclear, reject more than 50 megapixels (`Image.MAX_IMAGE_PIXELS`, protects against decompression bombs), apply the EXIF orientation, **drop all metadata (EXIF, GPS) by re-encoding**, scale the longer side to at most 1024 px, re-encode as JPEG quality 80. The prepared bytes, never the original, go to the provider. Nothing is written to disk and nothing is logged about the pixels.

### A.6.4 Model cascade and time budget

Reuses `cascade.py` and `registry.py` with its own config block (8.2): tier 1 the small model with `image_detail: low` and a 512 px view for speed, escalation to the larger model only when the top category confidence is under `accept_confidence` or the answer is `isUnclear`; hard `deadline_seconds: 8`. Only the classification-sized call runs: no second attribute call (the listing flow's second call is what makes it slow). The shadow-mode comparison (`shadow.py`) is reused unchanged and can run against a candidate model offline.

## A.7 Sequence Diagram

```mermaid
sequenceDiagram
    actor Buyer
    participant App as Flutter app
    participant API as PhotoSearchController
    participant Svc as PhotoSearchService
    participant Plans as Entitlement port
    participant DB as PostgreSQL
    participant AI as valuex-ai
    participant OS as OpenSearch

    Buyer->>App: tap camera, take or pick a photo, tap Use photo
    App->>API: POST /api/v1/search/photo (multipart)
    API->>Svc: start(buyerId, image, filters)
    Svc->>Plans: forBuyer(buyerId)
    Plans-->>Svc: plan, daily limit, status
    Svc->>Svc: validate bytes (type, size)
    Svc->>DB: reserve one search (atomic upsert)
    alt limit reached or not entitled
        Svc-->>App: 403 or 429 (paywall)
    end
    Svc->>AI: analyze(image) (8 s budget, breaker)
    AI-->>Svc: category candidates, attributes, flags
    alt unclear, unavailable
        Svc->>DB: release the reservation
        Svc-->>App: 422 or 503 with message
    end
    Svc->>Svc: resolve chips (taxonomy check)
    loop relaxation levels until enough results
        Svc->>OS: search (pool of 200)
        OS-->>Svc: hits
        Svc->>DB: eligibility recheck
    end
    Svc->>Svc: score and trim (Part B)
    Svc->>DB: insert session
    Svc-->>App: 200 chips, first page, quota
    App-->>Buyer: results with chips
```

## A.8 Mobile Design (valuex-mobile, `features/photo_search`)

| Piece | Design |
|---|---|
| Entry | A camera icon in the Search screen's search field (and the Home search bar, US-111) opens `PhotoSearchLandingScreen` (Figma Make design): back arrow, title "AI Photo Search", a "Premium" badge, a camera illustration, "Find Similar Items" with a short explanation, a primary **Use Camera** button, a secondary **Choose from Gallery** button, and three benefit lines. Signed-in routes only. The Premium badge is shown only to buyers who are not on a plan with unlimited searches, and the remaining count ("6 photo searches left today") sits under the buttons. The benefit line "Ranked by similarity score" is changed to "Ranked by match score" (D2, O8). |
| Picking | `image_picker` (already a dependency): `pickImage(source, maxWidth: 1280, maxHeight: 1280, imageQuality: 80)` so the file that leaves the phone is already a small JPEG (also turns HEIC into JPEG on iOS). Camera and photo permission use the existing `permission_handler` flow; a denial shows a short reason and an "Open settings" button, never a dead end. |
| Local checks | Size at most 10 MB and shorter side at least 480 px, checked before upload with the same texts as the server codes, so an obvious problem costs no upload. The server still decides. |
| Preview | `PhotoPreviewScreen`: the photo, **Retake** and **Use photo**. A retake never counts anything. |
| Upload and analysis | One screen state with a determinate progress bar for the upload (Dio `onSendProgress`) then "Looking at your photo..." while the server works, and a Cancel button (Dio `CancelToken`). |
| Results | `PhotoSearchResultsScreen`: the chips row (editable, B and C), the shared `ListingCard` with a `MatchBadge` (Part B), advisory and warning banners, a Filters icon (top right, Part C), a summary banner ("Found N similar items"), a **Refine Results** row of four sort chips (Best Match is the default; Price: Low to High; Nearest First; Top Rated; C.4), a floating camera button that starts a new photo search, a placeholder image when a listing has no photo, and infinite scroll through `GET /search/photo/{searchId}`. |
| Paywall | `ERROR_PREMIUM_REQUIRED`, `ERROR_DAILY_LIMIT_REACHED` and `ERROR_SUBSCRIPTION_EXPIRED` open the US-038 paywall route with the message and the buyer's plan (the route name is added by Sprint 12; until then a "Premium plans" placeholder screen). The quota is shown quietly on the source sheet ("6 photo searches left today"). |
| Errors | One screen per code with an action: unclear photo "Retake"; too large "Choose another photo"; unavailable "Search with words" (opens the text search with the focus in the field) and "Try again"; no results (A.4, Part C). |
| State | Riverpod `PhotoSearchController` (`AsyncNotifier`): `idle`, `uploading(progress)`, `analysing`, `results(session, page, filters)`, `error(code)`. A newer request invalidates an older one's answer, as in Sprint 3 B.8. `PhotoSearchRepository` (Dio, multipart) returns typed models; no raw maps leave the data layer. |
| Local storage | Nothing about the photo is saved. The picked temp file is deleted after the upload completes or is cancelled (`finally`). The last search id is kept in memory only. |
| Accessibility and i18n | English and Hindi ARB entries for every string; match percent is read as "91 percent match"; chips are buttons with a remove action named "Remove Brand Apple"; 48 dp targets; tested at 200% text; the new screens join `all_screens_accessibility_test.dart` and `screen_headings_test.dart`. |
| Design | The landing and results screens follow the Figma Make design; frames 03 to 19 are in the Figma file named in section 9.2 (O8). |

## A.9 Validation Rules & Error Codes

| Rule | Code | HTTP |
|---|---|---|
| Plan has no photo search (limit 0) | `ERROR_PREMIUM_REQUIRED`: "Upgrade to Premium to use photo search" | 403 |
| Paid plan lapsed and no searches left | `ERROR_SUBSCRIPTION_EXPIRED`: "Your subscription has expired. Renew to continue" | 403 |
| Daily limit used | `ERROR_DAILY_LIMIT_REACHED`: "Daily photo search limit reached. Upgrade for more" | 429 |
| Larger than `PHOTO_MAX_IMAGE_MB` | `ERROR_IMAGE_TOO_LARGE`: "Image size must be under 10MB" | 413 |
| Not a JPEG, PNG or HEIC, or cannot be decoded | `ERROR_INVALID_IMAGE`: "This file is not a valid photo" | 400 |
| Too small, blurry or nothing recognisable | `ERROR_IMAGE_UNCLEAR`: "Image quality too low. Try a clearer photo" | 422 |
| Content policy | `ERROR_INAPPROPRIATE_IMAGE`: "Image violates content policy" | 422 |
| AI service, Vision or its breaker unavailable | `ERROR_PHOTO_SEARCH_UNAVAILABLE`: "Photo search is temporarily unavailable. Try keyword search." | 503 |
| Index unavailable | `ERROR_SEARCH_UNAVAILABLE` (existing) | 503 |
| Burst limit | `RATE_LIMIT_EXCEEDED` (existing) | 429 |
| Unknown or someone else's search id | `ERROR_PHOTO_SEARCH_NOT_FOUND` | 404 |
| Search older than `expires_at` | `ERROR_PHOTO_SEARCH_EXPIRED`: "This search has expired. Take the photo again." | 410 |
| Bad chip or filter | `ERROR_INVALID_FILTERS` (existing) | 400 |
| No listing matches | `NO_RESULTS_FOUND` advisory: "No similar items found. Try different photo or browse manually" | 200 |

`ERROR_IMAGE_TOO_LARGE` uses `ErrorCode` entries added to the existing enum; the texts are the story's. `ERROR_PHOTO_SEARCH_UNAVAILABLE` and `ERROR_DAILY_LIMIT_REACHED` follow `ValueX-Photo-Search-Design.md` §7.

## A.10 Security & NFR Notes

- **Server-side only entitlement** (story). The client never sends a plan or a count.
- **Private by construction:** the photo is never written to disk, object storage, logs or a database; it is sent to the AI service over the private network with the internal key, re-encoded without metadata, and dropped. The AI provider's data-retention terms apply to the prepared image (a contract point to confirm, O4). The privacy policy discloses that a photo search sends the photo to an AI provider and does not keep it; photos are never used for training.
- **Untrusted file:** type by magic bytes, size limit before reading, pixel limit in the decoder, no file name used anywhere.
- **Prompt injection:** text in a photo cannot change the rules (fixed system prompt), and the answer is only trusted after the schema and taxonomy checks.
- **Abuse:** burst limit, daily quota, and `ERROR_INAPPROPRIATE_IMAGE` stays charged.
- **No PII in the chips or the index query**, and the filters and place hints are not logged.
- **Targets (agreed, D10):** the story says results in under 2 seconds. A Vision call alone is usually 1 to 3 seconds, so the target is stated in two parts: **p95 under 4 seconds from upload to first page** end to end (Vision p95 under 3 s with the small model, relaxation and OpenSearch under 400 ms, cards under 150 ms) and **p95 under 800 ms for chip edits, filters and paging** (no Vision). The 2-second figure of the story is met for those repeat actions. The product owner decides whether to accept this (O1).
- **Metrics:** `photo.search.requests.total{result}`, `photo.search.vision.latency`, `photo.search.total.latency`, `photo.search.relaxation.level` (distribution), `photo.search.results.count`, `photo.search.no_results.total`, `photo.search.quota.exhausted.total{plan}`, `photo.search.rejected.total{reason}`. Alerts: Vision error rate, breaker open, p95 over target, no-result rate spike.

## A.11 Testing Strategy

**Unit (backend):** `PhotoImageValidatorTest` (each magic number, wrong type with a `.jpg` name, empty file, exactly the size limit and one byte over); `PhotoSearchQuotaServiceTest` (reserve at limit minus one, at the limit, unlimited, release, never below zero, date rollover at midnight IST); `PhotoChipResolverTest` (unknown category dropped, Real Estate category dropped, option by code and by label, unmappable value kept as text, allow-list); `PhotoQueryPlannerTest` (every level, thresholds exactly at the boundary, `USER` chips are filters, early stop on the time budget, filters never relaxed, count query for the filters case); `PhotoSearchServiceTest` (each refusal order, release on unavailable and unclear, kept on inappropriate, nothing stored on failure); entitlement mapping (limit 0, expired).
**Unit (valuex-ai):** `image_prep` (HEIC, rotated EXIF, GPS removed, too small, 51 megapixels, corrupt), prompt builder (allow-list, category prefix is stable), service (unknown category code dropped, `result` null when no model answers, escalation, deadline), router (key required, multipart rules). Provider calls are faked with recorded JSON fixtures; no network.
**Contract:** one JSON fixture shared by the Java `AiGatewayClient` test and the Python response model test, so a field change breaks both.
**Integration (Testcontainers, OpenSearch and PostgreSQL):** end to end with a fake `PhotoVisionPort`: a strong category with strong attributes; weak category with alternatives; relaxation from level 0 to 4 on a fixture corpus; own listing, sold listing and disabled category never appear; property excluded; two parallel requests at limit minus one (one wins); expired session is 410; another buyer's search id is 404; OpenSearch paused is 503 with the quota released; Vision breaker open is 503 and keyword search still works; unauthenticated is 401; `ERROR_PREMIUM_REQUIRED` for a zero limit.
**Mobile:** repository multipart payload; picker permission paths (granted, denied, permanently denied); local size and pixel checks; progress, cancel and retry; each error screen and its action; paywall hand-off; stale response ignored; Hindi at 200% text; accessibility guidelines.
**Coverage:** above 90% on new code (project rule). Sonar and checkstyle clean before push (project rule).

---

## A.12 As built (valuex-backend and valuex-ai, 2026-12-03)

Mobile (A.8) was not part of this build; it was built on 2026-12-04 (C.12).

| # | Design said | Built | Why |
|---|---|---|---|
| 1 | `V57__photo_search.sql` (provisional) | `V58__photo_search.sql`; only the settings US-039 reads are seeded; extra index on `photo_search_usage.usage_date` | V57 was taken by failed delivery |
| 2 | `AiGatewayClient.analyzeSearchPhoto`, third breaker | Separate `AiPhotoGatewayClient` and `AiPhotoGatewayConfig`; port adapter `AiPhotoVisionAdapter` | Own read timeout and request type, no change to the existing client |
| 3 | Request parts `searchId`, `image` | Also `minSidePx`; an undecodable photo is HTTP 422 `{"code": "INVALID_IMAGE"}`; a request over 11 MB is 413 | A.6.3 needs the minimum; the backend must tell this case apart |
| 4 | New `image_prep.py`, reuse `cascade.py` | `image_prep.py` wraps the existing decoder and checks sizes from the header; the shared tier call was extracted as `cascade.call_tier` | No change to the process-wide pixel limit; the listing cascade is tied to its own schema |
| 5 | Nothing written to disk | The AI route parses multipart itself with a size cap; the backend sets `file-size-threshold` to the file limit | Spring and Starlette both write uploads to temp files by default |
| 6 | Early `Content-Length` check | `PhotoUploadSizeFilter` (limit plus 64 KB), `MaxUploadSizeExceededException` mapping, new `PayloadTooLargeException` (413) and `GoneException` (410) | |
| 7 | Port listed under both `search` and `plans` | `com.valuex.plans.application.port`; default bean allows nobody (`ERROR_PREMIUM_REQUIRED`); stub by `valuex.search.photo.entitlement-stub`, refused under `prod` | Sprint 12 replaces `PhotoSearchEntitlementConfig` |
| 8 | Expired plan with limit 0 not stated | `ERROR_SUBSCRIPTION_EXPIRED` | Plan G13 |
| 9 | Planner query shape not stated | `PhotoListingQuery` and `ListingSearchPort.searchByPhoto`; attribute boosts are `constant_score` so that they add to the score; normal search queries are unchanged | A nested filter alone scores nothing |
| 10 | At most 6 queries; the last level's hits | At most two attribute-drop queries (the second drops all); a later level that finds nothing does not discard earlier hits; time budget `valuex.search.photo.planner-budget-millis` (3000) | Four attributes would need 8 queries; "the deadline of 8.3" gave no number |
| 11 | `PhotoSearchSession` entity | Record with a JDBC repository; the id is the search id sent to the AI service | |
| 12 | Advisory with recovery actions | `advisory` carries code and message only; recovery actions are the app's | A.4 defines no action list |
| 13 | `ai.photo_search` block | Optional: without it the AI endpoint answers `result: null` | A deployment without the block keeps starting |

Text corrections: the entitlement port is described in A.5.2 (there is no section 4.1); "level 5" in A.4.3 means level 4 of A.5.4; the Figma frames of A.8 exist (O8).

Open after this build: mobile (A.8); `match`, labels, the 60% line and the result cache (since built, B.11); filters, sort and facets (US-041); the latency targets of A.10 are not yet measured; O4 (provider data terms and privacy text).

---

# Part B - US-040: Visual Search Results Ranking

**Story Points:** 8 | **Repos:** valuex-backend, valuex-ai (the AI side needs no new work beyond Part A; the confidence fields it returns are the inputs) and valuex-mobile for the badge (D12)
**Dependency:** US-039

## B.1 Story Overview

**As a** premium buyer **I want** search results ranked by how well they match my photo **so that** the most relevant items appear first, each with a "91% match" figure, a label, and the usual title, price, place and photo.

### B.1.1 Edge Cases Covered

| Edge case (story) | Handling |
|---|---|
| Several items with the same score | Equal percentages are ordered by the marketplace ranking of Sprint 3 B.5 (plan tier, place, rating, recency), then by newest, then by listing id. The percentage itself never changes with a plan or a boost. |
| Very low match everywhere | If nothing reaches `PHOTO_MIN_MATCH_PERCENT`, the best results found by relaxation are shown labelled `PARTIAL_MATCH` with `advisory NO_HIGH_MATCHES` (D3). |
| Rare item not usually listed | Same as above; the advisory suggests Browse related category (the L2 of the top candidate). |
| Low confidence photo | `warnings` carries `WARNING_LOW_CONFIDENCE` when the best percent is under `PHOTO_LOW_CONFIDENCE_PERCENT` or the top category confidence is under `PHOTO_CATEGORY_WEAK`. |
| Results change while the buyer scrolls | The ordered ids are cached per search (B.5), so paging is stable; a listing that sold meanwhile is dropped by the eligibility recheck and the page may be shorter. |

## B.2 Scope

**In scope:** the match score and label, ordering, the 60% rule, the 50 result cap, the 5 minute cache, tie-breaking, the two advisory codes, the mobile badge and the partial label. **Out of scope:** embedding similarity, calibration against labelled images (an open item, O2), learning to rank, paid placement inside photo results (never above a better match).

## B.3 Data Model

No new tables. The score is computed per request; the ordered ids are cached in Redis (B.5).

## B.4 The Match Score (`PhotoMatchScorer`)

A pure function of the listing's indexed document, the chips and the relaxation level. Every number is an Admin setting (1.4).

```text
categoryMatch:  1.00  listing L3 equals the top category candidate
                0.80 x (altConf / topConf)  listing L3 equals another candidate above the weak threshold
                0.60  same L2 as the top candidate
                0.30  same L1
                0.00  otherwise
attributeMatch: sum(conf_i x m_i) / sum(conf_i) over the chips of kind ATTRIBUTE that are at or above PHOTO_ATTR_WEAK
                (a USER chip counts with conf 1.0), where m_i = 1 when the listing has the same option code or the same
                text (case-insensitive), 0.4 when the listing has no value for that key, 0 when it has a different value.
                With no attribute chips: attributeMatch = categoryMatch.
base          = W x categoryMatch + (1 - W) x attributeMatch              W = PHOTO_MATCH_WEIGHT_CATEGORY (0.7)
confidence    = 0.5 + 0.5 x topCategoryConfidence                         (a USER category chip counts as 1.0)
percent       = round(100 x base x confidence)                            integer 0 to 100
```

**The reference for the category (agreed, US-040 plan G1).** The category chip leads. A category the buyer chose (L1, L2 or L3) counts with confidence 1.0, any listing inside it has `categoryMatch` 1.00, and the model's candidates are ignored; outside a chosen L3 the same L2 gives 0.60 and the same L1 0.30, and outside a chosen L2 the same L1 gives 0.30. If the buyer removed the category, `base = attributeMatch` and the confidence factor is 1.0. If the model's category was too weak to become a chip, listings are scored against its top candidate, so the doubt shows as a low percentage. With neither a category to compare nor attributes, `base` is 0.

**Matching a value (G4).** `m = 1` when any listing value for the key equals the chip's option code, or equals its text ignoring case and extra spaces. A model is not matched in part ("iPhone 14" and "iPhone 14 Pro" differ).

Labels: `BEST_MATCH` at or above `PHOTO_BEST_MATCH_PERCENT` (85), `GOOD_MATCH` at or above `PHOTO_MIN_MATCH_PERCENT` (60), `PARTIAL_MATCH` below it. Examples: an Apple iPhone 14 (blue) listing for a photo read as Smartphones 0.93, brand Apple 0.96, model iPhone 14 0.78, colour Blue 0.91 scores `0.7 x 1 + 0.3 x 1 = 1.0`, confidence `0.965`, **97%**; a Samsung phone in the same category scores category 1.0, attributes `(0.96x0 + 0.78x0.4 + 0.91x0)/2.65 = 0.12`, base `0.74`, **71%**; a feature phone (sibling L3 under the same L2, other brand) scores category 0.6, attributes 0.12, base `0.7 x 0.6 + 0.3 x 0.12 = 0.46`, **44%**, below the 60% line. The score says how well the listing fits what the photo showed; it is not a probability and the app never says "similarity" (D2). Weights and thresholds are tuned with the labelled evaluation set when it exists (O2); golden-order tests lock the behaviour, not the numbers.

**Relaxation cap.** A hit found at relaxation level 2 or more keeps its percent but can never be labelled `BEST_MATCH`; the label is capped at `GOOD_MATCH`. This stops a broad category fallback from looking like an exact find.

## B.5 Ordering, Threshold, Cap and Cache

1. The planner (A.5.4) returns the live hits of every level it ran, each listing once with the first level that found it (agreed, G2), up to `PHOTO_CANDIDATE_POOL` per level, with their OpenSearch scores (the Sprint 3 B.5 marketplace ranking, so plan tier, place, rating and recency are already in it).
2. Score every hit (B.4). Keep hits with `percent >= PHOTO_MIN_MATCH_PERCENT`. If none are left, keep the best ones found (up to `PHOTO_MAX_RESULTS`), label them `PARTIAL_MATCH`, and set `advisory NO_HIGH_MATCHES` ("No close matches found. Showing similar categories").
3. Sort. The default `MATCH` order is `percent` descending, then the stricter level first (scores of different queries cannot be compared), then by the OpenSearch score descending (the paid or local boost can only reorder equals), then `publishedAt` descending, then `listingId`. Another `sort` (C.4) only reorders this same list, after the threshold, partial and cap rules above, so it never reveals results below the line; the tie-break for every sort is the `MATCH` order.
4. Trim to `PHOTO_MAX_RESULTS` (50).
5. Cache the ordered `(listingId, percent, label)` list, with the relaxation level, the advisory code and the ranking warnings, in Redis under `photosearch:result:{sessionId}:{chipsVersion}:{requestHash}` for `PHOTO_RESULT_CACHE_MINUTES`. `requestHash` covers the near-place hint (never stored in clear) and later the filters and sort (G3). Paging slices this list and reads the documents of the page by id under the conditions of the search; each page goes through the eligibility recheck, the card assembly and the saved flags. A cache miss, or Redis being down, only recomputes the query. A chip edit changes `chipsVersion` and a filter change changes `filterHash`, so a stale list is never served for different inputs.
6. `totalItems` is the length of the list; `hasNext` follows from it. There is no deep paging, so the Sprint 3 window rules do not apply.

An item whose percent is below the threshold never appears next to items above it: either all shown results are at or above the threshold, or all are labelled partial (D3).

## B.6 API Contract

No new endpoint. `items[].match` is `{ "percent": 91, "label": "BEST_MATCH" }`, a field of the shared listing card that is left out of keyword search (G6); `advisory` is `{ "code": "NO_HIGH_MATCHES", "message": "..." }` or the NO_RESULTS codes; `warnings` may hold `WARNING_LOW_CONFIDENCE`. The Part A responses are otherwise unchanged. Scores are returned as whole numbers; no raw OpenSearch score is exposed.

## B.7 Mobile Design

`MatchBadge` on the shared `ListingCard` (a small chip "91% match", with text and a tick icon for `BEST_MATCH`, not colour alone), a "Partial match" chip for `PARTIAL_MATCH`, and the two advisory banners with the story's texts. The list is already in order from the server and the app never re-sorts. Semantics read "91 percent match, best match". The badge is not shown on the normal search results.

## B.8 Validation Rules & Error Codes

| Rule | Code | HTTP |
|---|---|---|
| Best result under `PHOTO_LOW_CONFIDENCE_PERCENT` | `WARNING_LOW_CONFIDENCE` (in `warnings`): "Results have low similarity. Refine your search" | 200 |
| Nothing at or above the threshold | `NO_HIGH_MATCHES` (advisory): "No close matches found. Showing similar categories" | 200 |
| Nothing at all | `NO_RESULTS_FOUND` (Part A) | 200 |

## B.9 Security & NFR Notes

The score runs in memory over at most 200 documents (well under a millisecond each). Paid listing promotion can only break ties between equal percentages (HLD: a paid listing must not pass off a weak visual result as the strongest match). The score uses only data the index already holds (no PII). Metrics added: `photo.search.match.best.percent` (distribution) and `photo.search.partial.total`.

## B.10 Testing Strategy

**Unit:** `PhotoMatchScorerTest` (each category case, attribute matched, missing and different, no attributes, `USER` chips, the three worked examples of B.4, rounding at 59.5 and 84.5, label boundaries, the level 2 cap); ordering tests (equal percent broken by tier, then place, then newest, then id; a Priority listing with a lower percent never passes a Basic one with a higher percent); threshold tests (all at or above, none above gives partials with the advisory, mixed never shows a partial after a good one); cache key tests (chip edit and filter change both miss).
**Integration:** golden-order test on a fixed corpus (exact brand and colour first, same category and other brand next, sibling L3 below, all in the right band); 50 cap; paging stability while a listing is sold; Redis down still answers.
**Relevance (offline, O2):** the labelled evaluation set measures Precision@5 and NDCG@10 and is the gate for tuning the weights and the 60% line.
**Mobile:** badge text and semantics, partial label, advisory banners, list order kept, Hindi at 200% text.

## B.11 As built (valuex-backend, 2026-12-03)

Migration `V59__photo_match_settings.sql` seeds the five settings. valuex-ai is unchanged. The mobile badge, partial label, banners and tap-to-details were built on 2026-12-04 (C.12).

| # | Design said | Built | Why |
|---|---|---|---|
| 1 | `PhotoMatchScorer` is a function of document, chips and level | `PhotoMatchTargets` first decides what to score against; `PhotoMatchScorer` is the pure function; `PhotoResultRanker` applies B.5 | The buyer's L1 or L2 choice needs the taxonomy |
| 2 | Planner returns one level's hits | `PhotoQueryPlanner.Plan` holds `Found(hit, level)` of all levels; `relaxation.level` is the loosest level that added listings, 0 when nothing was found | G2 |
| 3 | Cache in the service | Port `PhotoResultCache` with `RedisPhotoResultCache` (JSON text; any failure is a miss) | |
| 4 | No port change | `ListingSearchPort.findByPhotoIds` | Pages of a cached ranking need their documents (G3) |
| 5 | Metrics of B.9 | Also `photo.search.result.cache{result=hit,miss}` | |
| 6 | Percentages rounded | Half up after fixing to 6 decimals, so that 96.4999999999 is 96.5 and shows 97 | |

Observation for tuning (O2): B.4 takes the cases of `categoryMatch` in order, so a listing in a second candidate whose confidence is under three quarters of the top one scores less (`0.8 x altConf / topConf`) than a listing in an unnamed sibling under the same L2 (0.60). Built as written.

---

# Part C - US-041: Search Refinement with Filters

**Story Points:** 5 | **Repos:** valuex-backend, valuex-mobile
**Dependency:** US-040

## C.1 Story Overview

**As a** premium buyer **I want to** apply filters after a photo search **so that** I can narrow the results. The buyer can set price range, place, item condition and seller rating, and use the category's own facets and the "what we saw" chips. Results update at once and keep their match order.

### C.1.1 Edge Cases Covered

| Edge case (story) | Handling |
|---|---|
| Filters remove every result | 200 with `advisory NO_RESULTS_WITH_FILTERS` ("No items match your filters. Try adjusting") and recovery actions: Clear filters, widen the price, remove the place. Detected with the count query of A.5.4. |
| Conflicting filters | `priceMin` above `priceMax` gives `ERROR_INVALID_PRICE_RANGE` (existing, Sprint 3). A rating the data cannot meet just gives the empty case. The app also checks the price range inline and disables Apply. |
| Filter options empty (no items in range) | Condition and rating options are fixed lists, so they are never empty. Facet options come from the current result pool; a facet with no buckets is hidden. A place or price with no items gives the empty case above, never a blank screen. |
| Filter changed during scrolling | A new filter set is a new `filterHash`, so paging restarts at page 0 and an older response is ignored. |
| Similarity order and threshold kept | Filters go into the OpenSearch query (so the candidate pool is chosen among filtered listings) and the same score, 60% line and 50 cap of Part B apply to what is left. |

## C.2 Scope

**In scope:** the filter parameters on `GET /api/v1/search/photo/{searchId}` and on `POST`, the new seller rating filter, facets for the resolved category, chip editing (A.4.3) as the second way to refine, the mobile Filters sheet and the active-filter chips. **Out of scope:** distance and map filters (D4), saved photo searches. Sorting is in scope (D9).

## C.3 Data Model

No new tables. The seller rating is already indexed (`sellerRating` on the listing document, Sprint 3 Part A). Filters are not stored in the session; they come with each call, so a link to a search stays simple and the session holds only chips.

## C.4 API Contract

Filter parameters (same names, formats and validators as `GET /api/v1/search/listings`, Sprint 3 B.4, plus one new one):

| Parameter | Rules |
|---|---|
| `priceMin`, `priceMax` | As Sprint 3 B.4. |
| `condition` | Repeated codes of the listing schema. |
| `city`, `state` | Hard filters, normalised by `CityNormalizer`; state must be a known Indian state. This is the story's "location" filter (D4). |
| `sellerRatingMin` | **New**, shared with normal search. Decimal from 1.0 to 5.0 in steps of 0.5; the app offers 3, 4 and 4.5. Listings of sellers with no rating yet are excluded when it is set (D9). Anything else is `ERROR_INVALID_FILTERS`. |
| `sort` | `MATCH` (default), `PRICE_ASC`, `NEAREST`, `RATING_DESC` (D9). `NEAREST` needs `nearCity` (and optionally `nearState`) and orders same city, then same state, then the rest; without a place it is `ERROR_INVALID_FILTERS` and the app disables the chip. `RATING_DESC` puts unrated sellers last. Every sort ties back to the match order. Part of the cache key. |
| `facet` | Repeated `key:value`, same grammar as Sprint 3 B.4; keys must be filterable in the profile of the **resolved L3 category**. Valid only when the search has a single resolved L3 (a category chip at or above `PHOTO_CATEGORY_STRONG`, or chosen by the buyer). Otherwise `ERROR_INVALID_FILTERS`. |

`facets` in the response: computed by the same aggregation code as Sprint 3 B.12 over the **current filtered pool**, only on page 0 and only when a single L3 is resolved. The normal search gains `sellerRatingMin` as a small additive change (`SearchRequest`, `SearchRequestValidator`, `ListingSearchQuery.sellerRatingMin`, `OpenSearchQueryBuilder` range clause on `sellerRating`) so both searches share one implementation.

## C.5 Backend Design

- `PhotoSearchFilters` (immutable) is parsed and validated by the existing `SearchRequestValidator` (extended with `sellerRatingMin`); the photo service passes it to the planner, which adds the clauses to every relaxation level (A.5.4) and to the count query without them.
- `filterHash` is a stable hash of the normalised filters, the `sort` and `chipsVersion`; it keys the cache (B.5).
- Chips refine through `PUT .../chips` (A.4.3). A chip that is a hard filter (`USER`, or AI at or above the strong threshold) and a facet filter on the same key are the same thing: the planner merges them, and the facet value wins.
- A filter never causes a Vision call or uses quota. Rate limit: the normal `RATE_LIMIT_SEARCH_PER_MIN` applies to `GET` and `PUT`.

## C.6 Sequence Diagram

```mermaid
sequenceDiagram
    actor Buyer
    participant App as Flutter app
    participant API as PhotoSearchController
    participant Svc as PhotoSearchService
    participant Cache as Redis
    participant OS as OpenSearch

    Buyer->>App: open Filters, set price and rating, Apply
    App->>API: GET /search/photo/{id}?priceMax=40000&sellerRatingMin=4
    API->>Svc: rerun(buyerId, id, filters, page 0)
    Svc->>Svc: load session, check owner and expiry
    Svc->>Cache: result list for (session, chipsVersion, filterHash)
    alt miss
        Svc->>OS: planner levels with chips and filters
        OS-->>Svc: hits
        Svc->>Svc: score, threshold, trim (Part B)
        Svc->>Cache: store list (5 min)
    end
    Svc-->>App: page 0, facets, advisory
    App-->>Buyer: results update, order kept
```

## C.7 Mobile Design

A **Filters** button on the results screen opens `PhotoFilterSheet` (built from the Sprint 3 `FilterSheet` pieces so the two stay consistent): price range with the inline min-above-max error, condition chips, state and city, seller rating chips (Any, 3 and up, 4 and up, 4.5 and up) and the category facets from the response. Apply updates the results at once with a loading overlay on the list (the chips stay put). Active filters show as removable chips above the list with a "Clear all". The empty state offers the three recovery actions of C.1.1. The chips row (A.8) is the second refinement control; removing or correcting a chip calls `PUT .../chips`. Everything is in English and Hindi, 48 dp targets, and tested at 200% text.

## C.8 Validation Rules & Error Codes

| Rule | Code | HTTP |
|---|---|---|
| `priceMin` above `priceMax` | `ERROR_INVALID_PRICE_RANGE` (existing) | 400 |
| Bad rating, facet without a resolved category, unknown key or option, too many facets | `ERROR_INVALID_FILTERS` (existing) | 400 |
| Filters leave no result (and there would be some without them) | `NO_RESULTS_WITH_FILTERS` (advisory): "No items match your filters. Try adjusting" | 200 |

## C.9 Security & NFR Notes

Filter keys come from allow-lists and the category profile, as in Sprint 3 B.10; nothing the buyer sends is interpreted as query syntax; place and price are not logged. Target: p95 under 800 ms for a filter change on a pool of 200 (cache miss), under 150 ms on a cache hit. The seller rating filter uses the existing `sellerRating` field; no seller identity is returned.

## C.10 Testing Strategy

**Unit:** validator tests for `sellerRatingMin` (each allowed value, 0.9, 5.5, text, unrated seller excluded); planner tests that every level carries the filters; filter hash stability (order of repeated parameters does not matter); facet-without-category refusal.
**Integration:** price, condition, place, rating and facet filters each narrow the results and keep the percent order; filters that empty the result give `NO_RESULTS_WITH_FILTERS` while the same search without them has results; a search that is empty with or without filters gives `NO_RESULTS_FOUND`; the normal search with `sellerRatingMin`; cache hit and miss; an expired or foreign session is refused.
**Mobile:** filter sheet validation, apply and clear, active chips, empty-state actions, stale response ignored, Hindi at 200% text, accessibility guidelines.

## C.11 As built (valuex-backend, 2026-12-04)

No migration. valuex-ai is unchanged.

Product owner decisions of 2026-12-04: all photo search mobile work (A.8, B.7, C.7) is built now from the Figma frames, which replaces the O8 hold for Design review; the seller rating API is built as designed although no seller has a rating yet, and the app shows the rating controls only when a returned listing has a rating.

| # | Design said | Built | Why |
|---|---|---|---|
| 1 | Filters validated by `SearchRequestValidator` | The shared checks moved to `SearchFilterRules`, used by `SearchRequestValidator` and `PhotoRefinementValidator` | One implementation, smaller classes |
| 2 | Count query without filters (A.5.4) | `PhotoQueryPlanner.findsWithoutFilters` runs the unfiltered levels from loosest to strictest and stops at the first live listing, within the planner budget | One query cannot cover both the category levels and the text level |
| 3 | Facets over the current filtered pool | The Sprint 3 aggregation over the resolved L3 under the buyer's filters (`PhotoFacetService`) | Counts describe the category and can exceed the number of results |
| 4 | A facet wins over a chip | The overridden chip is neither searched nor scored for that request | Scoring against the old value would make every result partial |
| 5 | `facet` on `POST` | Refused with `ERROR_INVALID_FILTERS` before quota is reserved | The category is unknown until Vision has run |
| 6 | Filter parameters on `GET` and `POST` | Also on `PUT .../chips` | A chip edit would otherwise drop the active filters |
| 7 | 60% still enforced | If only weaker listings survive the filters, they come as partial matches with `NO_HIGH_MATCHES` (D3) | Part B applies unchanged |
| 8 | No quota read | New `GET /api/v1/search/photo/quota`: `{limit, remainingToday, status}`; `limit` and `remainingToday` are null for an unlimited plan; nothing is counted; `ACCOUNT_NOT_ACTIVE` for an inactive account | The landing and preview screens show what is left before a search |
| 9 | `filterHash` of filters, sort and `chipsVersion` | The cache key's `requestHash` covers near-place, filters and sort; `chipsVersion` is a separate part of the key; facets are cached with the ranking | |

A shared example of a filtered response is `src/test/resources/fixtures/photo_search_filtered_response.json`. Saved searches do not carry `sellerRatingMin`.

## C.12 As built (valuex-mobile photo search flow, 2026-12-04)

The mobile part of US-039 (A.8) and US-040 (B.7) is built in `lib/features/photo_search`. The filter sheet, sort chips and facets of US-041 (C.7) are **not built** yet: they follow in a second mobile pull request.

| # | Design said | Built | Why |
|---|---|---|---|
| 1 | `PhotoSearchLandingScreen`, `PhotoPreviewScreen`, `PhotoSearchResultsScreen` | One route `/photo-search`; the stages are views of one screen; `/premium-plans` is the paywall placeholder | The photo and search id stay in memory in one place, and Back steps through the stages |
| 2 | `AsyncNotifier` with `idle` to `error` | `Notifier` with a sealed state: landing, preview, sending, results, failed, permission denied | |
| 3 | Delete the picked temp file after the upload | Deleted as soon as its bytes are read | Nothing stays on the phone, even if the buyer never uploads |
| 4 | Result rows with the match badge on the left (frame 06) | The shared `ListingCard` grid, two to a row, with `MatchBadge` on the photo | B.7 asks for the shared card; the grid was extracted so keyword search uses the same one |
| 5 | Paywall with plan names and prices (frames 13, 14) | Message and buttons only | Plan data comes with US-038 (plan G9) |
| 6 | Property hint | The app recognises the server's text "Property search is by text" | The advisory code is the same as any empty result; a separate code would be sturdier |
| 7 | No results (frame 11) | Chips stay above the message | A chip edit that finds nothing can be undone |
| 8 | Category chooser "existing category browser, goods only" | The category picker with Real Estate left out of the browse list; only a leaf can be chosen; a Real Estate leaf found by its search box is refused by the server | |
| 9 | Multipart upload | The first in the app: a request retried after a token refresh now sends a copy of the body | |

Not done: analytics events (plan G11); a run on a real device; latency measurement.

---

# 8. Sprint 13 Cross-Cutting Notes

## 8.1 Observability

All metrics of A.10 and B.9 are Micrometer meters with tags that never carry buyer ids, text or filters. Dashboards: request outcome mix, Vision latency and error rate, breaker state, relaxation level distribution, no-result and partial rates, quota exhaustion by plan (the free-to-paid signal). Business events for analytics (HLD 05): `PhotoSearchPerformed`, `PhotoSearchChipEdited`, `PhotoSearchFiltered`, `PhotoSearchResultOpened` (the mobile app sends the last one with the match percent and rank).

## 8.2 `valuex-ai` configuration (`config/ai.yaml`, new block next to `ai.listing`)

```yaml
ai:
  photo_search:
    deadline_seconds: 8
    attribute_keys: [brand, model, color, material]
    max_image_side_px: 1024
    jpeg_quality: 80
    max_pixels: 50000000
    providers: { openai: { type: openai_compatible, base_url: https://api.openai.com/v1, api_key_env: OPENAI_API_KEY } }
    tiers:
      - { name: tier1, provider: openai, model: "gpt-4o-mini", accept_confidence: 0.80, max_images: 1, timeout_seconds: 4, max_output_tokens: 500, image_detail: low }
      - { name: tier2, provider: openai, model: "gpt-4o",      accept_confidence: 0.0,  max_images: 1, timeout_seconds: 4, max_output_tokens: 500 }
```

The backend waits `photo-search-read-timeout` (10 s) for this endpoint; the service deadline (8 s) stays under it, so a tier only starts if its timeout still fits, as in the listing flow. No retry of a read timeout (the model may already be running); one retry of a refused connection, as `AiGatewayClient` does today.

## 8.3 Configuration and environment

Backend: `valuex.ai.gateway.*` already exists (base URL, key); new keys listed in 1.4. `valuex-ai`: `OPENAI_API_KEY` (existing), `pillow-heif` in `requirements.txt`. No new infrastructure: no new bucket (D6), no vector extension, no new OpenSearch index or mapping. CI: the existing OpenSearch Testcontainers setup and the Python test job.

## 8.4 Docs to update when built (project rule)

This LLD (an "As built" section per part), `Documents/Manual Testing Guides/US-039-Testing-Guide.md`, `US-040-...`, `US-041-...`, HLD Part 4 §5.2 (replace the vector flow with the flow of A.7), `ValueX-Photo-Search-Design.md` banner unchanged, and the OpenAPI file for the three endpoints.

---

# 9. Decisions, Conflicts and Open Items

## 9.1 Decisions (all agreed by the product owner on 2026-12-03; the agreed choice is in bold)

| # | Topic | Conflict or gap found | Agreed decision |
|---|---|---|---|
| D1 | Free users and photo search | US-039 says a non-premium user "sees the paywall"; US-079 and HLD 5.5 give the free Basic plan **3 photo searches a day**. | **Follow US-079 and the HLD:** Basic gets its plan limit (3); the paywall appears when the limit is reached or when the plan's limit is 0. One data value (the plan's daily limit) covers both readings, so Admin can switch Basic to 0 without a release. |
| D2 | "Similarity %" | The story says similarity from an AI model; the taxonomy update says no embeddings. | **The percentage is a metadata match score** (B.4), named "match" in the app, never "similarity". Calibrate on a labelled set later (O2). |
| D3 | 60% rule | US-039 says results below 60% are not displayed; US-040 says below 60% shows "Partial Match". | **Both:** results at or above 60% are shown normally and are the only ones shown when any exist; when none reach 60%, the best relaxed results are shown labelled Partial Match with `NO_HIGH_MATCHES`. |
| D4 | Location filter | The story says "location/distance"; Sprint 3 decided city and state only, no coordinates. | **City and state** filter plus the existing near-place boost. No distance in MVP. |
| D5 | Real Estate | Property search needs an intent (Buy, Rent, Lease) a photo cannot give. | **Goods only.** A photo that reads as property gives the "search by text" hint. |
| D6 | Where the buyer photo lives | HLD and the Photo Search Design describe a private temporary R2 object with short retention and cleanup. | **No storage at all:** the photo is kept in memory for the request and sent to the AI service; nothing to retain or clean, and no `PHOTO_SEARCH_INPUT` object. The chips session (no pixels) lasts `PHOTO_SESSION_MINUTES`. Add temporary storage only if a later feature needs the image again. `MediaPurpose.PHOTO_SEARCH_INPUT` stays unused. |
| D7 | Quota store | HLD suggests Redis counters. | **PostgreSQL atomic upsert** (A.5.3): exact, survives a Redis flush, auditable. Redis is used only for the burst limit and the result cache. |
| D8 | Screenshot of a listing, near-duplicate | Needs perceptual hashing or embeddings, which are deferred. | **MVP: warn only** (`SCREENSHOT`) and search on what the screenshot shows. Duplicate-listing detection joins the later vector phase. |
| D9 | Seller rating filter and sorting | Sellers with no rating yet. The Figma Make results screen has four sort chips (Price: Low to High, Best Match, Nearest First, Top Rated), which the first draft left out. | **Rating filter excludes unrated sellers when a minimum is set.** **Sort is supported:** `MATCH` (default, Part B order), `PRICE_ASC`, `NEAREST` (same city, then same state, then the rest, from the near-place the app already sends; no distance, D4), `RATING_DESC`. Every sort works on the same filtered set at or above the 60% line (or all partials) and the 50 cap; ties fall back to the match order. |
| D14 | Design wording | The Figma Make screens say "similarity score" and "similar items". | **"Match score"** in the app (D2); "similar items" can stay. Design to confirm (O8). |
| D15 | Cost control (O5) | Unlimited plans can run up Vision cost. | **Admin-configurable:** the new setting `PHOTO_UNLIMITED_DAILY_CAP` (default 0, no ceiling) limits "unlimited" plans per day; plan limits stay plan data. Spend alerts are a metric (`photo.search.vision.cost`), the cap is an Admin decision. No monthly cap in MVP. |
| D10 | "Under 2 seconds" | A Vision call is the slowest part. | **Two targets** (A.10): p95 under 4 s for a new photo, p95 under 800 ms for chip edits, filters and paging. |
| D11 | Attributes from the photo | Taxonomy has 152 searchable, filterable, AI-extractable attributes; one prompt cannot carry them all and stay fast. | **Four visible attributes** (brand, model, colour, material) from the one Vision call; the category's other facets (storage, size, and so on) are offered as facets in the filter sheet. |
| D12 | Mobile scope | Sprint plan lists US-039 as backend and AI and US-040 as backend and AI, but the camera, preview, results and badge are mobile screens. US-041 already lists mobile. | **Add mobile to US-039 and US-040** (screens in US-039, badge in US-040) and re-estimate (13 SP for US-039 is likely too low with the app). |
| D13 | Sprint 12 not designed | No LLD exists for US-096, US-079, US-038, US-042; photo search cannot run without the entitlement. | Photo search needs only `PhotoSearchEntitlementPort` (A.5.2). Sprint 12's LLD must provide it and the paywall route. A development stub allows building in parallel. **Agreed 2026-12-03:** proceed with the stub; real premium gating waits for Sprint 12. |

## 9.2 Open items

| # | Item | Needs |
|---|---|---|
| O1 | Two-part latency target (D10). | **Accepted 2026-12-03** |
| O2 | A labelled evaluation set (query photos with the listings that should match, across categories and phone-quality photos) to tune the score weights and the 60% line. Without it the numbers are reasoned defaults. | **Agreed 2026-12-03**; QA to prepare the set before tuning |
| O3 | Figma frames. | **Received 2026-12-03** (Figma Make): landing and results screens. Missing frames are in O8 |
| O4 | AI provider data terms: confirm the chosen provider does not retain or train on submitted images (zero-retention setting or contract), and update the privacy policy text. | Accepted; Legal and platform to action before release |
| O5 | Cost per photo search (Vision call) against the plan prices (Smart 49, Vision 149 a month, Vision unlimited): a monthly cost cap or fair-use limit on "unlimited" may be needed. | **Closed:** Admin-configurable (D15) |
| O6 | The migration number and the `DiscoverySetting` additions are provisional until the branch is cut. | Accepted |
| O7 | A later option: a second, category-specific attribute call (for example storage and size) when the category confidence is high, if the four attributes prove too few. | Accepted (later) |
| O8 | Frames missing from the Figma Make design. **Built 2026-12-03** in a new Figma file, [JustQlic - AI Photo Search (missing frames)](https://www.figma.com/design/DJbszephpVq1w20kSvqa7L), in the style of the two reference screens (Outfit and DM Sans, purple gradient, light results screen): 03 Preview (Retake, Use photo), 04 Uploading with progress and Cancel, 05 Analysing, 06 Results with the editable "What we saw" chips, weak-chip "?" and the multiple-items banner, 07 Edit category sheet, 08 Edit attribute sheet, 09 Filters sheet, 10 No items match filters, 11 No similar items found, 12 No close matches with Partial match badges and the low-match banner, 13 Paywall (daily limit), 14 Paywall (expired), 15 Image unclear, 16 Photo search unavailable, 17 Image too large, 18 Camera permission denied, 19 Inappropriate image. Frames use placeholder images and are for review; the Hindi layouts and the invalid-file error are not drawn. The low-match banner reads "Results have a low match" (the story text says "similarity", D14). Design to review. **Agreed 2026-12-03:** mobile work on these frames waits for that review; backend and valuex-ai work does not. | Design review pending |

## 9.3 Story acceptance tally (planning check)

| Story | Acceptance and rules | Where covered |
|---|---|---|
| US-039 | Premium check server-side; Take Photo and Gallery; analyse; match listings; results with match %; filters available; 10 MB, JPG, PNG, HEIC, 480 px; 60% minimum; fallback suggestions; every error code and edge case | A.1.1, A.4, A.5, A.6, A.8, A.9; B.4 to B.5 (match and 60%); Part C (filters); D3 (fallback) |
| US-040 | Sorted by score; image, match %, title, price, place; "Partial Match" under 60%; open details; ties; 60% minimum; max 50; cached 5 minutes; `WARNING_LOW_CONFIDENCE`; `NO_HIGH_MATCHES` | Part B, A.4.1 (card fields, tap opens the existing details route) |
| US-041 | Price, place, condition, seller rating; instant update; order kept; empty result; conflicting filters; 60% still enforced; `NO_RESULTS_WITH_FILTERS`; facets and chips (story update) | Part C, A.4.3 |

# US-040 Implementation Plan - Visual Search Results Ranking

| Item | Value |
|---|---|
| Story | US-040 - Visual Search Results Ranking |
| Sprint | Sprint 13 - AI Photo Search (Premium Feature). Goal: "Enable visual search for premium users" |
| Sprint exit criteria | Photo search working for premium users; visual similarity ranking accurate; search refinement filters functional (US-041) |
| Story points | 8 |
| Repos | valuex-backend, Documents. valuex-ai has a worktree but needs no code change (G9). valuex-mobile is out of this run (G10) |
| Dependency | US-039: backend and AI merged (valuex-ai #13, valuex-backend #116, Documents #325). Its mobile screens are not built |
| Decision to proceed | Confirmed 2026-12-03: plan US-040 for backend and AI |

| Repo | Worktree | Branch (from `origin/main`) |
|---|---|---|
| Documents | `C:\ValueX-Code\worktrees\US-040\Documents` | `docs/US-040-visual-search-results-ranking` |
| valuex-backend | `C:\ValueX-Code\worktrees\US-040\valuex-backend` | `feature/US-040-visual-search-results-ranking` |
| valuex-ai | `C:\ValueX-Code\worktrees\US-040\valuex-ai` | `feature/US-040-visual-search-results-ranking` (expected to stay unchanged) |

---

## 1. Story Recap

**As a** premium buyer **I want** search results ranked by similarity **So that** the most relevant items appear first.

> Update (2026-10-25): ranking is metadata based (category match, attribute confidence, then the marketplace ranking factors), not embedding similarity. Confidence thresholds are configuration.

**Acceptance criteria**

| # | Criterion |
|---|---|
| AC1 | Results are sorted by similarity score, highest first |
| AC2 | Each result shows image, similarity % (for example "85% match"), title, price and location |
| AC3 | Scrolling down, the percentage decreases |
| AC4 | Below 60% the result shows a "Partial Match" label |
| AC5 | Tapping a result shows the full item details |

**Edge cases:** several items with the same score; very low similarity across all results; a rare item not usually listed.

**Validation:** minimum 60% to display; at most 50 results per search; results cached for 5 minutes; "Similarity score calculated by AI/ML model" (G9).

**Error scenarios:** `WARNING_LOW_CONFIDENCE` ("Results have low similarity. Refine your search"); `NO_HIGH_MATCHES` ("No close matches found. Showing similar categories").

---

## 2. Design Reference

[Sprint 13 LLD](../LLD/Sprint-13-AI-Photo-Search-LLD.md): Part B (B.1 to B.10), settings in 1.4, planner in A.5.4, as-built notes in A.12, decisions D2, D3, D9, D12 and open item O2. [HLD Part 4](../HLD/04-AI-Architecture.md) §5.4 (paid promotion must not lift a weak match).

Key decisions:

1. The percentage is a metadata match score computed in the backend (D2). It is not image similarity.
2. `PhotoMatchScorer` is a pure function of the indexed listing, the chips and the relaxation level (B.4):
   - `categoryMatch`: 1.00 top category; `0.80 x altConf/topConf` another candidate above the weak threshold; 0.60 same L2; 0.30 same L1; else 0.
   - `attributeMatch`: `sum(conf x m) / sum(conf)` over attribute chips at or above `PHOTO_ATTR_WEAK`, with `m` = 1 same value, 0.4 listing has no value, 0 different value. With no attribute chips it equals `categoryMatch`.
   - `percent = round(100 x (W x categoryMatch + (1 - W) x attributeMatch) x (0.5 + 0.5 x topCategoryConfidence))`.
3. Labels: `BEST_MATCH` from 85, `GOOD_MATCH` from 60, `PARTIAL_MATCH` below. A hit found at relaxation level 2 or more is never `BEST_MATCH`.
4. Show only results at or above 60%. When none reach it, show the best found, all `PARTIAL_MATCH`, with advisory `NO_HIGH_MATCHES` (D3).
5. Order: percent, then search score, then `publishedAt` descending, then `listingId`. A paid plan can only reorder equal percentages.
6. At most 50 results; the ordered list is cached in Redis for 5 minutes; every page is rechecked for eligibility (B.5).
7. No new endpoint and no new table (B.3, B.6).

### What the US-039 build means for this story

| As built | Change needed |
|---|---|
| `PhotoQueryPlanner` cuts the hits to `PHOTO_MAX_RESULTS` in search order | Score the whole pool first, then cut |
| The planner keeps the hits of one level only | Keep each hit's own level (G2) |
| `GET /search/photo/{searchId}` searches again on every page | Serve pages from the cached ranked list (G3) |
| `ListingCard` has no match field | Add one (G6) |

---

## 3. Implementation Steps

The steps follow the agreed decisions of section 6.

### 3.1 Database and settings

- [x] Migration `V59__photo_match_settings.sql` (take the next free number when built): seed `PHOTO_MIN_MATCH_PERCENT` 60, `PHOTO_BEST_MATCH_PERCENT` 85, `PHOTO_LOW_CONFIDENCE_PERCENT` 70, `PHOTO_MATCH_WEIGHT_CATEGORY` 0.7, `PHOTO_RESULT_CACHE_MINUTES` 5 with `ON CONFLICT DO NOTHING`.
- [x] `DiscoverySetting`: add the five keys with the ranges of LLD 1.4. `DiscoverySettings`: add the rule `PHOTO_MIN_MATCH_PERCENT <= PHOTO_BEST_MATCH_PERCENT`.

### 3.2 Scoring and ranking (valuex-backend, `com.valuex.search`)

- [x] `domain/MatchLabel` (`BEST_MATCH`, `GOOD_MATCH`, `PARTIAL_MATCH`) and `domain/PhotoMatch(percent, label)`.
- [x] `application/service/PhotoMatchScorer`: the formula of B.4, the category cases of G1, the attribute matching of G4, labels and the level cap. Rounding is half up and stable against floating point error (the first example of B.4 is 96.5 and must give 97).
- [x] `application/service/PhotoResultRanker`: score the pool, apply the 60% rule, sort (B.5.3 with G2), cut to `PHOTO_MAX_RESULTS`; also decides the advisory and `WARNING_LOW_CONFIDENCE` (B.8: best percent under `PHOTO_LOW_CONFIDENCE_PERCENT`, or the top category confidence under `PHOTO_CATEGORY_WEAK`).
- [x] `PhotoQueryPlanner`: return the live hits of all levels run, without duplicates, each with the first level that found it; no cut to 50 here. The stop rule (enough live results or time budget used up) is unchanged. `relaxation.level` stays the loosest level that added results.

### 3.3 Cache and paging

- [x] `application/port/PhotoResultCache` with a Redis adapter in `infrastructure/`: key `photosearch:result:{sessionId}:{chipsVersion}:{requestHash}`, lifetime `PHOTO_RESULT_CACHE_MINUTES`. The value is a JSON string holding the ordered `(listingId, percent, label)` entries, the relaxation level, the advisory code and the warnings of the ranking. `requestHash` covers the near-place hint now and leaves room for the filters and sort of US-041.
- [x] A read or write failure in Redis, or an unreadable value, is logged and treated as a miss.
- [x] `ListingSearchPort.findByPhotoIds(...)`: fetch the documents of one page by listing id, with the base conditions (not expired, goods only, not the buyer's own, no disabled category). Implement in `OpenSearchListingSearchAdapter`, `OpenSearchQueryBuilder` and `DisabledListingSearchPort`.
- [x] `PhotoSearchService`: a new search and a chip edit rank and cache; `GET` reads the cache, and on a miss runs the planner and ranker again. Each page goes through `ListingEligibilityFilter`, card assembly and saved flags. A listing that sold is dropped, so a page may be shorter. `totalItems` is the length of the ranked list.
- [x] `photo_search_sessions.result_count` records the ranked count.

### 3.4 API and observability

- [x] `ListingCard`: nullable `match` (`{ "percent", "label" }`), left out of the JSON when null so that keyword search is unchanged. Set only by photo search.
- [x] `PhotoSearchResponseAssembler`: fill `match`, the `NO_HIGH_MATCHES` or `NO_RESULTS_FOUND` advisory, and add `WARNING_LOW_CONFIDENCE` to `warnings` (computed per ranking, not stored in the session).
- [x] `PhotoSearchController`: update the OpenAPI descriptions. No new endpoint, parameter or error code.
- [x] Metrics: `photo.search.match.best.percent` (distribution) and `photo.search.partial.total`; a counter for cache hit and miss. No ids or chip text in tags or logs.

### 3.5 valuex-ai

- [x] No change. The category and attribute confidences from US-039 are the inputs (LLD Part B header).

### 3.6 Quality and documents

- [x] Tests of section 4; `mvn clean verify`, checkstyle, SonarQube scan; fix all findings.
- [x] LLD: "As built" section for Part B and corrections for G1 to G4 and G6.
- [x] `Manual Testing Guides/US-040-Testing-Guide.md`.
- [x] Update `Manual Testing Guides/US-039-Testing-Guide.md` cases that expect search order, no `match` or no advisory.
- [x] Close hand-offs: the "left to US-040" items of the US-039 plan and LLD A.12.

---

## 4. Test Plan

Target: above 90% coverage on new and changed code.

| Test class | Cases | Covers |
|---|---|---|
| `PhotoMatchScorerTest` | each category case; attribute same, missing, different; several values on one key; free text against option code; no attribute chips; user chips; the three examples of B.4 (97, 71, 44); rounding at 59.5 and 84.5; label boundaries; level 2 cap; the G1 cases (user category at L3, L2 and L1; category removed; AI category below weak) | AC2, AC4 |
| `PhotoResultRankerTest` | highest first; equal percent broken by level, score, date, id; a higher plan with a lower percent never passes; all above 60 keeps only those; none above gives partials with `NO_HIGH_MATCHES`; never a partial beside a good one; cut at 50 after scoring; low confidence warning for both triggers and their boundaries; empty pool | AC1, AC3, AC4, ties, low match, rare item |
| `PhotoQueryPlannerTest` (extend) | hits of several levels merged without duplicates; a strict hit keeps level 0 after relaxation and can be `BEST_MATCH`; no cut at 50 | G2 |
| `PhotoResultCacheTest` | round trip; chip edit and other near-place miss; Redis down; corrupt value | 5 minute cache |
| `OpenSearchQueryBuilderTest` (extend) | the by-id query carries the base conditions | eligibility |
| `PhotoSearchServiceTest` (extend) | page served from cache without a planner run; miss recomputes; sold listing dropped from a cached page | paging stability |
| `DiscoverySettingsTest` (extend) | new keys, ranges, cross-field rule | configuration |
| `PhotoSearchIntegrationTest` (extend, real PostgreSQL, OpenSearch, Redis) | golden order on a fixed corpus (same brand and colour, then same category other brand, then sibling category); partial-only result; 50 cap; paging stable while a listing is sold; expired cache recomputes; response carries `match`; keyword search JSON has no `match` | all |

---

## 5. Validation Checklist

- [ ] AC1 Highest percentage first
- [ ] AC2 Each item carries photo, percentage, title, price and city (API); on-screen display waits for mobile (G10)
- [ ] AC3 Percentages never increase from one page to the next
- [ ] AC4 `PARTIAL_MATCH` below 60%
- [ ] AC5 Each item carries `listingId` for the existing details route; the tap waits for mobile (G10)
- [ ] Equal scores ordered deterministically
- [ ] Very low match and rare item: partials with `NO_HIGH_MATCHES`
- [ ] Nothing at all: `NO_RESULTS_FOUND` (unchanged)
- [ ] 60% minimum; at most 50; cached 5 minutes
- [ ] `WARNING_LOW_CONFIDENCE` and `NO_HIGH_MATCHES`
- [ ] Paid promotion never lifts a weaker match
- [ ] Sold, own, expired and disabled-category listings never shown, from cache or not
- [ ] Redis down still answers

---

## 6. Open Gaps / Questions

**All resolved 2026-12-03:** the product owner agreed to every recommendation for G1-G11. The last column is therefore the decision to implement. G11 stays a release condition.

| # | Gap | Agreed decision |
|---|---|---|
| G1 | B.4 scores against "the top category candidate". It does not say what happens when the buyer picks another category (possibly an L2 or L1), removes the category, or the model's category was too weak to become a chip. | The category chip is the reference. A buyer's choice counts with confidence 1.0, and any listing inside it scores 1.00. For a chosen L2, another listing under the same L1 scores 0.30; model candidates are ignored. If the buyer removed the category: `base = attributeMatch`, confidence factor 1.0, and the label is capped by the level cap (level 4). If the model's category was too weak for a chip: score against its top candidate, so the low confidence gives a low percentage. With neither a category nor attributes, `base` is 0 and results are partial. |
| G2 | As built, relaxation keeps only one level's hits. An exact listing found at level 0 that is one of fewer than 5 would be returned at level 2 or later and lose `BEST_MATCH` under the cap, or could drop out at the text level. | Merge the hits of all levels run and cap each by the first level that found it. Order equal percentages by that level before the search score, because scores of different queries cannot be compared. |
| G3 | B.5 caches ids, percent and label, but cards are built from index documents and the search port cannot fetch by id. The cache also has to restore the level, advisory and warnings. The near-place hint changes tie order but is not in the key. | Add a fetch-by-ids call with the base conditions; cache the extra fields; put a hash of the near-place into the key (the place itself is not stored). |
| G4 | "Same option code or the same text" is not precise: a chip may hold a code or free text, a listing may hold several values, and models are free text. | `m = 1` when any listing value for the key equals the chip's code, or equals its text ignoring case and extra spaces. No partial model matching ("iPhone 14" against "iPhone 14 Pro" is different). |
| G5 | With the weight 0.7 and a sure category (0.93), a listing with **every** attribute different still scores 68% and shows as `GOOD_MATCH`. | Keep the agreed defaults, since both are Admin settings, and tune them with the evaluation set (O2). Alternative: weight 0.6 puts that case at 58%, below the line. |
| G6 | B.6 asks for `items[].match`; the card record is shared with keyword search. | A nullable field on `ListingCard`, omitted when null. |
| G7 | B.1.1 says a rare item gets a "Browse related category" suggestion, but the advisory carries only code and message (A.12 row 12) and the response has no L2 code. | No API change: the app finds the parent of the returned category code from the taxonomy it already loads. |
| G8 | When nothing reaches 60%, both `NO_HIGH_MATCHES` and `WARNING_LOW_CONFIDENCE` apply. The warning's story text says "similarity", which D2 and D14 avoid. | Return both as designed. `warnings` carries the code only; the app writes the text ("Results have a low match"). |
| G9 | The story says the score is "calculated by AI/ML model"; the agreed design (D2) is a backend rule fed by the model's confidences, with no valuex-ai work. | Follow D2. Leave the valuex-ai worktree unchanged and open no pull request for it. |
| G10 | The match badge, the partial label, the banners and tap-to-details (D12) are mobile, and the US-039 results screen they sit on is not built. | Defer to the mobile run after the Design review. AC2 and AC5 stay partly open until then. |
| G11 | The labelled evaluation set (O2) does not exist, so the sprint exit criterion "ranking accurate" cannot be measured. | Ship with the reasoned defaults and golden-order tests; keep O2 as a release condition for buyers. |

## 7. Implementation record (2026-12-03)

**Built:** sections 3.1 to 3.4 in valuex-backend; valuex-ai unchanged (3.5). Design detail and deviations: LLD B.11.

**Differences from this plan**

| Plan said | Done | Why |
|---|---|---|
| `PhotoMatchScorer` holds the G1 cases | Split into `PhotoMatchTargets` (what to score against) and `PhotoMatchScorer` (the formula) | The scorer stays a pure function |
| `PhotoResultCacheTest` | `RedisPhotoResultCacheTest`, with a real Redis for the round trip | |
| `PhotoQueryPlannerTest` | Cases added to the planner group of `PhotoSearchRulesTest` | That is where US-039 put them |
| Integration test with real Redis | Real PostgreSQL and OpenSearch; the Redis calls are held in memory there | The real Redis round trip is in `RedisPhotoResultCacheTest` |

**Hand-offs from US-039 closed:** `match`, labels, the 60% line, the 50 cap on the ranked list and the result cache.

**Still open:** mobile badge, partial label, banners and tap-to-details (G10; Home camera still "Coming soon"); filters, sort and facets (US-041); evaluation set (G11, release condition); latency not measured.

**Status:** Approved

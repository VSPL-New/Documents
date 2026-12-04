# US-041 Implementation Plan - Search Refinement with Filters (and Sprint 13 completion)

| Item | Value |
|---|---|
| Story | US-041 - Search Refinement with Filters |
| Sprint | Sprint 13 - AI Photo Search (Premium Feature). Goal: "Enable visual search for premium users" |
| Sprint exit criteria | Photo search working for premium users; visual similarity ranking accurate; search refinement filters functional |
| Story points | 5 in `Sprint-plan.md` for US-041 alone. This plan also carries the unbuilt mobile work of US-039 and US-040, so the real size is far larger (G13) |
| Repos | valuex-backend, valuex-mobile, Documents. valuex-ai: no code change expected |
| Dependency | US-040: backend merged (valuex-backend #117, Documents #326). US-039 and US-040 mobile: not built |
| Scope decision | Product owner, 2026-12-04: cover backend, all photo search mobile, filters, and everything left to complete photo search and meet the Sprint 13 goals. This replaces the "mobile waits for Design review" hold (LLD O8, US-040 G10) |
| Rating decision | Product owner, 2026-12-04: build the seller rating API as designed; the app hides the rating controls until ratings exist |

| Repo | Worktree | Branch (from `origin/main`) |
|---|---|---|
| Documents | `C:\ValueX-Code\worktrees\US-041\Documents` | `docs/US-041-search-refinement-filters` |
| valuex-backend | `C:\ValueX-Code\worktrees\US-041\valuex-backend` | `feature/US-041-search-refinement-filters` |
| valuex-mobile | `C:\ValueX-Code\worktrees\US-041\valuex-mobile` | `feature/US-041-search-refinement-filters` |

---

## 1. Story Recap

**As a** premium buyer **I want to** apply filters after photo search **So that** I can narrow down results.

> Update (2026-10-25): filters and facets come from the category's profile (US-006) and OpenSearch (US-120), including the extracted chips from photo search.

| # | Acceptance criterion |
|---|---|
| AC1 | With photo search results, tapping "Filters" offers price range, location/distance, item condition and seller rating |
| AC2 | Applying filters updates the results instantly |
| AC3 | Similarity ranking is preserved within the filtered set |

**Edge cases:** filters remove every result; conflicting filters; filter options empty.
**Validation:** filters apply on top of similarity results; ranking maintained; 60% minimum still enforced.
**Error:** `NO_RESULTS_WITH_FILTERS`: "No items match your filters. Try adjusting".

### 1.1 What is left of Sprint 13

| Item | State on `origin/main` | In this plan |
|---|---|---|
| US-039 backend and AI | Built (LLD A.12) | Quota read endpoint only (G2) |
| US-039 mobile (A.8) | Not built; Home camera shows "Coming soon" | 3.5 to 3.7 |
| US-040 backend | Built (LLD B.11) | Changes needed for filters and sort |
| US-040 mobile: badge, partial label, banners, tap to details (B.7) | Not built | 3.6 |
| US-041 backend and mobile (Part C) | Not built | 3.1 to 3.4, 3.8 |
| Latency measurement (D10), evaluation set (O2), HLD update, privacy wording (O4) | Open | 3.9, section 7 |
| Real premium entitlement (Sprint 12) | Not built; the default bean allows nobody | Not in this plan (G1) |

---

## 2. Design Reference

- [Sprint 13 LLD](../LLD/Sprint-13-AI-Photo-Search-LLD.md) v0.5: Part C (US-041), A.4, A.5.4, A.8, A.9, A.12, B.5, B.7, B.11, sections 8 and 9.
- Figma [missing frames 03-19](https://www.figma.com/design/DJbszephpVq1w20kSvqa7L). Frame names and texts were read during planning; the visuals were not. Take a screenshot of each frame before building its screen.
- Figma Make landing and results screens: described in LLD A.8; not opened during planning.
- [Flutter design system](../../valuex-mobile/docs/Flutter-Design-System.md), [CODING_STANDARDS.md](../CODING_STANDARDS.md).

Key decisions that shape the build:

- Filters go into the OpenSearch query at **every** relaxation level and are never relaxed. The same score, 60% line and 50 cap apply to what is left (C.1.1). If nothing in the filtered set reaches 60%, the best are shown as Partial Match with `NO_HIGH_MATCHES` (D3, G6).
- Location means city and state; no distance (D4).
- `sellerRatingMin`: 1.0 to 5.0 in steps of 0.5; unrated sellers are excluded when set (D9). **No seller has a rating today** (`NoReputationDataAdapter`), so the filter matches nothing in real data.
- `sort`: `MATCH` (default), `PRICE_ASC`, `NEAREST`, `RATING_DESC`. A sort only reorders the already thresholded and capped list; ties keep the match order (B.5, C.4).
- Facets only when one L3 is resolved (strong category chip, or chosen by the buyer).
- A facet on the same key as a chip wins over the chip (C.5).
- Filters are not stored in the session; they come with each call. No Vision call and no quota for filters.
- The match figure is called "match", never "similarity" (D2, D14).

---

## 3. Implementation Steps

Before coding: rebase each branch on `origin/main`. Build order: backend, then mobile, then documents, as separate pull requests.

### 3.1 valuex-backend: configuration and shared search

- [x] No new table. Add a migration only if a new setting is introduced (none planned; next free number is V60).
- [x] `SearchRequest`, `SearchController`, `SearchRequestValidator`, `ListingSearchQuery`: add `sellerRatingMin` (allowed 1.0 to 5.0, step 0.5, otherwise `ERROR_INVALID_FILTERS`). Keep the existing compatibility constructors so other callers do not change.
- [x] `OpenSearchQueryBuilder.baseFilters`: range `sellerRating >= min` (the mapping already has the field).
- [x] Extract the price, condition, place, rating and facet checks of `SearchRequestValidator` into a method both searches call, so there is one implementation (C.4).

### 3.2 valuex-backend: photo filters, sort and facets

- [x] `application/dto/PhotoSearchFilters` (immutable): price, conditions, city and state keys, `sellerRatingMin`, facet filters; `isEmpty()` and a canonical form for hashing (order of repeated values does not matter).
- [x] `domain/PhotoSort`: `MATCH`, `PRICE_ASC`, `NEAREST`, `RATING_DESC`. Unknown value, or `NEAREST` without `nearCity`, gives `ERROR_INVALID_FILTERS`.
- [x] A `PhotoRefinementValidator` that resolves the L3 from the chips (`PHOTO_CATEGORY_STRONG` or `USER`) and validates facets against `SearchFacetCatalog`; facet without a resolved L3, unknown key or option, or more than `SEARCH_MAX_FACETS`, gives `ERROR_INVALID_FILTERS`.
- [x] `PhotoListingQuery` and `buildPhoto`: carry the filters into the filter clause (reuse `baseFilters` and `nestedFilter`).
- [x] `PhotoQueryPlanner`: filters on every level; a chip whose key has a facet filter is removed from required, boosts and level 4 text.
- [x] `PhotoMatchTargets`: an attribute overridden by a facet is not scored for that request (G4).
- [x] `PhotoResultRanker`: apply the sort after threshold, partial and cap. `PRICE_ASC` by price; `NEAREST` same city, then same state, then the rest; `RATING_DESC` unrated last. All fall back to the existing `ORDER`.
- [x] `NO_RESULTS_WITH_FILTERS`: only when the filtered ranking is empty and filters are set. Check the unfiltered pool (G5); if it has live listings return this advisory, otherwise `NO_RESULTS_FOUND`.
- [x] `PhotoSearchResponseAssembler.advisory`: map each advisory code to its own message (today any ranking advisory gets the `NO_HIGH_MATCHES` text). Count `photo.search.partial.total` only for `NO_HIGH_MATCHES` in `PhotoSearchService.report`.
- [x] Facets: on page 0 with a resolved L3, run the Sprint 3 aggregation (`ListingSearchPort.search`, size 0, L3 plus the buyer's filters) and reuse the bucket labelling of `ListingSearchService` by extracting it into a shared mapper (G3). Add `facets` to `PhotoSearchResponse`, and store them in `PhotoRankedResults` so a cache hit returns them.
- [x] Cache key: `requestHash` covers the near-place, the canonical filters and the sort (`chipsVersion` is already part of the key).
- [x] `PhotoSearchService`: pass a refinement object through `start`, `page` and `editChips`. On `POST`, check filter and sort syntax before quota is reserved (G7).
- [x] `PhotoSearchController`: add `priceMin`, `priceMax`, `condition` (repeated), `city`, `state`, `sellerRatingMin`, `facet` (repeated), `sort` to `POST`, `GET /{searchId}` and `PUT /{searchId}/chips` (G8); update the OpenAPI annotations.
- [x] Logging: no filter values or places in logs or metric tags.

### 3.3 valuex-backend: quota read (new, G2)

- [x] `GET /api/v1/search/photo/quota`: returns `limit` (null for unlimited), `remainingToday` (null for unlimited) and `status`, from `PhotoSearchEntitlementPort` and `PhotoSearchUsageRepository`. Account must be `ACTIVE`; nothing is reserved.

### 3.4 Contract

- [x] One JSON example of a filtered response (with facets and advisory) kept as a fixture and used by the mobile model tests.

**Backend as built (2026-12-04):** 3.1 to 3.4 are done. Deviations: the shared checks live in a new `SearchFilterRules` class; `PhotoMatchTargets` did not change, because the chip a facet overrides is removed before planning and scoring (G4); the ranking steps moved from `PhotoSearchService` into a new `PhotoRankingService`; the quota read is in `PhotoQuotaStatusService`. See LLD C.11.

### 3.5 valuex-mobile: data and state (`lib/features/photo_search/{data,domain,presentation}`)

- [x] `PhotoSearchRepository` (Dio): multipart upload with `onSendProgress` and `CancelToken`, receive timeout above the backend's 10 s, page, edit chips, quota; typed models only. Paths in `ApiConstants`.
- [x] Domain: session, chip, interpretation, match, advisory, warnings, quota; reuse `SearchListing` (add an optional `match`).
- [x] Riverpod `PhotoSearchController`: `idle`, `uploading(progress)`, `analysing`, `results`, `error(code)`; infinite scroll; a newer request makes an older answer ignored; the picked temp file is deleted in `finally`; the search id stays in memory only.
- [x] Photo input: reuse `DevicePhotoSource` (longest side 1280, quality 80) and `PhotoAccessDeniedException`; local checks (10 MB, shorter side 480) with the server's texts; "Open settings" through `permission_handler`.
- [x] Confirm that `ApiLogInterceptor` stays free of bodies (it logs method, path and status today).

### 3.6 valuex-mobile: screens

- [x] `PhotoSearchLandingScreen`: title, Premium badge (hidden for unlimited), Use Camera, Choose from Gallery, benefit lines ("Ranked by match score"), remaining count from the quota call.
- [x] `PhotoPreviewScreen` (frame 03): Retake, Use photo, remaining count.
- [x] Upload and analysing states (frames 04, 05) with progress and Cancel.
- [x] `PhotoSearchResultsScreen` (frame 06): summary count, "What we saw" chips with the weak "?", warning and advisory banners, shared `ListingCard`, infinite scroll, floating camera button, image placeholder, tap opens `RouteNames.listingView`, save heart.
- [x] `MatchBadge` on the shared card: "91% match", tick and text for Best Match, "Partial match" chip; semantics "91 percent match, best match". Not shown in normal search.
- [x] Chip editing (frames 07, 08): category sheet with alternatives, "Choose another category" (existing category browser, goods only) and Remove; attribute sheet with the options from `GET /categories/{code}/listing-schema`; `CHIPS_DROPPED` message.
- [x] Banners: multiple items, screenshot, relaxation "Showing similar items", `WARNING_LOW_CONFIDENCE` ("Results have a low match. Refine your search"), `NO_HIGH_MATCHES` (frame 12).
- [x] Empty and error screens, each with its actions: no results (11: Take another photo, Browse categories, Search with words; property hint), image unclear (15), unavailable and index unavailable (16), too large (17), invalid file (same layout as 17), permission denied (18), inappropriate (19), search expired (take the photo again), rate limit, account not active, offline.

### 3.7 valuex-mobile: entry points, paywall, platform

- [x] Replace `showComingSoon` for `onPhotoSearch` in `home_screen.dart`; add a camera button beside `VoiceSearchButton` in `search_screen.dart`.
- [x] Routes in `route_names.dart`, `app_router.dart` and `route_guard.dart` (signed-in, `home` step only).
- [x] Paywall screens (frames 13, 14) for `ERROR_PREMIUM_REQUIRED`, `ERROR_DAILY_LIMIT_REACHED`, `ERROR_SUBSCRIPTION_EXPIRED`; the Upgrade or Renew button opens a "Premium plans" placeholder until US-038. No plan prices hard-coded (G9).
- [x] `Info.plist`: camera and photo library texts mention photo search.

**Photo search flow as built (2026-12-04):** 3.5 to 3.7 are done, except the parts that belong with filters and sort and move to the second mobile pull request: `PhotoRefinement`, reuse of `SearchFacet`, and the "Refine Results" sort chips. Other deviations are in LLD C.12.

### 3.8 valuex-mobile: filters and sort (US-041)

- [ ] `PhotoRefinement` (filters and sort) in the domain and repository; reuse `SearchFacet`; active facet filters are cleared when the category changes.
- [ ] `PhotoFilterSheet` (frame 09): price range with inline min-above-max error and disabled Apply, condition chips, state and city, seller rating chips (Any, 3+, 4+, 4.5+), category facets (empty facet hidden), Clear all. Extract the shared sections of `filter_sheet.dart` (`_Section`, `_RangeFields`, facet section) into widgets used by both sheets.
- [ ] Filters button with a count badge; removable active-filter chips with "Clear all"; loading overlay on the list while the chips stay in place; a new filter set restarts at page 0.
- [ ] Sort chips: Best Match, Price: Low to High, Nearest First (disabled without a known place), Top Rated.
- [ ] Rating controls and Top Rated are shown only when the results hold at least one listing with a seller rating, or a rating filter is already active (G10).
- [ ] No-match-with-filters state (frame 10): Clear filters, Widen price range, Remove location.

### 3.9 Localization, accessibility, sprint completion

- [ ] English and Hindi ARB entries for every string; 48 dp targets; 200% text; chip remove actions named ("Remove Brand Apple"); add the new screens to `all_screens_accessibility_test.dart` and `screen_headings_test.dart`.
- [ ] Analytics events (LLD 8.1): the app has no analytics hook, so record them as follow-up (G11).
- [ ] End-to-end run on a device against the local stack with `PHOTO_SEARCH_ENTITLEMENT_STUB=true`, the real `ai.photo_search` block and a seeded index.
- [ ] Measure p95: new photo (< 4 s), filter, chip edit and paging (< 800 ms), cache hit (< 150 ms); record in the testing guide.
- [ ] `Documents/scripts`: a small evaluation script that sends a labelled photo set to the API and reports Precision@5 and NDCG@10 (O2). It can be run once QA supplies the set (G12).

### 3.10 Quality gates and documents

- [ ] Coverage above 90% on new code in both code repos; checkstyle, `flutter analyze`, SonarQube scan; fix all findings before push.
- [ ] LLD: "As built" for Part C; update A.12 and B.11 for mobile; record the 2026-12-04 decisions and the new quota endpoint; fix the stale A.8 "Figma frames are not provided" row.
- [ ] HLD Part 4 section 5.2: replace the vector flow with LLD A.7; HLD Part 7 photo search API section: match the built endpoints.
- [ ] `Manual Testing Guides/US-041-Testing-Guide.md`; add mobile steps to the US-039 and US-040 guides.
- [ ] Draft privacy wording for photo search (the photo goes to an AI provider and is not kept) for Legal (O4).

---

## 4. Test Plan

| Area | Tests | Covers |
|---|---|---|
| `SearchRequestValidatorTest` | each allowed rating, 0.9, 5.5, 4.2, text, blank; price min above max, negative, three decimals; unknown condition and state | AC1, conflicting filters |
| `OpenSearchQueryBuilderTest` | rating range; every photo filter in the query; unfiltered queries unchanged | AC1, regression |
| Refinement validator tests | facet with weak, absent, L2 or user L3 category; unknown key or option; too many facets; `NEAREST` without place; unknown sort | `ERROR_INVALID_FILTERS` |
| Planner tests (`PhotoSearchRulesTest`) | every level carries the filters; facet overrides the chip; early stop and time budget unchanged | validation "filters on top" |
| `PhotoResultRankerTest` | each sort; ties fall back to match order; sort never reveals a result below 60%; cap before sort; all-partial filtered set | AC3, 60% rule |
| `PhotoSearchServiceTest` | `NO_RESULTS_WITH_FILTERS` against `NO_RESULTS_FOUND`; no Vision call or quota on filtering; cache hit and miss per filter and sort; facets on page 0 only; invalid filters on `POST` reserve nothing; chip edit with filters | AC2, error scenario |
| Cache tests | hash stable across parameter order; facets survive the Redis round trip | AC2 |
| Quota endpoint tests | limit 0, expired, unlimited, partly used, inactive account, 401 | G2 |
| Backend integration (Testcontainers) | price, condition, city, state, rating (seeded index ratings) and facet each narrow and keep percent order; filters that empty the result; normal search with `sellerRatingMin`; foreign and expired session | AC1 to AC3 |
| Mobile repository and model tests | multipart payload, query parameters, fixture parsing, error mapping | contract |
| Mobile controller tests | progress, cancel, retry, stale response ignored, paging, temp file deleted, filters reset page | AC2, filter change while scrolling |
| Mobile widget tests | filter sheet validation, apply and clear; active chips; rating hidden and shown; each sort chip; badge text and semantics; list order kept; chip sheets; each banner, empty and error screen with its actions; paywall hand-off; permission granted, denied, permanently denied; local size and pixel checks | AC1, edge cases |
| Mobile accessibility and l10n | guideline tests, headings, Hindi at 200% text | design system |
| Mobile integration test | pick (faked) to results to filter to listing details | whole flow |
| Manual and measured | device run with the real model; latency percentiles | D10, sprint exit |

---

## 5. Validation Checklist

**US-041**

- [ ] AC1 Filters offers price, city/state, condition, seller rating (hidden until ratings exist, G10)
- [ ] AC2 Results update on Apply without a new photo
- [ ] AC3 Match order kept; 60% line and 50 cap hold under every filter and sort
- [ ] Filters remove everything: `NO_RESULTS_WITH_FILTERS` with three recovery actions
- [ ] Conflicting price range blocked in the app and refused by the server (`ERROR_INVALID_PRICE_RANGE`)
- [ ] Empty facet hidden; never a blank screen
- [ ] `ERROR_INVALID_FILTERS` for bad rating, sort, facet

**US-039 and US-040 remaining**

- [ ] Take Photo and Upload from Gallery, from Home and Search; preview; progress; cancel
- [ ] Chips shown and editable; no quota used by edits
- [ ] Match percent, Best Match, Partial Match, banners, tap to details, order never changed by the app
- [ ] Every error code of A.9 has a screen and an action; paywall for the three entitlement codes
- [ ] Permission denial never a dead end; photo not kept on the device
- [ ] English, Hindi, accessibility

**Sprint 13 exit criteria**

| Criterion | Can be shown after this plan | Still needed |
|---|---|---|
| Photo search working for premium users | Full flow with the development entitlement stub | Sprint 12 entitlement and paywall (G1) |
| Visual similarity ranking accurate | Golden-order tests; evaluation script | QA's labelled set, then tuning (G12) |
| Search refinement filters functional | Yes (rating verified on seeded data only) | A ratings story for real data (G10) |

---

## 6. Release conditions (outside the code)

- Sprint 12 entitlement bean replaces `PhotoSearchEntitlementConfig`; the stub stays off in production.
- `config/ai.yaml` in each deployment has the `ai.photo_search` block.
- O4: Legal and platform confirm the AI provider does not keep or train on photos; privacy text published.
- O2: evaluation set run and thresholds accepted.

---

## 7. Open Gaps / Questions

**Decided (product owner, 2026-12-04):** all recommendations for G1 to G15 are accepted. The plan above follows them. G1 leaves the "photo search working for premium users" exit criterion open until Sprint 12; the release conditions in section 6 still apply.

| # | Gap | Accepted recommendation |
|---|---|---|
| G1 | "Working for premium users" needs real plans. Sprint 12 (US-038, US-079, US-096) is not built and has no LLD. Without the stub every buyer gets `ERROR_PREMIUM_REQUIRED`, so after this release the new camera entry only leads to a paywall placeholder in production. | Keep D13: build and verify with the stub; do not build an interim entitlement here; record this exit criterion as open until Sprint 12. Do not release the mobile entry to buyers before then. |
| G2 | The landing and preview screens show "6 photo searches left today" before any search, but only a new search returns quota. | Add `GET /api/v1/search/photo/quota` (3.3). |
| G3 | C.4 says facets are counted over the "current filtered pool". A Sprint 3 aggregation over L3 plus the buyer's filters ignores chips and the 60% line, so counts can exceed the number of results. | Accept this; the counts describe the category. The alternative is counting inside the ranked list, which needs new aggregation code. |
| G4 | C.5 says a facet wins over a chip, but not how the listing is then scored. Scoring against the old chip value would turn every result into a partial match. | Leave that attribute out of the score for the request. |
| G5 | A.5.4 asks for one extra count query without filters; one query cannot cover both the category levels and the text level. | Run the unfiltered steps from loosest to strictest and stop at the first with a live listing, within the planner time budget. |
| G6 | "60% still enforced" against D3: if only matches below 60% survive the filters, are they shown? | Yes, as Partial Match with `NO_HIGH_MATCHES` (C.1.1 applies Part B unchanged). |
| G7 | `POST` accepts `facet`, but the L3 is unknown until Vision has run (and cost money). | Refuse `facet` on `POST` with `ERROR_INVALID_FILTERS` before quota is reserved. The app never sends filters on `POST`. |
| G8 | `PUT .../chips` has no filter parameters in the LLD, so a chip edit would drop the active filters. | Accept the same query parameters on `PUT`. |
| G9 | Paywall frames 13 and 14 show plan names and prices that are Sprint 12 data. | Show the message and buttons only; plan cards come with US-038. |
| G10 | The app has no flag saying whether ratings exist. | Show rating controls only when a returned listing has a rating. No API change; they appear on their own once a ratings story is built. |
| G11 | No analytics hook in the app for `PhotoSearchPerformed`, `ChipEdited`, `Filtered`, `ResultOpened`. | Follow-up story; backend metrics cover volumes meanwhile. |
| G12 | The labelled evaluation set (O2) does not exist; QA owns it. | Ship the script and defaults; keep accuracy as a release condition. |
| G13 | The scope is far beyond 5 SP: the whole mobile feature for three stories. | Re-estimate; deliver as a backend pull request, then mobile in two (photo flow; filters and sort). |
| G14 | Design review of frames 03-19 (O8) has not been recorded; Hindi layouts and the invalid-file error are not drawn. | Build from the frames now (product owner decision above); Design reviews the running app; invalid file reuses the layout of frame 17. |
| G15 | Saved searches reuse normal search criteria; they will not carry `sellerRatingMin`. | Leave saved searches unchanged. |

---

**Status:** Approved

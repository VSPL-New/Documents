# US-040 Manual Testing Guide - Visual Search Results Ranking (backend)

**Scope of this guide:** `valuex-backend` over the API, and the mobile badge and banners (last section). `valuex-ai` is unchanged.

## 1. Prerequisites and setup

As in the [US-039 guide](US-039-Testing-Guide.md), sections 1 and 2. Flyway also applies `V59__photo_match_settings.sql`. Publish at least:

- 6 listings of one phone model and colour (the photo's own),
- 2 phones of another brand and colour, and 1 phone with no brand or colour filled in,
- 2 listings in a sibling category, 1 sofa.

```bash
BASE=http://localhost:8080/api/v1/search/photo
curl -s -H "Authorization: Bearer $TOKEN" -F "image=@phone.jpg" "$BASE?nearCity=Pune&size=5"
```

The exact percentages depend on the confidences the model returns. With category 0.93 and all attributes matching, expect about 97%.

## 2. Test cases

| # | Case | Steps | Expected |
|---|---|---|---|
| 1 | Order (AC1, AC3) | Search, then read every page | `match.percent` never increases, across pages too |
| 2 | Card content (AC2, AC5) | Inspect an item | `listingId`, `title`, `price`, `city`, `photo`, `match.percent`, `match.label` |
| 3 | Labels (AC4) | Compare items | 85 and above `BEST_MATCH`; 60 to 84 `GOOD_MATCH`; below 60 `PARTIAL_MATCH` |
| 4 | 60% line | Search with the sofa also listed | No item under 60% while any item reaches it |
| 5 | Nothing close | Photo of an item with listings only in other categories | All `PARTIAL_MATCH`; `advisory.code = NO_HIGH_MATCHES`, "No close matches found. Showing similar categories"; `warnings` has `WARNING_LOW_CONFIDENCE` |
| 6 | Nothing at all | Photo of an item nothing resembles | No items; `NO_RESULTS_FOUND`; no `WARNING_LOW_CONFIDENCE` |
| 7 | Low confidence | Photo taken at an odd angle, so the best item is under 70% | `warnings` has `WARNING_LOW_CONFIDENCE` |
| 8 | Same score | List two identical items at different times | Equal percentages; nearer or better ranked first, then the newer one; same order on every call |
| 9 | Paid plan | Give a different-brand listing a paid plan tier and reindex | It never moves above a listing with a higher percentage |
| 10 | Strict hit after widening | List only 1 exact item and many sibling items | The exact item is first and keeps `BEST_MATCH` although `relaxation.level` is 2 or more |
| 11 | Broad hit | Same data | No item found only at level 2 or more is `BEST_MATCH` |
| 12 | 50 cap | Publish more than 50 matching phones | `totalItems` is 50 |
| 13 | Cached paging | Search; publish a new matching phone; `GET $BASE/{searchId}?nearCity=Pune` within 5 minutes | The new phone is not there; no new `valuex-ai` log line |
| 14 | Sold while paging | Mark a listed item sold; read its page again | It is gone; the page is one shorter; `totalItems` unchanged |
| 15 | Cache expiry | Wait over 5 minutes (or delete the `photosearch:result:*` keys); `GET` again | Ranked again: the new phone appears and the sold one is not counted |
| 16 | Cache key | `redis-cli --scan --pattern 'photosearch:result:*'` after searches from two cities | One key per search, chip version and place; no city name in the key |
| 17 | Chip edit | `PUT $BASE/{searchId}/chips` with another colour | New order and percentages; that colour scores highest |
| 18 | Buyer's category | `PUT` with an L2 `categoryCode` | Listings in that L2 count fully for the category |
| 19 | Category removed | `PUT` with `{"removeChipIds":["c1"]}` | Scored on attributes only; nothing is `BEST_MATCH` |
| 20 | Keyword search unchanged | `GET /api/v1/search/listings?q=phone` | No `match` field |
| 21 | Settings | Set `PHOTO_MIN_MATCH_PERCENT` to 75 in `platform_settings`, wait 60 s, search | Only items of 75 and above (or all partial). Set it back to 60 |
| 22 | Redis unreadable | Overwrite a result key with `redis-cli SET <key> broken`, then `GET` the search | 200, ranked again; a warning in the log |

## 3. Automated tests

```bash
# Docker needed for the integration and Redis tests
mvn clean verify
mvn test -Dtest='Photo*Test,RedisPhotoResultCacheTest*,DiscoverySettingTest,OpenSearchQueryBuilderTest'
```

## 4. Open before release

- A labelled set of query photos to check ranking quality and tune `PHOTO_MATCH_WEIGHT_CATEGORY` and the 60% line (O2). With the default weight, a listing in the right category with every attribute different still scores about 68%.
- p95 under 800 ms for paging and chip edits is not yet measured.

## Mobile app (added 2026-12-04)

Setup as in the US-039 guide, mobile section.

| # | Case | Steps | Expected |
|---|---|---|---|
| M1 | Badge | Search with a photo of a published item | Each card shows "NN% match"; the best ones also "Best match" with a tick; same order as the API |
| M2 | Partial | A photo with no close listing | "Partial match" on the cards and "No close matches found. Showing similar categories" |
| M3 | Low confidence | An ambiguous photo | "Results have a low match. Refine your search" |
| M4 | Nothing found | A photo of something not listed | "No similar items found" with Take another photo, Browse categories, Search with words |
| M5 | Paging | Scroll a search with more than 20 results | More cards load; no repeats |
| M6 | Details | Tap a card; save it with the heart; go back | The listing opens; results are still there |
| M7 | Keyword search | Search by words | No match badge |

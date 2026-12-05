# US-041 Manual Testing Guide - Search Refinement with Filters (backend)

**Scope of this guide:** `valuex-backend`. The mobile photo search screens and filter sheet are not built yet, so every case is run over the API. `valuex-ai` is unchanged. There is no migration.

## 1. Prerequisites and setup

As in the [US-039 guide](US-039-Testing-Guide.md), sections 1 and 2, including the photo search entitlement stub. Publish at least:

- 6 phones of the photo's brand and colour, at different prices, one of them `NEW`, in Pune,
- 2 phones of another colour, cheaper than the rest, one of them in another city of Maharashtra,
- 1 sofa.

```bash
BASE=http://localhost:8080/api/v1/search/photo
curl -s -H "Authorization: Bearer $TOKEN" -F "image=@phone.jpg" "$BASE?nearCity=Pune&nearState=Maharashtra"
ID=<searchId from the answer>
```

**Seller ratings:** no seller has a rating yet, so `sellerRatingMin` returns nothing on real data. To test it, write a rating into the index documents of two listings (replace the alias if yours differs; a reindex removes it again):

```bash
curl -s -X POST "http://localhost:9200/listings-write/_update/<listingId>?refresh=true" \
  -H "Content-Type: application/json" -d '{"doc":{"sellerRating":4.5}}'
```

## 2. Test cases

All `GET` calls are `curl -s -H "Authorization: Bearer $TOKEN" "$BASE/$ID?..."`.

| # | Case | Steps | Expected |
|---|---|---|---|
| 1 | Price (AC1) | `priceMin=500&priceMax=1500` | Only listings in the range |
| 2 | Condition (AC1) | `condition=NEW&condition=LIKE_NEW` | Only those conditions |
| 3 | Place (AC1) | `city=Pune`; then `state=Maharashtra` | Only listings of that place |
| 4 | Seller rating (AC1) | `sellerRatingMin=4` after rating two listings 4.5 and 3.0 | Only the 4.5 listing; unrated sellers are left out |
| 5 | No new photo (AC2) | Run cases 1 to 4, then check the `valuex-ai` log and `photo_search_usage` | No new Vision call; used count unchanged |
| 6 | Match order kept (AC3) | Any filter, read all pages | `match.percent` never increases |
| 7 | 60% line | Filter so that only the sofa-like listings remain | Items are `PARTIAL_MATCH` with `advisory NO_HIGH_MATCHES` |
| 8 | Filters remove everything | `priceMax=1` | No items; `NO_RESULTS_WITH_FILTERS`, "No items match your filters. Try adjusting" |
| 9 | Nothing even without filters | Photo of something not listed, then `priceMax=1` | `NO_RESULTS_FOUND` |
| 10 | Conflicting price | `priceMin=900&priceMax=100` | 400 `ERROR_INVALID_PRICE_RANGE` |
| 11 | Bad price | `priceMin=-1`; `priceMin=1.234` | 400 `ERROR_INVALID_PRICE_RANGE` |
| 12 | Bad values | `sellerRatingMin=4.2`, `sellerRatingMin=6`, `condition=BROKEN`, `state=Atlantis`, `sort=CHEAPEST`, `priceMin=abc` | 400 `ERROR_INVALID_FILTERS` |
| 13 | Facets | First page of a search whose category chip is strong | `facets` lists the category's filters with counts; absent on page 1 |
| 14 | Facet filter | `facet=color:<code from facets>` with a colour other than the photo's | Only that colour; percentages stay high (the colour chip is set aside) |
| 15 | Facet refused | A facet with an unknown key or option; a facet on a search whose category chip is weak or removed; `facet` on the `POST` | 400 `ERROR_INVALID_FILTERS`; a refused `POST` uses no quota |
| 16 | Price sort | `sort=PRICE_ASC` | Cheapest first; same set of listings as without the sort |
| 17 | Nearest | `sort=NEAREST&nearCity=Pune&nearState=Maharashtra`; then without `nearCity` | Pune first, then Maharashtra, then the rest; without a city 400 |
| 18 | Top rated | `sort=RATING_DESC` | Rated listings first, unrated last |
| 19 | Chip edit with filters | `PUT $BASE/$ID/chips?priceMax=1500` with another colour | New ranking, still within the price |
| 20 | Cache | Same `GET` twice; same filters with the parameters in another order | One Redis key `photosearch:result:*`; no city or price in the key |
| 21 | Keyword search rating | `GET /api/v1/search/listings?sellerRatingMin=4` | Only rated listings of 4 and above |
| 22 | Quota (new) | `GET $BASE/quota` before and after a new search | `limit`, `remainingToday` (null when unlimited), `status`; calling it never lowers the count |
| 23 | Quota refusals | `GET $BASE/quota` without a token; as a suspended user | 401; 403 `ACCOUNT_NOT_ACTIVE` |
| 24 | Foreign or expired search | Filters on another buyer's `searchId`; on an expired one | 404 `ERROR_PHOTO_SEARCH_NOT_FOUND`; 410 `ERROR_PHOTO_SEARCH_EXPIRED` |
| 25 | Privacy | Read the backend log after case 3 | No city, state or price appears |

## 3. Automated tests

```bash
# Docker needed. On a machine whose time zone is reported as Asia/Calcutta, set first:
#   JAVA_TOOL_OPTIONS="-Duser.timezone=Asia/Kolkata"
mvn clean verify
mvn test -Dtest='Photo*Test,Search*Test,OpenSearchQueryBuilderTest,RedisPhotoResultCacheTest'
```

## 4. Open before release

- The Sprint 12 entitlement is not built: without the development stub every buyer gets `ERROR_PREMIUM_REQUIRED`.
- No ratings feature exists, so the rating filter and "Top Rated" have no real data.
- p95 under 800 ms for a filter change (cache miss) and under 150 ms (cache hit) is not yet measured.
- The labelled evaluation set (O2) is still needed.

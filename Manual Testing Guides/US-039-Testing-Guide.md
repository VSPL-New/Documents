# US-039 Manual Testing Guide - Photo-Based Search (backend and AI service)

**Scope of this guide:** `valuex-ai` and `valuex-backend` over the API (sections 1 onwards), and the mobile screens (last section).

**Not covered by US-039:** match percentage, labels and the 60% line (added by US-040, see [its guide](US-040-Testing-Guide.md)); price, place, condition and rating filters and sorting (US-041).

## 1. Prerequisites

- PostgreSQL, Redis and OpenSearch running; backend on `:8080`, `valuex-ai` on `:8000`.
- Published goods listings in the search index, at least 6 phones with a mix of brands or colours, 1 sofa and 1 property listing.
- A vision model API key.
- Two `ACTIVE` buyer accounts and their access tokens (`$TOKEN`, `$OTHER`).

## 2. Setup

1. `valuex-ai`: `pip install -r requirements.txt` (adds `python-multipart`). Copy the `ai.photo_search` block from `config/ai.example.yaml` into `config/ai.yaml` and set the real model ids.
2. Backend environment:

| Variable | Value |
|---|---|
| `VALUEX_AI_ENABLED` | `true` |
| `AI_GATEWAY_BASE_URL`, `AI_GATEWAY_API_KEY` | the AI service and its internal key |
| `PHOTO_SEARCH_ENTITLEMENT_STUB` | `true` (development only; every buyer may search without limit) |

3. Start the backend. Flyway applies `V58__photo_search.sql`.

```bash
BASE=http://localhost:8080/api/v1/search/photo
curl -s -H "Authorization: Bearer $TOKEN" -F "image=@phone.jpg" "$BASE?nearCity=Pune"
```

## 3. Test cases

| # | Case | Steps | Expected |
|---|---|---|---|
| 1 | Premium required (default) | Restart without the stub; upload a photo | 403 `ERROR_PREMIUM_REQUIRED`; no call reaches `valuex-ai` |
| 2 | Stub refused in production | Start with the `prod` profile and the stub on | Application fails to start |
| 3 | Clear phone photo (AC1-AC2) | Upload a sharp photo of a phone | 200; `interpretedAs.category` is the phone category; chips for brand, colour and so on; live phones listed, each with `match` (US-040) |
| 4 | HEIC and PNG | Upload one of each | 200 |
| 5 | Wrong type | Upload a GIF renamed to `.jpg`; then send no `image` part | 400 `ERROR_INVALID_IMAGE` |
| 6 | Too large | Upload an 11 MB file | 413 `ERROR_IMAGE_TOO_LARGE` |
| 7 | Too small | Upload a 400 x 400 photo | 422 `ERROR_IMAGE_UNCLEAR`; today's count in `photo_search_usage` does not grow |
| 8 | Blurry or dark | Upload an unrecognisable photo | 422 `ERROR_IMAGE_UNCLEAR`; not counted |
| 9 | Several items | Photo of a phone beside a laptop | 200; `warnings` has `MULTIPLE_ITEMS` |
| 10 | Screenshot | Screenshot of a listing | 200; `warnings` has `SCREENSHOT` |
| 11 | Prohibited item | Photo of an item on the prohibited list (use a safe printed picture, for example of alcohol bottles) | 422 `ERROR_INAPPROPRIATE_IMAGE`; **is** counted |
| 12 | Nothing similar | Photo of an item no listing resembles | 200; `advisory.code = NO_RESULTS_FOUND` |
| 13 | Property | Photo of a house or flat | 200; no items; advisory message "Property search is by text" |
| 14 | Similar items | Photo of an item whose exact category has no listings but a sibling category has | `relaxation.level` 2 or more, message "Showing similar items"; since US-040 these are often partial matches with `NO_HIGH_MATCHES` |
| 15 | Own and sold listings | Search for an item you sell yourself, and one just sold | Neither is listed |
| 16 | Paging | `GET $BASE/{searchId}?page=1&size=5` | Next page; no `quota`; no new `valuex-ai` log line |
| 17 | Edit chips | `PUT $BASE/{searchId}/chips` with `{"removeChipIds":["c2"]}`, then `{"attributes":[{"key":"color","valueCode":"<code>"}]}` | New results; edited chip has `source = USER`; no new Vision call |
| 18 | Bad chip | `PUT` with an unknown chip id, a Real Estate `categoryCode`, or an unknown option | 400 `ERROR_INVALID_FILTERS` |
| 19 | Category change | `PUT` with a `categoryCode` of an unrelated L3 category | Attributes that do not fit are gone; `warnings` has `CHIPS_DROPPED` |
| 20 | Another buyer | `GET $BASE/{searchId}` with `$OTHER` | 404 `ERROR_PHOTO_SEARCH_NOT_FOUND` |
| 21 | Expired | `UPDATE photo_search_sessions SET expires_at = now() - interval '1 minute';` then `GET` | 410 `ERROR_PHOTO_SEARCH_EXPIRED` |
| 22 | Burst limit | 7 uploads within a minute | 429 `RATE_LIMIT_EXCEEDED` |
| 23 | Daily cap | Set `PHOTO_UNLIMITED_DAILY_CAP` to 2 in `platform_settings`, wait 60 s, search 3 times | Third is 429 `ERROR_DAILY_LIMIT_REACHED`. Set it back to 0 |
| 24 | AI service down | Stop `valuex-ai`; upload | 503 `ERROR_PHOTO_SEARCH_UNAVAILABLE`; not counted; keyword search still works |
| 25 | OpenSearch down | Stop OpenSearch; upload | 503 `ERROR_SEARCH_UNAVAILABLE`; not counted |
| 26 | Suspended account | Suspend the buyer; upload | Refused with the account error |
| 27 | Photo not kept | After several uploads, check the Tomcat temp folder, object storage, the database and both logs | No photo, no file name, no chip text in logs; `photo_search_sessions` holds text only |

Subscription expiry (`ERROR_SUBSCRIPTION_EXPIRED`) and plan daily limits cannot be tested manually until Sprint 12 provides the entitlement; the automated tests cover the mapping.

## 4. Latency check (AC3, pending)

With the real model and a seeded index, time at least 30 new searches and 30 chip edits. Targets: p95 under 4 s for a new photo, p95 under 800 ms for edits and paging. Record the figures here.

| Measure | p95 | Date |
|---|---|---|
| New photo | not yet measured | |
| Chip edit / paging | not yet measured | |

## 5. Automated tests

```bash
# valuex-ai
pytest --cov=app

# valuex-backend (Docker needed for the integration test)
mvn clean verify
mvn test -Dtest='PhotoSearch*Test,AiPhotoGatewayClientTest'
```

## Mobile app (added 2026-12-04)

Run the app against the local backend with `PHOTO_SEARCH_ENTITLEMENT_STUB=true`, signed in as an active user:

```bash
flutter run --dart-define-from-file=config/dev_android.json
```

| # | Case | Steps | Expected |
|---|---|---|---|
| M1 | Entry points | Tap the camera on Home; then the camera in the Search field | "AI Photo Search" opens both times; a signed-out user is sent to sign in |
| M2 | Camera | Use Camera, take a photo, Retake, then Use photo | Preview each time; upload progress, then "Looking at your photo…", then results with chips |
| M3 | Gallery | Choose from Gallery | Same flow |
| M4 | Cancel | Cancel while uploading or analysing | Back to the preview; no results appear later |
| M5 | Permission | Deny the camera, then deny it permanently | "Allow camera access" with Open settings and Choose from Gallery |
| M6 | Small photo | Pick a picture under 480 px | "Image quality too low", with no request in the backend log |
| M7 | Quota | With the stub off, or a limited plan | Paywall with the message; "Upgrade to Premium" opens the placeholder; Maybe later returns |
| M8 | Chips | Tap the category chip and pick another; tap an attribute chip; remove a chip | New results each time; used count unchanged |
| M9 | Errors | Stop `valuex-ai`; then stop OpenSearch; then switch the phone offline | Unavailable screen with Search with words and Try again; offline message with Try again |
| M10 | Expired | Leave results open past the session time, then edit a chip | "This search has expired. Take the photo again." |
| M11 | Nothing kept | After a search, look at the app cache folder | No copy of the photo |
| M12 | Language and text size | Hindi, text at 200%, TalkBack or VoiceOver | Nothing overlaps; chips and match percentages are read out |

Automated: `flutter test --dart-define=SKIP_PIXEL_CONTRAST=true test/features/photo_search`.

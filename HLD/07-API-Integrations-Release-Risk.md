# ValueX High Level Design (HLD)

# Part 7 – API Catalog, External Integrations, Release Architecture, Rollout Strategy & Risk Analysis

> **Revision 1.1 (2026-12-06), reconciled with the built API (backend through V59).** Sections 3 to 19 list the endpoints as built; endpoints that do not exist are marked **Planned** or **Not built**, and the first design's paths that changed are noted where they changed (for example `/auth/token/refresh` is `/auth/refresh`, `POST /payments/initiate` is `POST /checkouts`, `/ws/chat` and `/ws/notifications` are channels of `/ws/v1`). Integrations (sections 20 to 27) reflect what is built: MSG91 OTP Widget, Google Sign-In, Shiprocket, LiveKit, Firebase Cloud Messaging, the Vision AI service. **The payment gateway and escrow providers are not decided.** Observability integrations (PostHog, Firebase Crashlytics and Performance, OpenTelemetry/AWS, Langfuse, k6) and the Support Console API group are in Part 8.
>
> Earlier note (2026-10-25): the catalog gained the category APIs (`/categories/children`, `/categories/search`, `/categories/{code}/listing-schema`, `PUT /listings/{id}/category`) and, with US-122, delivery options and Shiprocket webhooks. New risks: taxonomy maintenance (Admin and import), Shiprocket account limits and eligibility rules, and OpenSearch operations. pgvector photo search is deferred.

**Document Version:** 1.1
**Product:** ValueX
**API Style:** REST + WebSocket (`/ws/v1`) + webhooks
**Backend:** Spring Boot 4.2
**AI Services:** Python FastAPI (internal only)

---

# 1. API Architecture Overview

ValueX follows:

```text
REST APIs
+
WebSocket APIs
+
Webhook APIs
```

---

## REST APIs

Used for:

* Authentication
* Listings
* Search
* Orders
* Payments
* Escrow
* Shipping
* Returns
* Disputes
* Support

---

## WebSockets

Used for:

* Chat
* Notifications
* Call Signaling
* Video Signaling

---

## Webhooks

Used for:

* Payment Gateway Events
* Logistics Events
* Notification Provider Events

---

# 2. API Versioning Strategy

## Base URL

```http
/api/v1
```

Examples:

```http
/api/v1/auth/login
/api/v1/listings
/api/v1/orders
```

---

## Future Versioning

```http
/api/v2
```

No breaking changes allowed within version.

---

# 3. Authentication APIs

Built (Sprint 1). Mobile OTP is sent and verified by the MSG91 OTP Widget in the app; the backend endpoints below receive the widget's access token.

## Registration

```http
POST /api/v1/auth/register/initiate
POST /api/v1/auth/register/verify-mobile
POST /api/v1/auth/register/complete
POST /api/v1/auth/register/skip-aadhaar
POST /api/v1/auth/email/send-otp
POST /api/v1/auth/email/verify-otp
```

`register/complete` replaces the first design's profile step (it takes avatar, display name, optional gender, verified email and terms; no address or date of birth).

---

## Aadhaar Verification

```http
POST /api/v1/auth/aadhaar/initiate
POST /api/v1/auth/aadhaar/verify
```

---

## Mobile OTP Login (returning users)

```http
POST /api/v1/auth/login/initiate
POST /api/v1/auth/login/verify-mobile
```

The first design's single `POST /auth/login` is two steps.

---

## Google Sign-In

```http
POST /api/v1/auth/social/google
POST /api/v1/auth/social/google/initiate-mobile
POST /api/v1/auth/social/google/verify-mobile
```

Purpose:

```text
Accept the Google ID token from the client.
Validate it server-side.
Return a JWT, or run the mobile verification steps for a new user.
```

---

## Apple Sign-In

```http
POST /api/v1/auth/social/apple
```

**Not built.** Planned with the iOS release (App Store guideline 4.8 requires it alongside Google Sign-In).

---

## Session and Account Security

```http
POST /api/v1/auth/refresh
POST /api/v1/auth/logout
GET  /api/v1/users/me/account-security
GET  /api/v1/users/me/sessions
POST /api/v1/users/me/sessions/revoke-others
POST /api/v1/users/me/email/change/initiate     POST /api/v1/users/me/email/change/verify
POST /api/v1/users/me/mobile/change/initiate    POST /api/v1/users/me/mobile/change/verify
```

`/auth/refresh` replaces `/auth/token/refresh`. `GET /api/v1/auth/me` is not built; the current user is `GET /api/v1/users/me`.

---

# 4. User APIs

## Profile

```http
GET   /api/v1/users/me
PATCH /api/v1/users/me
PUT   /api/v1/users/me/avatar
GET   /api/v1/avatars
GET   /api/v1/users/me/menu-summary
```

`GET /users/me` returns no city, state, address, pincode or date of birth; `PATCH /users/me` accepts only `displayName`; the profile picture is one of a fixed list of avatars. `menu-summary` returns the profile summary and the badge counts for the Profile hub.

---

## Addresses

```http
GET    /api/v1/users/me/addresses
POST   /api/v1/users/me/addresses
PUT    /api/v1/users/me/addresses/{id}
PUT    /api/v1/users/me/addresses/{id}/default
DELETE /api/v1/users/me/addresses/{id}
POST   /api/v1/addresses/verify
```

All built (US-004, US-020, US-108, US-113). `GET` (JWT) returns the saved addresses, default first: `{ id, label (nullable), address, landmark (nullable), city, state, pincode, verified, defaultAddress }`. Address verification runs behind a provider port with an `offline` provider (outcome `ACCEPTED_UNVERIFIED`) and an optional Google place check; it is used from checkout, listing and My Addresses, not from Home or Sign Up.

---

## Saved Items

Built as `saved-listings` (section 6, "Listing Details, Saved Items and Home"). The first design's `/users/me/saved-items` paths are not used.

---

## Payout Methods (Planned, US-072 and US-133)

```http
GET  /api/v1/users/me/payout-methods
POST /api/v1/users/me/payout-methods
```

Not built; the bank and UPI verification provider is not chosen.

---

# 5. Listing APIs

All built (Sprint 2, Sprint 3).

## Create and Edit

```http
POST   /api/v1/listings
GET    /api/v1/listings/mine
GET    /api/v1/listings/{listingId}
PATCH  /api/v1/listings/{listingId}
DELETE /api/v1/listings/{listingId}
POST   /api/v1/listings/{listingId}/images
DELETE /api/v1/listings/{listingId}/images/{imageId}
PUT    /api/v1/listings/{listingId}/category
```

`POST /listings` is not Aadhaar-gated; the seller is asked to verify Aadhaar at submit. `GET /listings/mine` replaces `GET /seller/listings`.

---

## AI Suggestions

```http
POST  /api/v1/listings/{listingId}/ai-suggestions
GET   /api/v1/listings/{listingId}/ai-suggestions
PATCH /api/v1/listings/{listingId}/ai-suggestions/{suggestionId}/feedback
```

---

## Plan, Checks, Submit

```http
POST /api/v1/listings/{listingId}/plan-selection
POST /api/v1/listings/{listingId}/restricted-check
POST /api/v1/listings/{listingId}/restricted-check/{checkId}/appeal
POST /api/v1/listings/{listingId}/restricted-check/{checkId}/compliance-acceptance
POST /api/v1/listings/{listingId}/submit
POST /api/v1/listings/{listingId}/trust-safety-review
POST /api/v1/listings/{listingId}/trust-safety-review/appeal
POST /api/v1/listings/{listingId}/close
```

`submit` requires Aadhaar verification (`403 AADHAAR_VERIFICATION_REQUIRED` otherwise) and at least one photo, and runs the restricted-item check and the Trust & Safety review; the first design's `POST /listings/{id}/publish` is not a client endpoint (publication follows the review and the plan payment).

---

## Public Listing and Seller

```http
GET /api/v1/listings/{listingId}/public
GET /api/v1/sellers/{sellerId}/listings
GET /api/v1/sellers/{sellerId}/reviews
```

---


# 6. Search APIs

## Keyword Search

```http
GET /api/v1/search/listings
```

Parameters:

```text
query
category (L1, L2 or L3 code)
transactionIntent (required for Real Estate)
attribute facets (from the category's profile)
priceMin
priceMax
city, state (filters)
nearCity, nearState (ranking only, never stored or logged)
condition
sort, page, size
source (optional: TYPED or VOICE; metrics only, defaults to TYPED)
```

For US-129, the mobile app sends `source=VOICE` only on the first-page request initiated by a spoken query. Missing
or blank source is treated as typed; unsupported non-blank values return the existing `ERROR_INVALID_FILTERS`
envelope. The value is not persisted, logged or used for matching/ranking. Backend request and empty-result counters
carry a `source` metric tag; latency remains untagged.

---

## Categories

```http
GET /api/v1/categories/children?parentCode=&scope=POPULAR|OTHERS|ALL
GET /api/v1/categories/search?q=
GET /api/v1/categories/{code}/listing-schema
```

`GET /api/v1/search/categories` is not built: the category endpoints above serve category browsing and search (Sprint 3 LLD).

---

## Saved Searches

```http
POST   /api/v1/search/saved
GET    /api/v1/search/saved
PATCH  /api/v1/search/saved/{id}
DELETE /api/v1/search/saved/{id}
```

For US-066: `POST` takes `{ name?, criteria }` (`query`, `category`, `transactionIntent`, `facet[]`, `priceMin`, `priceMax`,
`condition[]`, `city`, `state`; the sort, `nearCity`/`nearState` and `source` are never stored) and answers 201, or 200
with the existing search when the same criteria were already saved. `ERROR_MAX_SAVED_SEARCHES` is HTTP 409 and
`ERROR_INVALID_CRITERIA` is 400. `GET` returns each search with `valid` and `invalidMessage` (worked out when read), and
the category `categoryName`, `categoryLevel` and `realEstate` so the app can rebuild the results page. `PATCH` changes
`alertsEnabled` and/or `name`; `DELETE` answers 204; another user's id is a 404. Writes share `RATE_LIMIT_SAVE_PER_MIN`.
The daily digest is an in-app notification `SAVED_SEARCH_MATCHES` with the deep link `/search/saved?id={uuid}` (the Sprint 3
LLD, F.11).

## Listing Details, Saved Items and Home

```http
GET    /api/v1/listings/{listingId}/public
GET    /api/v1/sellers/{sellerId}/listings
GET    /api/v1/sellers/{sellerId}/reviews
PUT    /api/v1/saved-listings/{listingId}
DELETE /api/v1/saved-listings/{listingId}
GET    /api/v1/saved-listings
POST   /api/v1/listings/{listingId}/close
GET    /api/v1/home/featured
GET    /api/v1/home/promos
```

Admin-managed discovery settings: `GET` and `PUT /api/v1/admin/settings/discovery` (with US-116).

---

## Photo Search

Built (US-039, US-040, US-041; Sprint 13 LLD).

```http
POST /api/v1/search/photo            (multipart: the photo, optional filters; sort)
GET  /api/v1/search/photo/{searchId} (resume a search: stored interpretation, chips, results)
PUT  /api/v1/search/photo/{searchId}/chips   (edit the interpretation chips; no Vision call, no quota)
GET  /api/v1/search/photo/quota      (remaining searches today)
```

Premium feature. The request is orchestrated by Spring Boot: account-state check, server-side entitlement, quota and rate limit, then the **buyer's photo is held in memory** (it is never uploaded as media or stored) and sent to valuex-ai, which returns category candidates and attributes. A query builder runs OpenSearch queries from strict to loose until enough live results are found, listing eligibility is re-checked in PostgreSQL, and the ranked response is assembled with the interpretation chips and the quota. The search interpretation (not the image) is stored for resume, paging and chip edits, and cleaned by a job. No embeddings or pgvector in MVP. Filters and sort: price, city and state, condition, seller rating, and `sort` (four sort chips on the results screen); no distance ranking.

`GET /search/photo/{searchId}` is a synchronous read of the stored search (the first design described it as asynchronous polling; the search completes inside the `POST`).

Illustrative result item (the built contract is in the Sprint 13 LLD, C):

```json
{
	"listingId": "uuid",
	"title": "Apple iPhone 14 128GB",
	"price": 42000,
	"condition": "GOOD",
	"location": "Pune",
	"matchLabel": "Best Match",
	"image": {
		"thumbnail": "https://media.valuex.com/...",
		"card": "https://media.valuex.com/..."
	}
}
```

Raw similarity or cosine scores are not shown to users; match bands are labels.

---

# 7. Negotiation APIs

Built (Sprint 4).

```http
POST   /api/v1/listings/{listingId}/offers
POST   /api/v1/listings/{listingId}/buy-now
GET    /api/v1/listings/{listingId}/price-agreement
POST   /api/v1/offers/{offerId}/accept
POST   /api/v1/offers/{offerId}/reject
POST   /api/v1/offers/{offerId}/counter
GET    /api/v1/negotiations
GET    /api/v1/negotiations/{negotiationId}
POST   /api/v1/negotiations/{negotiationId}/cancel
GET    /api/v1/offers/received
GET    /api/v1/offers/received/summary
POST   /api/v1/price-agreements/status
DELETE /api/v1/price-agreements/{agreementId}
```

---

# 8. Cart and Checkout APIs

Built (Sprint 5).

```http
GET    /api/v1/cart
GET    /api/v1/cart/summary
POST   /api/v1/cart/items
DELETE /api/v1/cart/items/{itemId}
GET    /api/v1/cart/items/{itemId}/delivery-options
PUT    /api/v1/cart/items/{itemId}/delivery
POST   /api/v1/checkouts
GET    /api/v1/checkouts/{checkoutId}
POST   /api/v1/checkouts/{checkoutId}/payment
POST   /api/v1/checkouts/{checkoutId}/confirm
POST   /api/v1/checkouts/{checkoutId}/cancel
```

`POST /cart/checkout` of the first design is `POST /checkouts`. Delivery options list the couriers from Shiprocket serviceability (cheapest first, with Cheapest and Fastest marked) with the Admin markup added; the server re-quotes at checkout and compares the buyer's expected shipping cost.

---

# 9. Order APIs

Built (Sprint 5 and 6). Orders are created by the checkout, one per cart item; there is no `POST /orders` for clients.

## Get Orders

```http
GET /api/v1/orders?role=BUYER|SELLER&filter=ACTIVE|COMPLETED|CANCELLED|RETURNED&page=0&size=20
```

History window 2 years; page size limit is an Admin setting (`ORDER_PAGE_SIZE`).

---

## Get Order and Tracking

```http
GET /api/v1/orders/{orderId}
GET /api/v1/orders/{orderId}/tracking
```

---

## Cancel Order (Planned, Sprint 7)

```http
POST /api/v1/orders/{id}/cancel
```

---

## Buyer Receipt and Confirmation (US-030, US-031)

```http
GET    /api/v1/orders/{orderId}/receipt
POST   /api/v1/orders/{orderId}/receipt/proofs
DELETE /api/v1/orders/{orderId}/receipt/proofs/{proofId}
POST   /api/v1/orders/{orderId}/confirm-receipt
```

The buyer confirms within a window (`confirm_by`) or the order is auto-confirmed by `OrderAutoConfirmJob`; the request is idempotent through a key.

---

## Reschedule a Failed Delivery (US-032)

The buyer of the order only, while the failed delivery can still be rescheduled (Sprint 6 LLD H.3 and H.9).

```http
GET  /api/v1/orders/{orderId}/delivery-reschedule
POST /api/v1/orders/{orderId}/delivery-reschedule   {date, slot, phone?, addressLine2?, landmark?}
```

The POST answers with the order's tracking and its new estimate. The refusals are:
- `ERROR_INVALID_RESCHEDULE_TIME` (422) for a date or slot that is not offered, or that the courier refused;
- `ERROR_LOGISTICS_UNAVAILABLE` (503) when the courier cannot be reached;
- `ERROR_MAX_ATTEMPTS_REACHED` (409) after the last attempt;
- `ERROR_ORDER_ACTION_NOT_ALLOWED` (409) when no reschedule is waiting.

---

## Seller Incoming Orders and Fulfilment (US-112, US-026, US-027)

All endpoints return only the caller's own orders and require an `ACTIVE` account.

```http
GET  /api/v1/seller/orders?bucket=NEW|PACKING|SCHEDULED|SHIPPED&page=0&size=20
GET  /api/v1/seller/orders/summary
POST /api/v1/seller/orders/{orderId}/start-packing
GET  /api/v1/seller/orders/{orderId}/packing
POST /api/v1/seller/orders/{orderId}/packing/proofs
DELETE /api/v1/seller/orders/{orderId}/packing/proofs/{proofId}
POST /api/v1/seller/orders/{orderId}/packing/complete
GET  /api/v1/seller/orders/{orderId}/pickup
GET  /api/v1/seller/orders/{orderId}/pickup/options
POST /api/v1/seller/orders/{orderId}/pickup
POST /api/v1/seller/orders/{orderId}/pickup/reschedule
POST /api/v1/seller/orders/{orderId}/mark-handed-over
```

* `GET /seller/orders` is paginated (`page`, `size`, `totalElements`, `totalPages` in `metadata`), ordered New, Packing, Scheduled, Shipped, newest first inside each bucket; `bucket` is optional and filters to one bucket.
* `GET /seller/orders/summary` returns the four counts and the total, used by the page header, the count tiles and the Profile badge.
* `POST /seller/orders/{orderId}/start-packing` moves the order from `SHIPPING_MODE_SELECTED` to `SELLER_PACKING_PENDING`; repeating it on an order that is already packing returns the same result.
* Each order carries an `actions` list decided by the server (`START_PACKING`, `REJECT`, `CONTINUE_PACKING`, `SCHEDULE_PICKUP`, `VIEW_SCHEDULE`, `VIEW_PICKUP_DETAILS`). Seller cancellation (US-059) is not built.
* Each order also carries `deliveryMode` (`DELIVERY` or `SELF_PICKUP`); self-pickup orders are listed like any other New order and the app marks them "Self Pickup by Buyer".
* Errors: `ERROR_ORDER_ACTION_NOT_ALLOWED` (409), `ERROR_ORDER_NOT_FOUND` (404).

---

# 10. Payment APIs

The payment gateway provider is **not decided**; these APIs are provider-neutral and run against a mock gateway in dev.

```http
POST /api/v1/checkouts                       (start; see section 8)
POST /api/v1/checkouts/{id}/payment          (first try and every retry)
POST /api/v1/checkouts/{id}/confirm          (all lines Pay at Pickup: nothing paid online)
GET  /api/v1/payments/{paymentId}
POST /api/v1/payments/{paymentId}/checkout-result     (the app reports the gateway checkout result)
POST /api/v1/webhooks/payment                (gateway webhook; signature check belongs to the adapter)
```

`POST /payments/initiate` and `POST /payments/{id}/retry` of the first design became `POST /checkouts` and `POST /checkouts/{id}/payment` (US-021). A payment belongs to a checkout and can pay for several orders. Retry attempts are limited (US-075). A reconciliation job settles payments whose webhook or result was lost.

---

# 11. Escrow APIs

**None are public.** Escrow is created, held and refunded by the order, payment and shipping flows through internal services and `EscrowProviderPort` (the `internal` ledger today; the third-party provider is not decided). The first design's `/escrow/create`, `/escrow/{id}/release` and `/escrow/{id}/refund` are not built and are not planned as client APIs. Release to the seller (US-024) is an internal step after delivery confirmation.

---

# 12. Shipping APIs

Shipping is driven by orders and the logistics partner (Shiprocket). Clients use the order endpoints in section 9 (tracking, pickup, reschedule); there are no `/shipments/*` client endpoints (the first design's `POST /shipments/{id}/pickup`, `GET /shipments/{id}/tracking` and `POST /shipments/{id}/reschedule` are not built).

```http
POST /api/v1/webhooks/logistics                          (partner events)
POST /api/v1/admin/shipments/{shipmentId}/report-lost    (admin)
POST /api/v1/admin/shipments/{shipmentId}/found          (admin)
```

Dev-only simulation endpoints exist under `/api/v1/dev/**` in the dev and test profiles.

---

# 13. Return APIs (Planned, Sprint 7)

```http
POST /api/v1/orders/{id}/returns
POST /api/v1/returns/{id}/approve
POST /api/v1/returns/{id}/reject
```

---

# 14. Dispute APIs (Planned, Sprint 8)

```http
POST /api/v1/disputes
POST /api/v1/disputes/{id}/evidence
POST /api/v1/disputes/{id}/appeal
```

---

# 15. Subscription APIs (Planned, Sprint 12; seller plans built)

Built:

```http
GET /api/v1/plans/seller
```

Planned: `GET /api/v1/plans` (all plans), `POST /api/v1/subscriptions`, `GET /api/v1/subscriptions/me`, buyer entitlement checks. Photo search currently reads the buyer plan from a development stub.

---

# 16. Notification APIs

Built (Sprint 2, US-077 and US-131).

```http
GET    /api/v1/notifications
PATCH  /api/v1/notifications/{notificationId}/read
PATCH  /api/v1/notifications/read-all
PUT    /api/v1/devices/push-token
DELETE /api/v1/devices/push-token
```

Planned: `GET` and `PATCH /api/v1/notification-preferences`.

---

# 17. Support APIs (Planned, Sprint 11)

```http
POST /api/v1/support/tickets
GET  /api/v1/support/tickets/{id}
POST /api/v1/support/tickets/{id}/messages
```

The Support Console APIs for staff (`/internal/support/v1/**`, Part 8 §14.8) are a separate group.

---

# 18. Admin APIs

Built:

```http
GET  /api/v1/admin/communications/threads
GET  /api/v1/admin/communications/threads/{threadId}/messages
GET  /api/v1/admin/communications/threads/{threadId}/calls
GET  /api/v1/admin/communications/calls/{callId}
GET  /api/v1/admin/communications/access-log
POST /api/v1/admin/communications/holds
DELETE /api/v1/admin/communications/holds/{targetType}/{targetId}
POST /api/v1/admin/shipments/{shipmentId}/report-lost
POST /api/v1/admin/shipments/{shipmentId}/found
GET  /actuator/**                                   (role ADMIN)
```

Service to service (not for clients): `POST /internal/v1/search/reindex`, `GET /internal/v1/taxonomy/snapshot`, `GET /internal/v1/taxonomy/categories/{code}/ai-fields`, `POST /internal/v1/media/read-access`.

Planned (Sprints 9 and 10):

```http
GET  /api/v1/admin/users
POST /api/v1/admin/users/{id}/suspend
POST /api/v1/admin/users/{id}/ban
GET  /api/v1/admin/listings/review
POST /api/v1/admin/listings/{id}/approve
POST /api/v1/admin/listings/{id}/reject
GET  /api/v1/admin/analytics
GET, PUT /api/v1/admin/settings/discovery
```

Support Console group (Part 8 §14.8): `/internal/support/v1/**`.

---


# 19. WebSocket APIs

## One connection

> **As built (Sprint 4 LLD, decision D1; US-130):** there is a single endpoint, `/ws/v1`, with typed events and a **single-use ticket** as the credential (`POST /api/v1/realtime/tickets`). The first design's `/ws/chat`, `/ws/notifications` and `/ws/video` are logical channels of this connection, not separate endpoints.

```text
/ws/v1
```

Events used by the realtime gateway (the payload contract is in the Sprint 4 LLD):

```text
chat.message.created   chat.delivered   chat.read   chat.typing   chat.thread.updated
negotiation.updated    negotiation.offer   agreement.updated
call.incoming          call.updated        (call signalling; media is on LiveKit)
order.updated          badge.updated       app.state   session.close
```

The server keeps a user's live sessions in `rt:presence:{userId}` and uses it to choose WebSocket or push delivery. Support presence context is a separate key (Part 8 §13). Voice and video media do not use this socket; they run on LiveKit.

---


# 20. External Integrations

## Aadhaar Verification

### Purpose

Identity verification (required before first buy/sell transaction).

### Integration Type

```text
REST API (plug-and-play port/adapter — provider selected via config)
```

### Flow

```text
User
 ↓
Backend (AadhaarVerificationPort)
 ↓
Aadhaar Provider (sandbox / AuthBridge / DigiLocker)
 ↓
Verification Result
```

---

## Google Sign-In

### Purpose

Optional convenience login for returning users.

### Integration Type

```text
OAuth 2.0 — ID Token validation (server-side only)
```

### Flow

```text
User taps "Continue with Google"
 ↓
Flutter google_sign_in → Google OAuth consent
 ↓
Client sends idToken to backend
 ↓
Backend validates idToken via Google token info API
 ↓
Backend issues ValueX JWT
```

### Key Config

```text
Client ID: Google OAuth 2.0 Client ID (per platform: Android, iOS, Web)
Server-side validation endpoint: https://oauth2.googleapis.com/tokeninfo
```

---

## Apple Sign-In

> **Not built** (no backend endpoint and no mobile package). The design below is the plan for the iOS release.

### Purpose

Optional convenience login for iOS users (mandatory alongside Google Sign-In per App Store guideline 4.8).

### Integration Type

```text
Sign in with Apple — Identity Token validation (server-side using Apple JWK)
```

### Flow

```text
User taps "Sign in with Apple"
 ↓
Flutter sign_in_with_apple → native Apple sheet (Face ID / Touch ID)
 ↓
Client sends identityToken to backend
 ↓
Backend validates identityToken using Apple's public JWK keys
 ↓
Backend issues ValueX JWT
```

### Key Config

```text
Service ID: Apple Sign-In Service ID
Key ID + Private Key: from Apple Developer portal
JWK endpoint: https://appleid.apple.com/auth/keys
Stable user identifier: sub claim (not email — email may be hidden)
```

---

# 21. Payment Gateway Integration

## Provider

**Not decided.** The product owner has not selected the payment gateway or the escrow account provider. The earlier candidates (Razorpay first, Cashfree later) are candidates only and nothing in the code or the shared telemetry names a vendor.

Built:

```text
Payment gateway port (adapter selected by PAYMENT_PROVIDER): mock adapter (dev, test) and UnconfiguredPaymentGateway (default when unset)
Escrow: EscrowProviderPort, ESCROW_PROVIDER=internal (the platform's own ledger)
```

---

## Uses

* Escrow payments for orders (built against the mock)
* Listing plan payments (built against the mock, US-117)
* Buyer subscriptions (Planned)

---

## Webhook

```http
POST /api/v1/webhooks/payment
```

Events are stored in `payment_gateway_events` for duplicate detection and reconciliation. The signature check and event mapping belong to the future adapter.

---

# 22. Logistics Integration

## Providers

```text
Shiprocket (built, the only partner)
Delhivery, Blue Dart: not planned for the MVP (couriers are reached through Shiprocket)
```

---

## Capabilities

* Serviceability and quotes
* Shipment booking and pickup scheduling
* Tracking (webhook and polling fallback)
* Failed-delivery (NDR) reschedule and return to origin
* Reverse pickup (Planned, Sprint 7)

---

## Webhook

```http
POST /api/v1/webhooks/logistics
```

> **Built (2026-11-28, US-122):** Shiprocket is behind `LogisticsPartnerPort` (`valuex.shipping.provider` = `stub`, `mock` or `shiprocket`). The webhook is public and checks the header `x-api-key` against `SHIPROCKET_WEBHOOK_TOKEN` in constant time (401 when wrong, body limit 64 KB); events are stored raw in `shipment_events` and applied by a job, with polling as the fallback. The Shiprocket account and sandbox exist but the integration had not been exercised against them when US-122 was built, so the `mock` courier and the `stub` quote are used until credentials are set. Details: Sprint 6 LLD C.14.

---


# 23. Communication Integration

## Voice

> **Update (2026-11-15, Sprint 4 LLD, decision D4):** Voice and video are **in-app (app-to-app) calls only**. There is no VoIP to phone numbers, no phone network, no SIP or PSTN bridging, no masked numbers and no Exotel or Twilio. The call media provider is **LiveKit** (chosen 2026-11-22; it replaces the earlier "not chosen" state, and Agora and Twilio Video are not used). Calls are built on it behind a provider port, with a mock for development and CI. Nothing is recorded or transcribed in the MVP (decisions D5 and D24): a call keeps only its call log; the consented text transcript planned on 2026-11-15 is deferred to a later release.

```text
LiveKit (in-app calls only; no telephony)
```

---

## Video

```text
LiveKit (in-app calls only)
```

---

## Features

* Call Logs
* Call Transcripts: deferred beyond the MVP (decision D24); no audio, video or text of a call is recorded or stored. The on-device speech-to-text design is kept in Sprint 4 LLD G.11.

---

# 24. WhatsApp Integration

**Planned, not built** (no code exists).

## Provider

```text
Meta WhatsApp Business API
```

---

## Uses

* Order Updates
* Payment Updates
* Critical Notifications

---

# 25. Email Integration

OTP and verification email go through **MSG91** (the same OTP widget as SMS, built). Other transactional email (notifications) goes through Amazon SES (US-149), with a `mock` adapter for the dev and test profiles:

```text
Amazon SES (built; live sending needs the verified domain and SES production access)
```

---

# 26. SMS Integration

## OTP (built)

```text
MSG91 OTP Widget (SMS and email); the backend verifies the access token
```

## Other SMS (notifications)

Only a `mock` adapter is built (for example the final-rejection SMS, which waits for provider template approval). Provider:

```text
MSG91 (expected) or AWS SNS: not decided for non-OTP SMS
```

## Push (built)

Firebase Cloud Messaging, section 16 and Part 5 §10.

---

# 27. AI Service Integration

## Listing AI (built)

```text
Generate metadata, category and price range through the backend: POST /api/v1/listings/{id}/ai-suggestions -> valuex-ai POST /ai/v1/listings/suggest
```

---

## Visual Search (built as Vision AI + OpenSearch)

```text
Buyer photo (multipart, in memory) -> backend -> valuex-ai POST /ai/v1/search/photo/analyze
Category candidates and attributes -> query builder -> OpenSearch -> eligibility recheck in PostgreSQL -> ranked results
```

Embedding generation, pgvector retrieval and re-ranking with embeddings are deferred, and with them `POST /internal/v1/visual-search`, `POST /internal/v1/embeddings/images` and `POST /internal/v1/visual-index/reindex`.

Clients never call AI services directly. valuex-ai calls the backend only through `/internal/v1/**` (taxonomy and media read access).

---

# 28. Media APIs

Media APIs expose media resources, not provider internals. Built (Sprint 2). The buyer's photo-search image does not use these APIs (it is sent to the search endpoint and never stored). valuex-ai obtains short-lived read access to listing photos through the internal `POST /internal/v1/media/read-access`.

```http
POST   /api/v1/media/uploads
POST   /api/v1/media/{mediaId}/complete
GET    /api/v1/media/{mediaId}
DELETE /api/v1/media/{mediaId}
POST   /api/v1/media/{mediaId}/access
```

Upload authorization response:

```json
{
	"mediaId": "uuid",
	"uploadUrl": "<short-lived-presigned-url>",
	"expiresAt": "2026-08-31T18:30:00Z"
}
```

Signed URLs are never persisted as canonical database values. Evidence and photo-search input access must be authorized before a short-lived access URL is issued.

---

## Fraud Detection

```text
Fraud Score
Restricted Item Detection
```

---

# 29. Release Architecture

## Release Types

### Major Release

```text
Quarterly
```

Examples:

```text
New Premium Plans
Photo Search
```

---

### Minor Release

```text
Monthly
```

Examples:

```text
Enhancements
Performance
```

---

### Patch Release

```text
Weekly
```

Examples:

```text
Bug Fixes
Security Fixes
```

---

# 30. MVP Release Plan

## MVP Scope

Based on Sprint 0–6.

Includes:

```text
Registration
Listings
Search
Negotiation
Cart
Payments
Escrow
Shipping
Tracking
```

**Status (2026-12-06):** the Sprint 0 to 6 backend and mobile stories are built apart from the items below, plus photo search (US-039 to US-041). Not yet built inside the MVP scope: payment release to the seller (US-024), the platform fee display and payout stories (US-025, US-072, US-133), a real payment gateway and escrow provider (not decided), the Shiprocket sandbox exercise, call enablement (needs LiveKit per environment), Apple Sign-In, and all deployment and infrastructure work. Deployment to Dev, Staging and Prod and the observability foundation are Sprint 6A, and the Google Play and App Store release (with account deletion and Sign in with Apple) is Sprint 6B; both run before the MVP release.

---

## Target Duration

```text
18 Weeks
```

---

# 31. Production Release Plan

## Phase 2

Sprints:

```text
7–10
```

Includes:

```text
Returns
Disputes
Ratings
Fraud Controls
Admin Tools
```

---

# 32. Premium Release Plan

## Phase 3

Sprints:

```text
11–15
```

Includes:

```text
Subscriptions
Photo Search
Localization
Compliance
```

---

# 33. Rollout Strategy

## Internal Testing

```text
Development Team
```

---

## Closed Beta

```text
100 Users
```

---

## Open Beta

```text
1000 Users
```

---

## Public Launch

```text
All Users
```

---

# 34. Feature Flag Strategy

## Controlled Rollout

Features:

```text
Photo Search
Video Calls
Premium Plans
```

Enabled gradually.

---

# 35. Risk Analysis

## Technical Risks

| Risk               | Impact | Mitigation         |
| ------------------ | ------ | ------------------ |
| Payment Failure    | High   | Retry, webhooks, reconciliation job, late-payment refunds (built against the mock) |
| Payment gateway and escrow provider not decided | High | Provider-neutral ports; decision needed before launch; integration, settlement and compliance work follows the choice |
| Search Scale       | High   | OpenSearch with outbox indexing and reconciliation |
| Fraud              | High   | Rate limits, rule-based checks, Trust & Safety review now; AI scoring in Sprint 9 |
| Video Storage Cost | Low    | Nothing is recorded or stored (decision D24); calls are on LiveKit, whose usage cost applies |
| AI Cost            | Medium | Model cascade with cheapest-first tiers, per-tier cost accounting, daily photo-search quota |
| Shiprocket account and sandbox not yet exercised | Medium | `mock` and `stub` providers until credentials are set; resumable booking; event store |
| Observability not yet built | Medium | Part 8 design and stories OBS-US-002 and OBS-US-003 (Sprint 6A) before production |
| Mobile TLS pinning and root detection not built | Medium | US-109 (Sprint 9) |

---

## Business Risks

| Risk          | Impact | Mitigation       |
| ------------- | ------ | ---------------- |
| Low Adoption  | High   | Marketing        |
| High Returns  | Medium | Seller Ratings   |
| Fraud Sellers | High   | Aadhaar + Escrow |
| Fake Buyers   | Medium | Velocity Checks  |

---

## Operational Risks

| Risk              | Impact | Mitigation         |
| ----------------- | ------ | ------------------ |
| Logistics Failure | High   | Multiple Providers |
| Aadhaar Downtime  | Medium | Retry Queue        |
| WhatsApp Outage   | Low    | SMS Fallback       |

---

# 36. Capacity Planning

## Year 1 Targets

### Users

```text
100,000+
```

---

### Listings

```text
1,000,000+
```

---

### Orders

```text
100,000+
```

---

### Images

```text
10 Million+
```

---

# 37. Future Architecture Evolution

## Phase 2

Extract:

```text
Notification Service
Search Service
```

---

## Phase 3

Extract:

```text
Payment Service
Shipping Service
```

---

## Phase 4

Full Event-Driven Microservices

```text
Kafka
```

---

# 38. HLD Completion Summary

Generated Documents:

```text
01-High-Level-Architecture.md
02-Backend-Architecture.md
03-Data-Architecture.md
04-AI-Architecture.md
05-Frontend-Architecture.md
06-Security-Deployment-DevOps.md
07-API-Integrations-Release-Risk.md
08-Observability-Supportability.md        (added 2026-12-06)
```

Revision 1.1 (2026-12-06) reconciled parts 01 to 07 with the built code and the Sprint LLDs and adopted the observability design as part 08.

---

# Final Architecture Summary

## Frontend

```text
Flutter (built)
React (web and admin: not started)
```

---

## Backend

```text
Spring Boot 4.2 modular monolith (Java 21, Maven)
```

---

## AI

```text
Python FastAPI (valuex-ai): listing AI and photo analysis built
```

---

## Storage

```text
PostgreSQL
Redis
OpenSearch
Amazon S3 + CloudFront
(pgvector deferred)
```

---

## Infrastructure

```text
Docker (built)
AWS ECS with Fargate and Terraform (Sprint 6A, not built)
GitHub Actions (CI built)
```

---

## Observability (Part 8)

```text
OpenTelemetry / ADOT
AWS CloudWatch, Application Signals, X-Ray, CloudTrail
PostHog
Firebase Crashlytics and Performance
Langfuse (selective)
Grafana k6
Support Console (React Admin)
```

(Prometheus, Grafana dashboards and the ELK stack of the first design are replaced.)

---

## External Providers

```text
MSG91 (OTP), Google Sign-In, Shiprocket, LiveKit, Firebase Cloud Messaging, Amazon S3 and CloudFront, Vision model providers
Payment gateway and escrow provider: not decided
```

---

# HLD Package Complete

This package provides the design baseline for:

1. Technical Story Decomposition
2. OpenAPI Specification Generation
3. Low-Level Design (LLD)
4. Database Migration Design
5. Sprint-wise Development
6. AI-assisted Code Generation
7. CI/CD Implementation
8. Observability implementation (OBS-US-001, OBS-US-002)

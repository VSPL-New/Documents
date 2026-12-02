# ValueX High Level Design (HLD)

# Part 7 – API Catalog, External Integrations, Release Architecture, Rollout Strategy & Risk Analysis

> **Update (2026-10-25, category taxonomy):** The catalog gains the category APIs (`/categories/children`, `/categories/search`, `/categories/{code}/listing-schema`, `PUT /listings/{id}/category`) and, with US-122, delivery options and Shiprocket webhooks. Shiprocket is a new external integration (serviceability, shipment creation, pickup, tracking) behind a partner-neutral interface. New risks: taxonomy maintenance (Admin and import), Shiprocket account limits and eligibility rules, and OpenSearch operations. pgvector photo search is deferred.

**Document Version:** 1.0
**Product:** ValueX
**API Style:** REST + WebSocket
**Backend:** Spring Boot
**AI Services:** Python FastAPI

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

## Mobile OTP Registration

```http
POST /api/v1/auth/register/initiate
POST /api/v1/auth/register/verify-mobile
POST /api/v1/auth/register/skip-aadhaar
```

---

## Aadhaar Verification

```http
POST /api/v1/auth/aadhaar/initiate
POST /api/v1/auth/aadhaar/verify
```

---

## Mobile OTP Login (returning users)

```http
POST /api/v1/auth/login
```

---

## Google Sign-In

```http
POST /api/v1/auth/social/google
```

Purpose:

```text
Accept Google ID token from client.
Validate server-side with Google.
Return JWT (or prompt mobile verify if new user).
```

---

## Apple Sign-In

```http
POST /api/v1/auth/social/apple
```

Purpose:

```text
Accept Apple identity token from client.
Validate server-side using Apple's JWK public keys.
Return JWT (or prompt mobile verify if new user).
```

---

## Logout

```http
POST /api/v1/auth/logout
```

---

## Refresh Token

```http
POST /api/v1/auth/token/refresh
```

---

# 4. User APIs

## Profile

```http
GET /api/v1/users/me
PATCH /api/v1/users/me
```

---

## Addresses

```http
GET /api/v1/users/me/addresses
POST /api/v1/users/me/addresses
PUT /api/v1/users/me/addresses/{id}
DELETE /api/v1/users/me/addresses/{id}
POST /api/v1/addresses/verify
```

`GET /api/v1/users/me/addresses` (JWT) returns the saved addresses, default first: `{ id, label (nullable), address, landmark (nullable), city, state, pincode, verified, defaultAddress }`. `POST /api/v1/addresses/verify` (US-108, Google Address Validation behind a provider port with a sandbox adapter) is implemented. `POST`, `PUT` and `DELETE` are planned with US-004 (pickup address when posting), US-020 (home-delivery checkout) and US-113 (My Addresses). Address verification and Google Places are used from checkout and listing, not from Home or Sign Up.

`GET /api/v1/users/me` no longer returns city, state, address, pincode or date of birth, and `PATCH /api/v1/users/me` accepts only `displayName`.

---

## Saved Items

```http
GET /api/v1/users/me/saved-items
POST /api/v1/users/me/saved-items/{listingId}
DELETE /api/v1/users/me/saved-items/{listingId}
```

---

## Payout Methods

```http
GET /api/v1/users/me/payout-methods
POST /api/v1/users/me/payout-methods
```

---

# 5. Listing APIs

## Create Listing

```http
POST /api/v1/listings
```

Not Aadhaar-gated; the seller is asked to verify Aadhaar at submit.

---

## Submit Listing

```http
POST /api/v1/listings/{id}/submit
```

Requires Aadhaar verification (`403 AADHAAR_VERIFICATION_REQUIRED` otherwise) and at least one photo.

---

## Upload Images

```http
POST /api/v1/listings/{id}/images
```

---

## Update Listing

```http
PATCH /api/v1/listings/{id}
```

---

## Delete Listing

```http
DELETE /api/v1/listings/{id}
```

---

## Publish Listing

```http
POST /api/v1/listings/{id}/publish
```

---

## Seller Listings

```http
GET /api/v1/seller/listings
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

```http
POST /api/v1/search/photo
```

Premium feature. Request is orchestrated by Spring Boot: account-state check, server-side entitlement/quota/rate limit, temporary private query media, Vision AI call (valuex-ai) returning category candidates and attributes, a query builder, authoritative listing eligibility filtering, and OpenSearch filters/facets with ranked response assembly. No embeddings or pgvector in MVP.

```http
GET /api/v1/search/photo/{searchId}
```

Returns asynchronous search state/result where the client needs to poll or resume a search.

Example result item:

```json
{
	"listingId": "uuid",
	"title": "Apple iPhone 14 128GB",
	"price": 42000,
	"condition": "GOOD",
	"location": "Pune",
	"matchScore": 0.91,
	"matchLabel": "Best Match",
	"image": {
		"thumbnail": "https://media.valuex.com/...",
		"card": "https://media.valuex.com/..."
	}
}
```

---

# 7. Negotiation APIs

## Create Offer

```http
POST /api/v1/listings/{listingId}/offers
```

---

## Accept Offer

```http
POST /api/v1/offers/{offerId}/accept
```

---

## Reject Offer

```http
POST /api/v1/offers/{offerId}/reject
```

---

## Counter Offer

```http
POST /api/v1/offers/{offerId}/counter
```

---

# 8. Cart APIs

## View Cart

```http
GET /api/v1/cart
```

---

## Add Item

```http
POST /api/v1/cart/items
```

---

## Remove Item

```http
DELETE /api/v1/cart/items/{id}
```

---

## Checkout

```http
POST /api/v1/cart/checkout
```

---

# 9. Order APIs

## Create Order

```http
POST /api/v1/orders
```

---

## Get Orders

```http
GET /api/v1/orders?role=BUYER|SELLER&filter=ACTIVE|COMPLETED|CANCELLED|RETURNED&page=0&size=20
```

---

## Get Order

```http
GET /api/v1/orders/{id}
```

---

## Cancel Order

```http
POST /api/v1/orders/{id}/cancel
```

---

## Confirm Receipt

```http
POST /api/v1/orders/{id}/confirm-receipt
```

---

## Reschedule a Failed Delivery (US-032)

The buyer of the order only, while the failed delivery can still be rescheduled (Sprint 6 LLD H.3 and H.9).

```http
GET /api/v1/orders/{orderId}/delivery-reschedule
POST /api/v1/orders/{orderId}/delivery-reschedule   {date, slot, phone?, addressLine2?, landmark?}
```

The POST answers with the order's tracking and its new estimate. The refusals are:
- `ERROR_INVALID_RESCHEDULE_TIME` (422) for a date or slot that is not offered, or that the courier refused;
- `ERROR_LOGISTICS_UNAVAILABLE` (503) when the courier cannot be reached;
- `ERROR_MAX_ATTEMPTS_REACHED` (409) after the last attempt;
- `ERROR_ORDER_ACTION_NOT_ALLOWED` (409) when no reschedule is waiting.

---

## Seller Incoming Orders (US-112)

All three endpoints return only the caller's own orders and require an `ACTIVE` account.

```http
GET /api/v1/seller/orders?bucket=NEW|PACKING|SCHEDULED|SHIPPED&page=0&size=20
GET /api/v1/seller/orders/summary
POST /api/v1/seller/orders/{orderId}/start-packing
```

* `GET /seller/orders` is paginated (`page`, `size`, `totalElements`, `totalPages` in `metadata`), ordered New, Packing, Scheduled, Shipped, newest first inside each bucket; `bucket` is optional and filters to one bucket.
* `GET /seller/orders/summary` returns the four counts and the total, used by the page header, the count tiles and the Profile badge.
* `POST /seller/orders/{orderId}/start-packing` moves the order from `SHIPPING_MODE_SELECTED` to `SELLER_PACKING_PENDING`; repeating it on an order that is already packing returns the same result.
* Each order carries an `actions` list decided by the server (`START_PACKING`, `REJECT`, `CONTINUE_PACKING`, `SCHEDULE_PICKUP`, `VIEW_SCHEDULE`, `VIEW_PICKUP_DETAILS`). Packing proof (US-026), pickup scheduling (US-027) and seller cancellation (US-059) use their own endpoints.
* Each order also carries `deliveryMode` (`DELIVERY` or `SELF_PICKUP`); self-pickup orders are listed like any other New order and the app marks them "Self Pickup by Buyer".
* Errors: `ERROR_ORDER_ACTION_NOT_ALLOWED` (409), `ERROR_ORDER_NOT_FOUND` (404).

---

# 10. Payment APIs

## Initiate Payment

```http
POST /api/v1/checkouts
POST /api/v1/checkouts/{id}/payment
```

> **Updated (2026-11-30, US-021):** replaces `POST /api/v1/payments/initiate`. The checkout is started with `POST /checkouts`, and the gateway payment for it is created with `POST /checkouts/{id}/payment`.
>
> **Updated (2026-12-01, US-022):** a checkout of only Pay at Pickup lines has nothing to pay online; it is confirmed with `POST /checkouts/{id}/confirm` instead (Sprint 5 LLD Part F).

---

## Retry Payment

```http
POST /api/v1/checkouts/{id}/payment
```

> **Updated (2026-11-30, US-021):** replaces `POST /api/v1/payments/{id}/retry`. The same call creates a new gateway payment for the same checkout until its deadline (attempt limit: US-075).

---

## Payment Status

```http
GET /api/v1/payments/{id}
```

---

# 11. Escrow APIs

## Create Escrow

```http
POST /api/v1/escrow/create
```

---

## Release Escrow

```http
POST /api/v1/escrow/{id}/release
```

---

## Refund Escrow

```http
POST /api/v1/escrow/{id}/refund
```

---

# 12. Shipping APIs

## Schedule Pickup

```http
POST /api/v1/shipments/{id}/pickup
```

---

## Tracking

```http
GET /api/v1/shipments/{id}/tracking
```

---

## Reschedule

```http
POST /api/v1/shipments/{id}/reschedule
```

---

# 13. Return APIs

## Create Return

```http
POST /api/v1/orders/{id}/returns
```

---

## Approve Return

```http
POST /api/v1/returns/{id}/approve
```

---

## Reject Return

```http
POST /api/v1/returns/{id}/reject
```

---

# 14. Dispute APIs

## Raise Dispute

```http
POST /api/v1/disputes
```

---

## Upload Evidence

```http
POST /api/v1/disputes/{id}/evidence
```

---

## Appeal

```http
POST /api/v1/disputes/{id}/appeal
```

---

# 15. Subscription APIs

## Available Plans

```http
GET /api/v1/plans
```

---

## Subscribe

```http
POST /api/v1/subscriptions
```

---

## My Subscription

```http
GET /api/v1/subscriptions/me
```

---

# 16. Notification APIs

## Notifications

```http
GET /api/v1/notifications
```

---

## Mark Read

```http
PATCH /api/v1/notifications/{id}/read
```

---

## Preferences

```http
GET /api/v1/notification-preferences
PATCH /api/v1/notification-preferences
```

---

# 17. Support APIs

## Create Ticket

```http
POST /api/v1/support/tickets
```

---

## Ticket Details

```http
GET /api/v1/support/tickets/{id}
```

---

## Reply

```http
POST /api/v1/support/tickets/{id}/messages
```

---

# 18. Admin APIs

## User Management

```http
GET /api/v1/admin/users
POST /api/v1/admin/users/{id}/suspend
POST /api/v1/admin/users/{id}/ban
```

---

## Listing Moderation

```http
GET /api/v1/admin/listings/review
POST /api/v1/admin/listings/{id}/approve
POST /api/v1/admin/listings/{id}/reject
```

---

## Analytics

```http
GET /api/v1/admin/analytics
```

---

# 19. WebSocket APIs

## Chat

```text
/ws/chat
```

Events:

```text
MessageSent
MessageReceived
MessageRead
TypingStarted
TypingStopped
```

---

## Notifications

```text
/ws/notifications
```

Events:

```text
NotificationCreated
NotificationRead
```

---

## Video Call Signaling

> **Update (2026-11-15, Sprint 4 LLD, decision D1):** `/ws/video` is not a separate endpoint. Call signalling is a logical channel of the single `/ws/v1` connection (typed events, single-use ticket). Calls run on LiveKit (2026-11-22).

```text
/ws/video
```

Events:

```text
CallStarted
CallAccepted
CallRejected
CallEnded
```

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

Initial:

```text
Razorpay
```

Future:

```text
Cashfree
```

---

## Uses

* Listing Plans
* Buyer Subscriptions
* Escrow Payments

---

## Webhook

```http
POST /api/v1/webhooks/payment
```

---

# 22. Logistics Integration

## Providers

```text
Shiprocket
Delhivery
Blue Dart
```

---

## Capabilities

* Pickup
* Tracking
* Reverse Pickup

---

## Webhook

```http
POST /api/v1/webhooks/logistics
```

> **Update (2026-11-28, US-122 built):** Shiprocket is the only partner built, behind `LogisticsPartnerPort` (`valuex.shipping.provider` = `stub`, `mock` or `shiprocket`). The webhook is public and checks the header `x-api-key` against `SHIPROCKET_WEBHOOK_TOKEN` in constant time (401 when wrong, body limit 64 KB); events are stored raw in `shipment_events` and applied by a job, with polling as the fallback. Reverse pickup is not built (Sprint 7). Details: Sprint 6 LLD C.14.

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

## Provider

```text
AWS SES
```

or

```text
SendGrid
```

---

# 26. SMS Integration

## Provider

```text
MSG91
```

or

```text
AWS SNS
```

---

# 27. AI Service Integration

## Listing AI

```text
Generate Metadata
Generate Pricing
```

---

## Visual Search

```text
Image preprocessing
Embedding generation
pgvector candidate retrieval
Listing aggregation
OpenSearch filtering
Hybrid re-ranking
```

Internal AI endpoints:

```http
POST /internal/v1/visual-search
POST /internal/v1/embeddings/images
POST /internal/v1/visual-index/reindex
```

Clients never call AI services or pgvector directly.

---

# 28. Media APIs

Media APIs expose media resources, not provider internals.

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

---

## Target Duration

```text
16 Weeks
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
| Payment Failure    | High   | Retry + Webhooks   |
| Search Scale       | High   | OpenSearch         |
| Fraud              | High   | AI + Moderation    |
| Video Storage Cost | Medium | Auto-delete policy |
| AI Cost            | Medium | Quotas             |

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
01-Executive-Summary.md
02-Backend-Architecture.md
03-Data-Architecture.md
04-AI-Architecture.md
05-Frontend-Architecture.md
06-Security-Deployment-DevOps.md
07-API-Integrations-Release-Risk.md
```

---

# Final Architecture Summary

## Frontend

```text
Flutter
React
```

---

## Backend

```text
Spring Boot
```

---

## AI

```text
Python FastAPI
```

---

## Storage

```text
PostgreSQL
Redis
OpenSearch
pgvector
Cloudflare R2 + CDN
```

---

## Infrastructure

```text
Docker
Kubernetes
Terraform
GitHub Actions
```

---

## Monitoring

```text
Prometheus
Grafana
ELK
OpenTelemetry
```

---

# HLD Package Complete

This concludes the complete ValueX High Level Design package and provides sufficient detail to proceed to:

1. Technical Story Decomposition
2. OpenAPI Specification Generation
3. Low-Level Design (LLD)
4. Database Migration Design
5. Sprint-wise Development
6. AI-assisted Code Generation
7. CI/CD Implementation

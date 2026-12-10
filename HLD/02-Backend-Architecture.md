# ValueX High Level Design (HLD)

# Part 2 – Backend Architecture, Service Decomposition, API Gateway & Event-Driven Design

> **Revision 1.1 (2026-12-06), reconciled with the built `valuex-backend` (59 Flyway migrations, Sprints 1 to 6 and US-039 to US-041).** Module APIs and tables below are the built ones; planned ones are marked **Planned**. The earlier dated banners (taxonomy 2026-10-25, Sprint 4 call tables 2026-11-22, checkout 2026-11-30, shipping 2026-11-28) are folded into the text. Observability (correlation, logging, metrics, audit, support) is defined in Part 8, which replaces the earlier gateway logging notes. Payment gateway and escrow provider are not yet decided.

**Document Version:** 1.1
**Product:** ValueX
**Backend Stack:** Java 21 + Spring Boot 4.2 (Maven)
**Architecture Style:** Modular Monolith for MVP, Microservice-Ready Boundaries

---

# 1. Backend Architecture Overview

The ValueX backend is a **Spring Boot modular monolith** (`valuex-backend`, base package `com.valuex`) with strict domain boundaries.

```text
One deployable backend application
Multiple independent business modules
Clear package boundaries (api, application, domain, infrastructure, adapter)
Shared PostgreSQL database
Event-driven internal communication (Spring application events)
Ports and adapters for every external provider
Microservice extraction possible later
```

This provides faster delivery, easier debugging, simpler deployment, strong transactional consistency, lower operational overhead and a clear scalability path.

Cross-module calls go through ports (interfaces owned by the consuming module, implemented by an adapter in the providing module) or through domain events, never through another module's tables or repositories. Examples built: `ProfileMenuBadgeProvider` (profile hub badges), `CartListingPort`, `OrderCreationPort`, `UserPresencePort`, `EscrowProviderPort`, `LogisticsPartnerPort`, `PickupBookingPort`, `SupportEscalationPort`, `AddressUsagePort`.

---

# 2. Backend High-Level Diagram

```mermaid
graph TB
    Mobile[Flutter Mobile App]
    Web[React Web App - not started]
    Admin[React Admin Portal - not started]

    Mobile --> Edge[Backend edge: Spring Security filters, rate limits]
    Web --> Edge
    Admin --> Edge

    Edge --> Auth[Auth & Identity]
    Edge --> User[User Profile & Addresses]
    Edge --> Listing[Listing]
    Edge --> Taxonomy[Taxonomy]
    Edge --> Search[Search]
    Edge --> SavedListing[Saved Listings]
    Edge --> Media[Media]
    Edge --> Plans[Plans]
    Edge --> Communication[Communication]
    Edge --> Realtime[Realtime Gateway]
    Edge --> Negotiation[Negotiation]
    Edge --> Cart[Cart & Checkout]
    Edge --> Order[Order]
    Edge --> Payment[Payment]
    Edge --> Escrow[Escrow]
    Edge --> Shipping[Shipping]
    Edge --> Notification[Notification]
    Edge --> Planned[Returns, Dispute, Rating, Support, Moderation, Admin: planned]

    Listing --> AI[valuex-ai]
    Search --> AI

    Edge --> PostgreSQL[(PostgreSQL)]
    Edge --> Redis[(Redis)]
    Search --> OpenSearch[(OpenSearch)]
    Media --> ObjectStorage[(Amazon S3 + CloudFront)]
```

There is no separate API gateway process. "Backend edge" is the set of Spring Security filter chains, controllers and Redis-based rate limits inside `valuex-backend`. pgvector is not in the MVP.

---

# 3. Backend Architectural Style

## 3.1 Selected Architecture

```text
Spring Boot Modular Monolith
+
Independent Python AI Service (valuex-ai)
```

### Why This Architecture?

ValueX has highly transactional processes (registration, listing, negotiation, checkout, payment, escrow, shipping, returns, disputes). Early microservices would add distributed transactions, service discovery, broker complexity and DevOps burden without immediate business value.

## 3.2 Evolution Strategy

* **Phase 1 (now):** Flutter, React, Spring Boot modular monolith, Python AI service.
* **Phase 2:** extract Search, Notification, Payment.
* **Phase 3:** event-driven microservices (Kafka or RabbitMQ) if scale requires.

Telemetry names follow the module names so extraction does not rename anything (Part 8 §7.3).

---

# 4. Backend Module Decomposition

Status key: **Built**, **Partial**, **Planned** (package exists as a stub, or nothing exists yet).

## 4.1 Auth & Identity Module (Built)

### Responsibilities

* Mobile OTP registration and login. OTP is sent and verified by the MSG91 OTP Widget in the app; the backend verifies the MSG91 access token (a `mock` provider is used in dev and CI)
* Email verification and email or mobile change, also by OTP
* Google Sign-In (server-side token validation). **Apple Sign-In is not built**
* Aadhaar identity verification (skippable until the first transaction), behind a provider port (sandbox adapter built)
* JWT access tokens and single-use refresh tokens with session rows and `jti` revocation (US-104)
* Account security: session list, revoke other sessions, account-security summary (US-105)
* One-user-one-account enforcement; account lifecycle state machine

### Owns

* users, user_social_accounts, identity_verifications, aadhaar_verification_attempts
* user_sessions (refresh-token hash and device info live here, not in Redis)
* account_status_history, contact_change_attempts
* Not created: `device_fingerprints` (planned with fraud controls, Sprint 9)

### APIs

```http
POST /api/v1/auth/register/initiate
POST /api/v1/auth/register/verify-mobile
POST /api/v1/auth/register/complete
POST /api/v1/auth/register/skip-aadhaar
POST /api/v1/auth/email/send-otp
POST /api/v1/auth/email/verify-otp
POST /api/v1/auth/aadhaar/initiate
POST /api/v1/auth/aadhaar/verify
POST /api/v1/auth/login/initiate
POST /api/v1/auth/login/verify-mobile
POST /api/v1/auth/social/google
POST /api/v1/auth/social/google/initiate-mobile
POST /api/v1/auth/social/google/verify-mobile
POST /api/v1/auth/refresh
POST /api/v1/auth/logout
GET  /api/v1/users/me
GET  /api/v1/users/me/menu-summary
GET  /api/v1/users/me/account-security
GET  /api/v1/users/me/sessions
POST /api/v1/users/me/sessions/revoke-others
POST /api/v1/users/me/email/change/initiate     POST /api/v1/users/me/email/change/verify
POST /api/v1/users/me/mobile/change/initiate    POST /api/v1/users/me/mobile/change/verify
```

### Critical Rules

* Mobile number is the account anchor; a Google sign-in on first use must still verify a mobile number
* One Aadhaar = one account (across all states including suspended and banned); Aadhaar is stored as a SHA-256 hash only
* Google identity tokens are validated server-side only
* The access token carries `role` (`USER` today), `aadhaarVerified`, `authProvider` and `jti`; the account state is checked on the server, not trusted from the token
* Account states: `NEW`, `OTP_PENDING`, `EMAIL_VERIFICATION_PENDING`, `IDENTITY_VERIFICATION_PENDING`, `SIGNUP_PENDING`, `ACTIVE`, `UNDER_REVIEW`, `RESTRICTED`, `SUSPENDED`, `BANNED`, `CLOSED`
* Suspended users cannot log in; banned users cannot transact; a suspension lifts automatically through `SuspendedAccountAutoLiftJob`

---

## 4.2 User Profile Module (Built; payout and preferences Planned)

### Responsibilities

* Profile: display name and avatar only (the profile holds no location, date of birth or address)
* Saved addresses with a user-given label and a default, with optional verification (US-108, US-113)
* Language preference (MVP: English default, Hindi; stored on the device only until US-115 stores it on the server)
* Payout accounts: **Planned** (US-072, US-133; provider for bank verification not chosen)
* Notification preferences: **Planned** (Sprint 11)

### Owns

* addresses (profile fields live on `users`)
* Planned: payout_methods, notification_preferences

### APIs

```http
GET    /api/v1/avatars
PATCH  /api/v1/users/me
PUT    /api/v1/users/me/avatar
GET    /api/v1/users/me/addresses
POST   /api/v1/users/me/addresses
PUT    /api/v1/users/me/addresses/{id}
PUT    /api/v1/users/me/addresses/{id}/default
DELETE /api/v1/users/me/addresses/{id}
POST   /api/v1/addresses/verify
```

`PATCH /api/v1/users/me` accepts only `displayName`. `GET /api/v1/users/me` returns no city, state, address, pincode or date of birth, and `gender` is `null` when not given at Sign Up. The profile photo became an avatar chosen from a fixed list (V6).

### Saved Addresses (design change 2026-10-15)

Sign Up no longer collects an address or date of birth (Flyway V12). Addresses are saved when a buyer checks out for home delivery (US-020) or a seller posts an item (US-004, pickup address); the first saved address becomes the default; the user can name an address Home, Office or a custom name. Address checks run through a provider port with an `offline` provider (outcome `ACCEPTED_UNVERIFIED`) and an optional Google place check; the Google Address Validation API and geocoding are not used (US-113).

### Profile Hub Badges (US-103)

`GET /api/v1/users/me/menu-summary` returns the profile summary and a `badges` map. Each module adds its count through the `ProfileMenuBadgeProvider` SPI (`menuKey()`, `badgeCount(userId)`), so this module never reads another module's tables. Keys in use: `INCOMING_ORDERS` (Order), `OFFERS`, `NOTIFICATIONS`; planned: `MY_ORDERS`, `SUPPORT_TICKETS`.

---

## 4.3 Listing Module (Built)

### Responsibilities

* Listing creation, edit, close and delete; Item Details from the category listing schema
* Image registration; listing photo variants (US-128)
* AI-assisted suggestions through valuex-ai (US-005)
* Rule-based restricted-item check, compliance acceptance and appeal (US-007)
* Pre-publication Trust & Safety review and appeal (US-084)
* Listing plans snapshot at selection (seller plan); publication, expiry and recovery jobs
* Listing lifecycle and status history

### Owns

* listings, listing_images, listing_status_history, listing_edit_history
* listing_ai_suggestions, listing_ai_suggestion_feedback
* restriction_policies, restriction_terms, category_restriction_policies, listing_moderation_checks, listing_moderation_appeals, listing_compliance_acceptances
* listing_trust_safety_reviews, listing_trust_safety_appeals
* listing_attribute_values, listing_attribute_option_values
* Plans of a listing are copied onto the listing (V20)

### APIs

```http
POST   /api/v1/listings
GET    /api/v1/listings/mine
GET    /api/v1/listings/{listingId}
PATCH  /api/v1/listings/{listingId}
DELETE /api/v1/listings/{listingId}
POST   /api/v1/listings/{listingId}/images
DELETE /api/v1/listings/{listingId}/images/{imageId}
PUT    /api/v1/listings/{listingId}/category
POST   /api/v1/listings/{listingId}/ai-suggestions
GET    /api/v1/listings/{listingId}/ai-suggestions
PATCH  /api/v1/listings/{listingId}/ai-suggestions/{suggestionId}/feedback
POST   /api/v1/listings/{listingId}/plan-selection
POST   /api/v1/listings/{listingId}/restricted-check
POST   /api/v1/listings/{listingId}/restricted-check/{checkId}/appeal
POST   /api/v1/listings/{listingId}/restricted-check/{checkId}/compliance-acceptance
POST   /api/v1/listings/{listingId}/submit
POST   /api/v1/listings/{listingId}/trust-safety-review
POST   /api/v1/listings/{listingId}/trust-safety-review/appeal
POST   /api/v1/listings/{listingId}/close
GET    /api/v1/listings/{listingId}/public
GET    /api/v1/sellers/{sellerId}/listings
GET    /api/v1/sellers/{sellerId}/reviews
```

`POST /listings/{id}/publish` and `GET /seller/listings` of the first design were replaced by `submit` (which runs the checks and the review) and `GET /listings/mine`. Pause, resume, relist, archive and sold-details stories (US-124 to US-127) are placeholders.

### Critical Rules

* A listing cannot be published without a plan; Trust & Safety review is required
* Submit needs Aadhaar verification (`403 AADHAAR_VERIFICATION_REQUIRED`) and at least one photo
* Active listings cannot be deleted when linked to active orders

---

## 4.3a Taxonomy Module (Built)

### Responsibilities

* The 3-level category taxonomy (39 L1, 157 L2, 907 L3) with category-specific metadata, imported from CSV and later managed by Admin (US-121, Sprint 10)
* The listing schema of a category (required fields, optional fields, option lists)
* Internal endpoints for valuex-ai (category list and AI-extractable fields)
* Per-L3 delivery eligibility (US-122)

### Owns

* categories, attribute_definitions, attribute_options, metadata_profiles, metadata_profile_attributes, profile_attribute_options, category_metadata_profiles, taxonomy_import_log

### APIs

```http
GET /api/v1/categories/children
GET /api/v1/categories/search
GET /api/v1/categories/{code}/listing-schema
GET /internal/v1/taxonomy/snapshot
GET /internal/v1/taxonomy/categories/{code}/ai-fields
```

The `/internal/v1/**` endpoints use a separate security chain with an API key and no JWT; only valuex-ai calls them.

---

## 4.4 Search Module (Built)

### Responsibilities

* Keyword search, category and attribute facets, filters, sorting, suggestions
* Saved searches and the daily alert job
* OpenSearch indexing from a PostgreSQL outbox, with reconciliation and reindex
* Home featured items and promos (Admin settings with US-116)
* Photo search (US-039, US-040, US-041)

### Owns

* saved_searches, search_index_outbox, home_promos
* photo_search_sessions, photo_search_usage
* OpenSearch indexes

### APIs

```http
GET    /api/v1/search/listings
GET    /api/v1/search/suggestions
POST   /api/v1/search/saved
GET    /api/v1/search/saved
PATCH  /api/v1/search/saved/{id}
DELETE /api/v1/search/saved/{id}
GET    /api/v1/home/featured
GET    /api/v1/home/promos
POST   /api/v1/search/photo
GET    /api/v1/search/photo/{searchId}
PUT    /api/v1/search/photo/{searchId}/chips
GET    /api/v1/search/photo/quota
POST   /internal/v1/search/reindex
```

Photo search is orchestrated by Spring Boot: account-state, entitlement or quota and rate-limit checks run first; the buyer's photo is received as multipart, held **in memory** and sent to valuex-ai (`/ai/v1/search/photo/analyze`), which returns category candidates, attributes and flags. A query builder turns them into OpenSearch filters and boosts, relaxing from strict to loose until enough live results are found; PostgreSQL stays authoritative for listing eligibility. The interpretation and chips are stored (not the image); chip edits, filters and paging reuse the stored interpretation with no Vision call and no quota use. A circuit breaker protects the Vision call. No image embeddings or pgvector in the MVP. Buyer entitlement is a development stub until Sprint 12.

---

## 4.4a Saved Listings Module (Built)

Saved items, as `saved-listings`:

```http
PUT    /api/v1/saved-listings/{listingId}
DELETE /api/v1/saved-listings/{listingId}
GET    /api/v1/saved-listings
```

Owns: saved_listings (retention job `SavedListingRetentionJob`). The earlier `saved-items` paths are not used.

---

## 4.4.1 Media Module (Built)

### Responsibilities

* Vendor-neutral object storage abstraction (`ObjectStoragePort`, S3-compatible)
* Object storage upload and download authorization (Amazon S3 through `S3ObjectStorageAdapter`, US-135)
* Media metadata, lifecycle states and image variants (`MediaVariantJob`)
* Private access control for evidence and chat images
* Cleanup of chat image originals

### Owns

* media_assets, media_variants, chat_image_original_cleanup

### APIs

```http
POST   /api/v1/media/uploads
POST   /api/v1/media/{mediaId}/complete
GET    /api/v1/media/{mediaId}
DELETE /api/v1/media/{mediaId}
POST   /api/v1/media/{mediaId}/access
POST   /internal/v1/media/read-access
```

### Critical Rules

* Clients never receive permanent storage credentials
* Signed URLs are short-lived (upload 15 min, download 10 min by default) and never persisted
* Business modules reference media IDs, not provider URLs
* Evidence is private by default; the buyer's photo-search image is not stored at all

---

## 4.5 Plan & Entitlement Module (Partial)

### Responsibilities

* Seller listing plans (built, with the listing plan snapshot)
* Buyer subscriptions, entitlements and usage quotas: **Planned** (Sprint 12)

### Owns

* plans (built); Planned: subscriptions, entitlements, feature_usage

### APIs

```http
GET  /api/v1/plans/seller
```

Planned: `GET /plans/buyer`, `POST /subscriptions`, `GET /entitlements`, `POST /entitlements/check`. Admin plan management is US-116 (Sprint 10). Platform-wide tunables are Admin-managed settings in `platform_settings`.

---

## 4.6 Communication Module (Built)

### Responsibilities

* Chat with delivery and read state, images, unread counts
* In-app voice and video calls on LiveKit (app to app; no phone network, nothing recorded or stored, no transcripts in the MVP)
* Block and report user; admin holds, communication access log
* Contact attempts and retention jobs

### Owns

* chat_threads, chat_messages, chat_image_original_cleanup
* call_sessions (replaces call_logs and video_sessions), call_events
* user_blocks, communication_reports, contact_attempts
* communication_holds, communication_hold_requests, communication_access_log

### APIs

```http
POST /api/v1/chats                          GET  /api/v1/chats
GET  /api/v1/chats/{threadId}               GET  /api/v1/chats/{threadId}/messages
POST /api/v1/chats/{threadId}/messages      POST /api/v1/chats/{threadId}/delivered
POST /api/v1/chats/{threadId}/read          GET  /api/v1/chats/unread-count

POST /api/v1/calls/voice                    POST /api/v1/calls/video
GET  /api/v1/calls                          GET  /api/v1/calls/{callId}
POST /api/v1/calls/{callId}/accept|decline|cancel|join|connected|heartbeat|end

PUT/DELETE /api/v1/users/{userId}/block     GET /api/v1/users/me/blocks
POST /api/v1/reports
POST /api/v1/webhooks/rtc                   (signed by LiveKit)

GET  /api/v1/admin/communications/threads, .../threads/{id}/messages, .../threads/{id}/calls
GET  /api/v1/admin/communications/calls/{callId}, .../access-log
POST/DELETE /api/v1/admin/communications/holds
```

Calls answer 503 `ERROR_CALLS_UNAVAILABLE` until `CALLS_ENABLED` and LiveKit are configured.

---

## 4.6a Realtime Module (Built, US-130)

One WebSocket gateway at **`/ws/v1`** with typed events and a single-use ticket as the credential; the earlier `/ws/chat`, `/ws/notifications` and `/ws/video` endpoints are logical channels of this one connection.

```http
POST /api/v1/realtime/tickets
```

Owns no tables. Redis: `rt:ticket:*`, `rt:ticket-rate:*`, per-user fan-out `rt:u:*`, presence `rt:presence:{userId}` (a sorted set of live sessions; online while heard from in the last 90 seconds; key TTL 120 s). Presence decides push versus WebSocket delivery through `UserPresencePort`. Support-oriented presence context is added in Part 8 §13.

---

## 4.7 Negotiation Module (Built)

### Responsibilities

* Offers, counter offers, acceptance, rejection, cancellation, expiry and warning jobs
* Price agreements (price locking) and Buy Now
* Received-offers view for the seller

### Owns

* negotiations, offers, negotiation_status_history, price_agreements

### APIs

```http
POST   /api/v1/listings/{listingId}/offers
POST   /api/v1/listings/{listingId}/buy-now
GET    /api/v1/listings/{listingId}/price-agreement
GET    /api/v1/negotiations                     GET /api/v1/negotiations/{negotiationId}
POST   /api/v1/negotiations/{negotiationId}/cancel
POST   /api/v1/offers/{offerId}/accept|reject|counter
GET    /api/v1/offers/received                  GET /api/v1/offers/received/summary
POST   /api/v1/price-agreements/status
DELETE /api/v1/price-agreements/{agreementId}
```

---

## 4.8 Cart & Checkout Module (Built)

### Responsibilities

* Cart with listing validation, expiry job and delivery or self-pickup choice per line
* Checkout of the cart or a Buy Now line: one checkout, one consolidated payment, one order per line
* Checkout expiry and recovery jobs

### Owns

* carts, cart_items, checkouts, checkout_lines

### APIs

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

`POST /cart/checkout` of the first design is replaced by `POST /checkouts`. `POST /checkouts/{id}/payment` is the first attempt and every retry; `POST /checkouts/{id}/confirm` confirms a checkout whose lines are all Pay at Pickup (nothing is paid online). Checkout states: `CHECKOUT_STARTED`, `PAYMENT_PENDING`, `PAYMENT_FAILED`, `PAID`, `PARTIALLY_FULFILLED`, `EXPIRED`, `CANCELLED`. Cart items are not locked in Redis (the earlier `cart-lock` key is not used; the expiry job and row locks protect stock).

---

## 4.9 Order Module (Built)

### Responsibilities

* Order creation from checkout lines through `OrderCreationPort`: one order per cart item, so one consolidated payment can create several orders, each with its own order number, escrow, delivery and refund
* Order lifecycle and history (`OrderTransitionService`), buyer order list with filters and a 2-year window, order details and tracking
* Seller fulfilment queue (Incoming Orders): New, Packing, Scheduled, Shipped, the next allowed action per order, and the New-order count for the Profile badge
* Seller packing proof (US-026), pickup scheduling and reschedule (US-027), hand-over (US-112)
* Buyer receipt proof (US-030), confirmation and auto-confirmation (US-031), failed-delivery reschedule (US-032)
* Pay at Pickup no-show cancellation job

### Owns

* orders, order_items, order_status_history, order_proofs

### APIs

```http
GET  /api/v1/orders                        GET /api/v1/orders/{orderId}
GET  /api/v1/orders/{orderId}/tracking
GET/POST /api/v1/orders/{orderId}/receipt  (and /receipt/proofs, DELETE .../proofs/{proofId})
POST /api/v1/orders/{orderId}/confirm-receipt
GET/POST /api/v1/orders/{orderId}/delivery-reschedule

GET  /api/v1/seller/orders                 GET /api/v1/seller/orders/summary
POST /api/v1/seller/orders/{orderId}/start-packing
GET  /api/v1/seller/orders/{orderId}/packing
POST /api/v1/seller/orders/{orderId}/packing/proofs     DELETE .../packing/proofs/{proofId}
POST /api/v1/seller/orders/{orderId}/packing/complete
GET  /api/v1/seller/orders/{orderId}/pickup             GET .../pickup/options
POST /api/v1/seller/orders/{orderId}/pickup             POST .../pickup/reschedule
POST /api/v1/seller/orders/{orderId}/mark-handed-over
```

There is no `POST /orders`: orders are created by the checkout, not by the client (a dev-only endpoint exists in the dev and test profiles). **Planned:** `POST /orders/{id}/cancel` (Sprint 7). The seller queue is a read model over `orders` and the lifecycle state; the server decides the buckets and the actions on each card (`START_PACKING`, `REJECT`, `CONTINUE_PACKING`, `SCHEDULE_PICKUP`, `VIEW_SCHEDULE`, `VIEW_PICKUP_DETAILS`), so the mobile app does not hold the state machine. The module contributes `INCOMING_ORDERS` to the profile hub and publishes the order events that Notification turns into pushes.

---

## 4.10 Payment Module (Built against a mock gateway)

### Responsibilities

* Payment creation for a checkout, attempts and retries
* Gateway integration behind a port: **the gateway provider is not decided**. Built: a `mock` adapter (dev and test profiles only) and `UnconfiguredPaymentGateway` (the default when `PAYMENT_PROVIDER` is not set)
* Checkout result confirmation by the app, payment webhook, reconciliation job, late-success and amount-mismatch handling
* Refunds (`payment_refunds`) for failed lines, late payments, return-to-origin and lost shipments

### Owns

* payments, payment_attempts, payment_gateway_events, payment_refunds

### APIs

```http
POST /api/v1/checkouts/{id}/payment             (cart module, see 4.8)
GET  /api/v1/payments/{paymentId}
POST /api/v1/payments/{paymentId}/checkout-result
POST /api/v1/webhooks/payment
```

---

## 4.11 Escrow Module (Built as an internal ledger)

### Responsibilities

* Escrow account per order paid online, with a fee calculation (`FeeCalculator`)
* Insert-only ledger and status history; reconciliation job
* Hold, release and refund. Release to the seller after confirmation is US-024 (Sprint 6, not built)
* The provider is **not decided**: `ESCROW_PROVIDER=internal` records the held funds in the platform's own ledger; a third-party escrow provider adds its own adapter behind `EscrowProviderPort`

### Owns

* escrow_accounts, escrow_ledger, escrow_status_history
* Planned: payouts (US-024, US-072)

### APIs

None public. Escrow is driven by order, payment and shipping events and by internal services (`EscrowRefundService`, `EscrowLedgerReconciliationService`). The earlier `/escrow/create`, `/escrow/{id}/release` and `/escrow/{id}/refund` endpoints are not built and are not planned as public APIs.

---

## 4.12 Shipping Module (Built)

### Responsibilities

* Shiprocket integration behind `LogisticsPartnerPort` (`stub`, `mock`, `shiprocket`)
* Delivery eligibility and options, courier list and quotes with an Admin markup, shipment booking in resumable steps
* Pickup locations per seller address; shipment status history
* Raw partner events (webhook and polling), applied in order; tracking stale job; NDR timeout job (US-032)
* Reverse logistics and reverse pickup: **Planned** (Sprint 7)

### Owns

* shipments, shipment_events, shipment_status_history, pickup_locations
* `logistics_requests` is not created; partner calls are traced by logs and metrics (`shipping.partner.call`, `shipping.booking`)

### APIs

```http
POST /api/v1/webhooks/logistics               (header x-api-key, constant-time check, 64 KB limit)
POST /api/v1/admin/shipments/{shipmentId}/report-lost
POST /api/v1/admin/shipments/{shipmentId}/found
```

Delivery options come with the cart (`GET /cart/items/{id}/delivery-options`); tracking, pickup and reschedule are exposed by the Order module. Jobs: `ShipmentBookingJob`, `ShipmentEventJob`, `ShipmentTrackingPollJob`, `ShipmentEventRetentionJob`, `TrackingStaleJob`, `PickupSlaJob`, `NdrTimeoutJob`. Dev-only simulation endpoints exist under `/api/v1/dev/**`.

---

## 4.13 Return, 4.14 Dispute, 4.15 Rating, 4.16 Support, 4.18 Moderation, 4.20 Admin (Planned)

Package stubs exist (`returns`, `dispute`, `rating`, `support`, `moderation`, `admin`) with domain state enums only; no tables or APIs yet. Intended scope (Sprints 7 to 11) is unchanged from the first design:

* **Return:** return requests, approval, seller inspection, reverse shipping (`returns`, `return_events`, `return_evidence`).
* **Dispute:** creation, evidence, resolution workflow, admin decision.
* **Rating:** buyer and seller ratings and aggregates (seller reviews are read through the listing module today).
* **Support:** tickets, AI bot escalation, human support. The **Support Console** (correlated troubleshooting for support staff) is a separate observability module defined in Part 8 §14 (OBS-US-001).
* **Moderation:** user moderation and fraud investigations. Listing restriction checks and the pre-publication review are built inside the Listing module (4.3), not here.
* **Admin:** admin settings for categories, plans, discovery and communications; today only communication and shipment admin endpoints exist under `/api/v1/admin/**`, protected for `ADMIN` and `SUPER_ADMIN`.

---

## 4.17 Notification Module (Built; SMS, email and WhatsApp Planned)

### Responsibilities

* In-app notifications with templates, parameters and de-duplication; retention job
* Push notifications through Firebase Cloud Messaging (provider `noop` or `fcm`), device tokens, invalid-token cleanup (US-131)
* SMS and email provider ports: only `mock` adapters are built (OTP SMS and email go through MSG91 in the Auth module)
* WhatsApp: **Planned**, not built

### Owns

* notifications, device_tokens

### APIs

```http
GET   /api/v1/notifications
PATCH /api/v1/notifications/{notificationId}/read
PATCH /api/v1/notifications/read-all
PUT   /api/v1/devices/push-token
DELETE /api/v1/devices/push-token
```

---

## 4.19 Audit Module (Built, minimal)

### Responsibilities

* Append-only audit records (`audit_logs`) written asynchronously by `AuditLogger` (never blocks the request)
* Domain history tables carry their own audit trail: `order_status_history`, `listing_status_history`, `escrow_ledger`, `account_status_history`, `communication_access_log`
* Support-access audit events (Part 8 §14.13) go to the same store

### Critical Logged Events

* Registration, Aadhaar verification, listing publication, payment, refund, dispute decisions, account suspension, support diagnostic lookups

The audit store is separate from application logs (Part 8 §19.2).

---

# 5. Spring Boot Package Structure

```text
com.valuex
├── common
│   ├── config        (security, async, Redis, OpenAPI, properties)
│   ├── security      (JWT filter, internal API-key filter, security context)
│   ├── audit, cache, dto, events, exception, statemachine, transaction
│   ├── health, infrastructure.ai, util, utils
│   └── observability (planned, Part 8)
├── auth, user, listing, taxonomy, search, savedlisting, media, plans
├── communication, realtime, negotiation
├── cart, order, payment, escrow, shipping, notification
└── returns, dispute, rating, support, moderation, admin   (stubs)
```

Each module is organised as `api` (controllers, request validation), `application` (services, DTOs, ports), `domain` (entities, states, events), `infrastructure` (repositories) and `adapter` (provider implementations), with a `package-info.java` stating what the module owns.

---

# 6. Backend Edge Design

There is no separate API gateway. The edge is the Spring Security filter chains and controllers.

| Chain | Path | Credential |
|---|---|---|
| Public and user API | `/api/v1/**` | JWT bearer token |
| Admin | `/api/v1/admin/**` | JWT with role `ADMIN` or `SUPER_ADMIN` |
| Actuator | `/actuator/**` | role `ADMIN` |
| Service to service | `/internal/v1/**` | internal API key, no JWT (valuex-ai) |
| Realtime | `/ws/v1` | single-use ticket from `POST /api/v1/realtime/tickets` |
| Webhooks | `/api/v1/webhooks/{payment,logistics,rtc}` | provider signature or token |
| Support Console (planned, Part 8 §14.8) | `/internal/support/v1/**` | JWT with a support role; never the API-key chain |

Responsibilities: JWT validation, Redis rate limiting (`rate:{feature}:*` keys with Admin-managed limits), request size limits (for example the photo upload filter), CORS for the web and admin origins, versioned routing. Correlation ids, request logging, tracing and metrics are defined in Part 8: every request carries `x-correlation-id` (generated when absent and always returned), `traceparent`, `x-journey-session-id`, `x-client-platform`, `x-client-version`.

```http
Authorization: Bearer <token>
x-correlation-id: <uuid>
traceparent: <W3C value>
x-journey-session-id: <uuid>
x-client-platform: android|ios|web
x-client-version: 1.0.0
```

(Part 2 v1.0 listed `X-App-Version`; `x-client-version` replaces it. Built by OBS-US-002: `X-Correlation-Id` is always returned and the backend reads the other client headers.)

---

# 7. API Standards

## Base URL

```http
/api/v1
```

Every response uses the `ApiResponse` envelope. Lists use `PagedResponse`, with paging in `metadata`.

### Success Response

```json
{
  "success": true,
  "data": {},
  "metadata": {
    "requestId": "uuid",
    "timestamp": "2026-12-06T10:00:00Z",
    "page": 0, "size": 20, "totalElements": 135, "totalPages": 7
  }
}
```

`page`, `size`, `totalElements`, `totalPages` appear on paged lists only. `requestId` is today a random UUID per response; it becomes the request's correlation id (Part 8 §9.10).

### Error Response

```json
{
  "success": false,
  "error": {
    "code": "ERROR_INVALID_OTP",
    "message": "Invalid OTP",
    "details": { "field": "reason" }
  },
  "metadata": { "requestId": "uuid", "timestamp": "..." }
}
```

Error codes are `ERROR_*` constants (`ErrorCodes`) mapped by `GlobalExceptionHandler` from typed exceptions (`ValidationException`, `NotFoundException`, `ConflictException`, `ForbiddenException`, `UnprocessableException`, `RateLimitedException`, `ServiceUnavailableException`, `GoneException`, `PayloadTooLargeException`, `ConfirmationRequiredException`, `InternalErrorException`). Money is a JSON number. Dev-only endpoints (`/api/v1/dev/**`) exist only in the dev and test profiles.

---

# 8. Event-Driven Architecture

## MVP Strategy (built)

```text
Spring application events (DomainEvent, DomainEventPublisher)
+ @TransactionalEventListener so listeners run after commit
+ Transactional outbox for search indexing (search_index_outbox + SearchIndexWorker)
+ Redis per-user fan-out for realtime delivery (rt:u:*)
```

A general outbox for every event is not built; state changes that must not be lost use persisted rows plus reconciliation jobs (payment, escrow, search, checkout recovery, listing recovery, shipment events) driven by 27 scheduled jobs. Jobs use `FOR UPDATE SKIP LOCKED` batches rather than a lock library.

## Scale Strategy

Kafka or RabbitMQ when a module is extracted.

## Core Domain Events (as built)

```text
User:      AccountCreatedEvent, AadhaarVerifiedEvent, UserStateChangedEvent
Listing:   ListingStatusChangedEvent, ListingEditedEvent, ListingDeletedEvent, ListingReviewDecidedEvent, ListingRefundDueEvent
Order:     OrderCreatedEvent, OrderStatusChangedEvent, OrderCompletedEvent, ReceiptReminderDueEvent
Payment:   PaymentSucceededEvent, PaymentFailedEvent, PaymentGatewayEvent, PaymentRefundSettledEvent, CheckoutNoticeEvent
Escrow:    EscrowCreatedEvent, EscrowStatusChangedEvent
Shipping:  ShipmentStatusChangedEvent, ShipmentBookingFailedEvent, PickupBookedEvent, PickupFailedEvent, PickupSlaBreachedEvent,
           PickupNoShowCancelledEvent, ItemPickedUpEvent, DeliveryFailedEvent, DeliveryReturningEvent, ReturnDeliveredEvent,
           ShipmentRefundRequestedEvent, ShippingRefundInitiatedEvent
Planned:   Dispute and Return events, ShipmentLost and similar
```

The first catalog's `OtpVerified`, `UserActivated`, `UserSuspended`, `UserBanned`, `ListingCreated`, `ListingPublished`, `ListingRejected`, `ListingExpired`, `OrderCancelled`, `EscrowReleased`, `RefundProcessed`, `PickupScheduled`, `ShipmentDelivered`, `ShipmentLost` and the dispute events are expressed through the status-changed events above or are planned.

---

# 9. Transaction Boundaries

## Strong Consistency Required

* Registration, Aadhaar verification
* Order creation (per-line transactions through `RequiresNewTransaction`, so one failing line does not undo the others)
* Payment processing, escrow ledger updates, refunds

## Eventual Consistency Allowed

* Notifications and push
* Search indexing (outbox)
* Analytics and telemetry
* AI processing

---

# 10. State Machine Ownership

| Lifecycle | Owner Module |
|---|---|
| User account (`UserAccountState`) | Auth |
| Listing (`ListingState`) | Listing |
| Search and photo search (`SearchState`, `PhotoSearchState`) | Search |
| Negotiation and price agreement | Negotiation |
| Cart (`CartState`) and checkout | Cart |
| Order (`OrderState`, plus `BuyerOrderStatus` view) | Order |
| Payment (`PaymentState`) | Payment |
| Escrow (`EscrowState`) | Escrow |
| Shipment (`ShippingState`) | Shipping |
| Call (`CallState`) | Communication |
| Notification (`NotificationState`) | Notification |
| Return, Dispute, Support ticket, Buyer and seller plans | Planned (state enums exist) |

All state transitions must validate the source and target state, write status history, publish a domain event and, for sensitive transitions, write an audit record. The generic machine is in `common.statemachine`; detailed transition tables are in the Sprint LLDs.

---

# 11. Security Controls

## Mandatory Controls

* JWT authentication and RBAC
* Rate limiting (Redis, Admin-managed limits)
* File validation and size limits
* Input sanitization and allow-listed filter keys
* Encryption at rest and in transit
* Audit logging
* Provider secrets only from environment or secret manager, never in the repository

### Account Status Enforcement

| Status | Login | Browse | Buy | Sell |
|---|---|---|---|---|
| ACTIVE | Yes | Yes | Yes | Yes |
| UNDER_REVIEW | Yes | Yes | No | No |
| RESTRICTED | Yes | Limited | No | No |
| SUSPENDED | No | No | No | No |
| BANNED | No | No | No | No |

Pre-activation states (`NEW` through `SIGNUP_PENDING`) allow only the sign-up steps; `CLOSED` allows nothing.

Roles: see Part 6 §4 (JWT carries `USER` today; admin roles and the support roles of Part 8 §14.3 are added with the admin stories).

---

# 12. Deployment Units

## MVP

```text
valuex-backend   (built, Dockerfile, CI)
valuex-ai        (built)
valuex-mobile    (built)
valuex-web       (not started)
valuex-infra     (docs only)
```

## Future

```text
valuex-auth-service, valuex-listing-service, valuex-order-service,
valuex-payment-service, valuex-search-service, valuex-notification-service
```

---

# 13. Implementation Guidelines

### Controller Layer

* Request validation only; no business logic

### Application Layer

* Use case orchestration, transactions, event publishing, ports

### Domain Layer

* Business rules, state machines, domain events

### Repository Layer

* Data access only

### Infrastructure and Adapter Layer

* External integrations, storage, messaging, AI adapters, provider adapters selected by configuration (`mock`, real)

### Cross-cutting

* Logging, metrics, tracing and correlation follow Part 8 (canonical schema, `valuex.` metric names, one exception workflow)
* Code standards: `Documents/CODING_STANDARDS.md`; Checkstyle (Google style) and SonarQube must be clean before a story is pushed

---

# Part 2 Completed

Deliverables:

* Backend Architecture and Module Decomposition (built and planned)
* Service Ownership and ports
* Backend edge design
* Event-Driven Design and Domain Event Catalog
* Transaction Boundaries
* Security Controls
* State Machine Ownership
* Deployment Units

Next Document:

```text
Part 3 – Data Architecture, ERD, PostgreSQL Design, Redis, OpenSearch & Object Storage
```

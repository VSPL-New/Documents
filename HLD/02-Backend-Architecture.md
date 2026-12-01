# ValueX High Level Design (HLD)

# Part 2 – Backend Architecture, Service Decomposition, API Gateway & Event-Driven Design

> **Update (2026-10-25, category taxonomy):** The Listing module owns the taxonomy and metadata tables (see Part 3) and the category, listing-schema and category-assignment APIs (US-006). Admin category, attribute, option and AI-setting endpoints come with US-121. OpenSearch indexing runs from a publication outbox (US-120). A Shipping module wraps Shiprocket behind a partner-neutral interface (US-122). Photo search uses the Vision AI service and OpenSearch for MVP; pgvector is deferred.

**Document Version:** 1.0
**Product:** ValueX
**Backend Stack:** Java 21 + Spring Boot 4.x
**Architecture Style:** Modular Monolith for MVP, Microservice-Ready Boundaries

---

# 1. Backend Architecture Overview

The ValueX backend will initially be implemented as a **Spring Boot Modular Monolith** with strict domain boundaries.

This means:

```text
One deployable backend application
Multiple independent business modules
Clear package boundaries
Shared database initially
Event-driven internal communication
Microservice extraction possible later
```

This approach provides:

* Faster MVP delivery
* Easier debugging
* Simpler deployment
* Strong transactional consistency
* Lower operational overhead
* Clear future scalability path

---

# 2. Backend High-Level Diagram

```mermaid
graph TB
    Mobile[Flutter Mobile App]
    Web[React Web App]
    Admin[React Admin Portal]

    Mobile --> Gateway[API Gateway / Backend Edge]
    Web --> Gateway
    Admin --> Gateway

    Gateway --> Auth[Auth & Identity Module]
    Gateway --> User[User Profile Module]
    Gateway --> Listing[Listing Module]
    Gateway --> Search[Search Module]
    Gateway --> Media[Media Module]
    Gateway --> Plan[Plan & Entitlement Module]
    Gateway --> Communication[Communication Module]
    Gateway --> Negotiation[Negotiation Module]
    Gateway --> Cart[Cart Module]
    Gateway --> Order[Order Module]
    Gateway --> Payment[Payment Module]
    Gateway --> Escrow[Escrow Module]
    Gateway --> Shipping[Shipping Module]
    Gateway --> Return[Return Module]
    Gateway --> Dispute[Dispute Module]
    Gateway --> Rating[Rating Module]
    Gateway --> Support[Support Module]
    Gateway --> Notification[Notification Module]
    Gateway --> Moderation[Moderation Module]
    Gateway --> Audit[Audit Module]

    Listing --> AI[Python AI Services]
    Search --> AI
    Moderation --> AI

    Gateway --> PostgreSQL[(PostgreSQL)]
    Gateway --> Redis[(Redis)]
    Search --> OpenSearch[(OpenSearch)]
    Search --> VectorDB[(pgvector)]
    Media --> ObjectStorage[(Cloudflare R2 + CDN)]
```

---

# 3. Backend Architectural Style

## 3.1 Selected Architecture

### Modular Monolith + AI Services

```text
Spring Boot Modular Monolith
+
Independent Python AI Services
```

### Why This Architecture?

ValueX contains highly transactional business processes:

* Registration
* Listing creation
* Negotiation
* Order processing
* Escrow
* Shipping
* Returns
* Disputes

Using microservices too early would introduce:

* Distributed transactions
* Service discovery
* Message broker complexity
* Additional DevOps burden

without immediate business value.

---

## 3.2 Evolution Strategy

### Phase 1

```text
Flutter
React
Spring Boot Modular Monolith
Python AI Services
```

### Phase 2

Extract:

```text
Search Service
Notification Service
Payment Service
```

### Phase 3

Move toward:

```text
Event-Driven Microservices
```

---

# 4. Backend Module Decomposition

## 4.1 Auth & Identity Module

### Responsibilities

* Mobile OTP (primary registration and login)
* Google Sign-In (optional convenience login)
* Apple Sign-In (optional convenience login)
* Aadhaar identity verification (skippable until first transaction)
* JWT authentication and session management
* One-user-one-account enforcement
* User account lifecycle

### Owns

* users
* user_social_accounts
* identity_verifications
* user_sessions
* device_fingerprints
* account_status_history

### APIs

```http
POST /api/v1/auth/register/initiate
POST /api/v1/auth/register/verify-mobile
POST /api/v1/auth/register/skip-aadhaar
POST /api/v1/auth/aadhaar/initiate
POST /api/v1/auth/aadhaar/verify
POST /api/v1/auth/login
POST /api/v1/auth/social/google
POST /api/v1/auth/social/apple
POST /api/v1/auth/logout
POST /api/v1/auth/token/refresh
GET  /api/v1/auth/me
```

### Critical Rules

* Mobile number is always the account anchor — social login on first use must still verify a mobile number via OTP
* One Aadhaar = One Account (across all states including suspended and banned)
* Aadhaar stored as SHA-256 hash only — never plain text
* Google/Apple identity tokens validated server-side only — never trust client-side claims
* Apple `sub` claim (not email) used as stable Apple account identifier
* Suspended users cannot login
* Banned users cannot transact

---

## 4.2 User Profile Module

### Responsibilities

* Profile management (display name and avatar only; the profile holds no location, date of birth or address)
* Address management (saved addresses with a user-given label, a default address, and address verification for reuse at checkout and listing)
* Saved items
* Language preference (MVP: English default, Hindi)
* Notification preferences
* Payout account management

### Owns

* user_profiles
* addresses
* saved_items
* payout_methods
* notification_preferences

### APIs

```http
GET    /api/v1/users/me
PATCH  /api/v1/users/me
POST   /api/v1/users/me/photo
GET    /api/v1/users/me/addresses
POST   /api/v1/users/me/addresses
POST   /api/v1/addresses/verify
GET    /api/v1/users/me/payout-methods
POST   /api/v1/users/me/payout-methods
```

`GET /api/v1/users/me/addresses` and `POST /api/v1/addresses/verify` (US-108) are implemented. Writing addresses (`POST /api/v1/users/me/addresses`, update, delete) is planned with US-004, US-020 and US-113.

`PATCH /api/v1/users/me` accepts only `displayName`. `GET /api/v1/users/me` returns no city, state, address, pincode or date of birth, and `gender` is `null` when the user did not give one at Sign Up (gender is optional; the neutral default avatar is used).

### Saved Addresses (2026-10-15 design change)

Sign Up (`POST /api/v1/auth/register/complete`) no longer collects state, city, address, landmark, pincode or date of birth; Flyway `V12__drop_signup_address_and_dob.sql` drops `users.date_of_birth`, `address`, `city`, `state` and `pincode` and adds a nullable `addresses.label`. Addresses are saved when a buyer checks out an item for home delivery (US-020) and when a seller posts an item to sell (US-004, pickup address). The first saved address becomes the user's default; the user can pick another saved address or enter a new one and name it (Home, Office or a custom name). Managing addresses is planned as US-113 "My Addresses".

### Profile Hub Badges (US-103)

`GET /api/v1/users/me/menu-summary` returns the profile summary and a `badges` map. Each domain module adds its own count by implementing the `ProfileMenuBadgeProvider` SPI (`menuKey()`, `badgeCount(userId)`), so this module never reads another module's tables. Badge keys in use or planned: `MY_ORDERS`, `INCOMING_ORDERS` (Order module, US-112), `OFFERS`, `NOTIFICATIONS`, `SUPPORT_TICKETS`.

---

## 4.3 Listing Module

### Responsibilities

* Listing creation
* Image uploads
* Category assignment
* Listing plans
* Moderation state management
* Listing lifecycle

### Owns

* listings
* listing_images
* categories, attribute_definitions, attribute_options, metadata_profiles, metadata_profile_attributes, profile_attribute_options, category_metadata_profiles
* listing_attribute_values, listing_attribute_option_values
* taxonomy_import_log
* listing_plans
* listing_status_history

### APIs

```http
POST   /api/v1/listings
POST   /api/v1/listings/{id}/images
POST   /api/v1/listings/{id}/submit
PATCH  /api/v1/listings/{id}
DELETE /api/v1/listings/{id}
POST   /api/v1/listings/{id}/publish
PUT    /api/v1/listings/{id}/category
GET    /api/v1/categories/children
GET    /api/v1/categories/search
GET    /api/v1/categories/{code}/listing-schema
```

### Critical Rules

* Listing cannot publish without plan
* Trust & Safety review required
* Active listings cannot be deleted when linked to active orders

---

## 4.4 Search Module

### Responsibilities

* Keyword search
* Filters
* Saved searches
* Listing indexing
* Visual search routing

### Owns

* saved_searches
* search_index_outbox
* home_promos
* OpenSearch indexes

### APIs

```http
GET  /api/v1/search/listings
POST /api/v1/search/saved
GET  /api/v1/search/saved
PATCH /api/v1/search/saved/{id}
DELETE /api/v1/search/saved/{id}
GET  /api/v1/home/featured
GET  /api/v1/home/promos
POST /api/v1/search/photo
```

Photo search is orchestrated by Spring Boot: account-state, entitlement/quota and rate-limit checks happen before a temporary private query image is passed to the Vision AI service (valuex-ai), which returns category candidates and attributes. A query builder turns them into OpenSearch filters and boosts, with relaxation when results are few; PostgreSQL remains authoritative for listing eligibility. No image embeddings or pgvector in MVP (deferred).

---

## 4.4.1 Media Module

### Responsibilities

* Vendor-neutral object storage abstraction
* Cloudflare R2 upload/download authorization
* Media metadata and lifecycle states
* Image derivative generation coordination
* Private evidence access control
* Photo-search temporary input lifecycle

### Owns

* media_assets
* media_variants

### APIs

```http
POST   /api/v1/media/uploads
POST   /api/v1/media/{id}/complete
GET    /api/v1/media/{id}
DELETE /api/v1/media/{id}
POST   /api/v1/media/{id}/access
```

### Critical Rules

* Clients never receive permanent storage credentials
* Signed upload/download URLs are short-lived and never persisted as canonical values
* Business modules reference media IDs, not provider-specific URLs
* Evidence and photo-search inputs are private by default

---

## 4.5 Plan & Entitlement Module

### Responsibilities

* Buyer subscriptions
* Seller listing plans
* Feature access control
* Entitlement validation
* Usage quota tracking

### Owns

* plans
* subscriptions
* entitlements
* feature_usage

### APIs

```http
GET  /api/v1/plans/buyer
GET  /api/v1/plans/seller
POST /api/v1/subscriptions
GET  /api/v1/entitlements
POST /api/v1/entitlements/check
```

---

## 4.6 Communication Module

### Responsibilities

* Chat
* Voice calls (in-app, app to app, on LiveKit)
* Video calls (in-app, app to app, on LiveKit)
* Communication history

> **Update (2026-11-22, Sprint 4 LLD, decisions D4, D5, D19, D24):** One table, `call_sessions`, replaces `call_logs` and `video_sessions`. No phone network or telephony is used and no audio, video or text of a call is recorded or stored: call transcripts (`call_transcript_segments`) are deferred beyond the MVP.

### Owns

* chat_threads
* chat_messages
* call_sessions (was call_logs and video_sessions)
* call_events

### APIs

```http
POST /api/v1/chats
GET  /api/v1/chats
POST /api/v1/chats/{id}/messages

POST /api/v1/calls/voice
POST /api/v1/calls/video
```

### Realtime

```text
/ws/chat
/ws/notifications
```

---

## 4.7 Negotiation Module

### Responsibilities

* Offers
* Counter offers
* Acceptance
* Expiry
* Price locking

### Owns

* negotiations
* offers
* offer_status_history

### APIs

```http
POST /api/v1/listings/{id}/offers
POST /api/v1/offers/{id}/accept
POST /api/v1/offers/{id}/reject
POST /api/v1/offers/{id}/counter
```

---

## 4.8 Cart Module

### Responsibilities

* Cart creation
* Cart validation
* Multi-seller grouping

### Owns

* carts
* cart_items

### APIs

```http
GET    /api/v1/cart
POST   /api/v1/cart/items
DELETE /api/v1/cart/items/{id}
POST   /api/v1/cart/checkout
```

---

## 4.9 Order Module

### Responsibilities

* Order creation: one order per cart item, so one consolidated payment can create several orders, each with its own order number, escrow, delivery and refund
* Order lifecycle
* Order history
* Cancellation
* Seller fulfilment queue (Incoming Orders): the seller's open orders grouped as New, Packing, Scheduled and Shipped, with the next allowed action per order, and the New-order count for the Profile hub badge

### Owns

* orders
* order_items
* order_status_history

### APIs

```http
POST /api/v1/orders
GET  /api/v1/orders
GET  /api/v1/orders/{id}
POST /api/v1/orders/{id}/cancel
POST /api/v1/orders/{id}/confirm-receipt
```

### Seller Fulfilment APIs (US-112)

```http
GET  /api/v1/seller/orders
GET  /api/v1/seller/orders/summary
POST /api/v1/seller/orders/{orderId}/start-packing
```

The queue is a read model over `orders` and the US-090 lifecycle state. The server maps order states to the four buckets and decides which actions a card offers, so the mobile app does not hold the state machine. Packing proof, pickup scheduling and seller cancellation stay in their own stories (US-026, US-027, US-059). The module contributes an `INCOMING_ORDERS` count (orders in the New state) to the Profile menu summary through the `ProfileMenuBadgeProvider` SPI (US-103, see §4.2 and LLD Sprint 1 §8.2) and publishes the new-order event that the Notification module turns into a push (US-077).

---

## 4.10 Payment Module

### Responsibilities

* Payment initiation
* Gateway integration
* Payment retries
* Refund initiation

### Owns

* payments
* payment_attempts
* refunds

### APIs

```http
POST /api/v1/checkouts
POST /api/v1/checkouts/{id}/payment
POST /api/v1/checkouts/{id}/confirm
POST /api/v1/webhooks/payment
```

> **Updated (2026-11-30, US-021):** a payment here always belongs to a checkout, so `POST /payments/initiate` and `POST /payments/{id}/retry` became `POST /checkouts` (start) and `POST /checkouts/{id}/payment` (first try and every retry). See Sprint 5 LLD Part E.
>
> **Updated (2026-12-01, US-022):** `POST /checkouts/{id}/confirm` confirms a checkout whose lines are all Pay at Pickup (nothing is paid online; the orders are made without escrow). See Sprint 5 LLD Part F.

---

## 4.11 Escrow Module

### Responsibilities

* Escrow creation
* Escrow hold
* Escrow release
* Admin hold
* Seller payout

### Owns

* escrow_accounts
* escrow_ledger
* payouts

### APIs

```http
POST /api/v1/escrow/create
POST /api/v1/escrow/{id}/release
POST /api/v1/escrow/{id}/refund
```

---

## 4.12 Shipping Module

### Responsibilities

* Pickup scheduling
* Logistics integration
* Tracking
* Reverse logistics

### Owns

* shipments
* shipment_events
* logistics_requests

> **Update (2026-11-28, US-122 built):** `logistics_requests` is not created; calls to the partner are traced by logs and metrics (`shipping.partner.call`, `shipping.booking`) and their results are saved on the shipment. The shipping module also owns `pickup_locations`. The booking and the partner events run as jobs (`ShipmentBookingJob`, `ShipmentEventJob`, `ShipmentTrackingPollJob`, `ShipmentEventRetentionJob`), and `POST /api/v1/webhooks/logistics` receives the partner's events. See Sprint 6 LLD C.14.

### APIs

```http
POST /api/v1/shipments
POST /api/v1/shipments/{id}/pickup
GET  /api/v1/shipments/{id}/tracking
```

---

## 4.13 Return Module

### Responsibilities

* Return requests
* Return approval
* Seller inspection
* Reverse shipping

### Owns

* returns
* return_events
* return_evidence

### APIs

```http
POST /api/v1/orders/{id}/returns
POST /api/v1/returns/{id}/approve
POST /api/v1/returns/{id}/reject
```

---

## 4.14 Dispute Module

### Responsibilities

* Dispute creation
* Evidence management
* Resolution workflow

### Owns

* disputes
* dispute_evidence
* dispute_decisions

### APIs

```http
POST /api/v1/disputes
POST /api/v1/disputes/{id}/evidence
POST /api/v1/admin/disputes/{id}/decision
```

---

## 4.15 Rating Module

### Responsibilities

* Buyer ratings
* Seller ratings
* Aggregated ratings

### APIs

```http
POST /api/v1/orders/{id}/ratings/seller
POST /api/v1/orders/{id}/ratings/buyer
```

---

## 4.16 Support Module

### Responsibilities

* Support tickets
* AI bot escalation
* Human support workflows

### APIs

```http
POST /api/v1/support/tickets
GET  /api/v1/support/tickets
POST /api/v1/support/tickets/{id}/messages
```

---

## 4.17 Notification Module

### Responsibilities

* Push notifications
* SMS
* Email
* WhatsApp

### APIs

```http
GET  /api/v1/notifications
PATCH /api/v1/notifications/{id}/read
```

---

## 4.18 Moderation Module

### Responsibilities

* User moderation
* Listing moderation
* Fraud investigations

### APIs

```http
GET  /api/v1/admin/users
POST /api/v1/admin/users/{id}/suspend

GET  /api/v1/admin/listings/review
POST /api/v1/admin/listings/{id}/approve
POST /api/v1/admin/listings/{id}/reject
```

---

## 4.19 Audit Module

### Responsibilities

* Immutable audit logs
* Compliance reporting
* Admin activity tracking

### Critical Logged Events

* Registration
* Aadhaar verification
* Listing publication
* Payment
* Refund
* Dispute decisions
* Account suspension

---

# 5. Spring Boot Package Structure

```text
com.valuex

├── common
│   ├── config
│   ├── security
│   ├── audit
│   ├── events
│   └── utils

├── auth
├── user
├── listing
├── search
├── plans
├── communication
├── negotiation
├── cart
├── order
├── payment
├── escrow
├── shipping
├── returns
├── dispute
├── rating
├── support
├── notification
├── moderation
└── admin
```

---

# 6. API Gateway Design

## Responsibilities

* JWT validation
* Rate limiting
* Request logging
* Correlation IDs
* Version routing
* Request tracing

### Headers

```http
Authorization: Bearer <token>
X-Correlation-Id: <uuid>
X-App-Version: 1.0.0
```

---

# 7. API Standards

## Base URL

```http
/api/v1
```

### Success Response

```json
{
  "success": true,
  "data": {},
  "metadata": {
    "requestId": "uuid"
  }
}
```

### Error Response

```json
{
  "success": false,
  "error": {
    "code": "ERROR_INVALID_OTP",
    "message": "Invalid OTP"
  }
}
```

---

# 8. Event-Driven Architecture

## MVP Strategy

```text
Spring Application Events
+
Transactional Outbox Pattern
```

## Scale Strategy

```text
Kafka
```

or

```text
RabbitMQ
```

---

## Core Domain Events

### User Events

```text
UserRegistered
OtpVerified
AadhaarVerified
UserActivated
UserSuspended
UserBanned
```

### Listing Events

```text
ListingCreated
ListingPublished
ListingRejected
ListingExpired
```

### Order Events

```text
OrderCreated
OrderCancelled
OrderCompleted
```

### Payment Events

```text
PaymentSucceeded
PaymentFailed
EscrowCreated
EscrowReleased
RefundProcessed
```

### Shipping Events

```text
PickupScheduled
ItemPickedUp
ShipmentDelivered
ShipmentLost
```

### Dispute Events

```text
DisputeCreated
EvidenceSubmitted
DisputeResolved
```

---

# 9. Transaction Boundaries

## Strong Consistency Required

* Registration
* Aadhaar verification
* Order creation
* Payment processing
* Escrow ledger updates
* Refunds

## Eventual Consistency Allowed

* Notifications
* Search indexing
* Analytics
* AI processing

---

# 10. State Machine Ownership

| Lifecycle      | Owner Module |
| -------------- | ------------ |
| User           | Auth         |
| Listing        | Listing      |
| Search         | Search       |
| Negotiation    | Negotiation  |
| Cart           | Cart         |
| Order          | Order        |
| Payment        | Payment      |
| Escrow         | Escrow       |
| Shipping       | Shipping     |
| Return         | Return       |
| Dispute        | Dispute      |
| Support Ticket | Support      |
| Subscription   | Plans        |

All state transitions must:

* Validate source state
* Validate target state
* Write audit record
* Publish domain event
* Store status history

---

# 11. Security Controls

## Mandatory Controls

* JWT authentication
* RBAC
* Rate limiting
* File validation
* Input sanitization
* Encryption at rest
* Encryption in transit
* Audit logging

### Account Status Enforcement

| Status       | Login | Browse  | Buy | Sell |
| ------------ | ----- | ------- | --- | ---- |
| ACTIVE       | Yes   | Yes     | Yes | Yes  |
| UNDER_REVIEW | Yes   | Yes     | No  | No   |
| RESTRICTED   | Yes   | Limited | No  | No   |
| SUSPENDED    | No    | No      | No  | No   |
| BANNED       | No    | No      | No  | No   |

---

# 12. Deployment Units

## MVP

```text
valuex-backend
valuex-ai
valuex-web
valuex-mobile
```

## Future

```text
valuex-auth-service
valuex-listing-service
valuex-order-service
valuex-payment-service
valuex-search-service
valuex-notification-service
```

---

# 13. Implementation Guidelines

### Controller Layer

* Request validation only
* No business logic

### Application Layer

* Use case orchestration
* Transactions
* Event publishing

### Domain Layer

* Business rules
* State machines
* Domain events

### Repository Layer

* Data access only

### Infrastructure Layer

* External integrations
* Storage
* Messaging
* AI adapters

---

# Part 2 Completed

Deliverables:

* Backend Architecture
* Module Decomposition
* Service Ownership
* API Gateway Design
* Event-Driven Design
* Domain Event Catalog
* Transaction Boundaries
* Security Controls
* State Machine Ownership
* Deployment Units

Next Document:

```text
Part 3 – Data Architecture, ERD, PostgreSQL Design, Redis, OpenSearch, pgvector & Object Storage
```

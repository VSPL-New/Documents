# ValueX High Level Design (HLD)

# Part 3 – Data Architecture, ERD, PostgreSQL Design, Redis, OpenSearch, pgvector & Object Storage

> **Revision 1.1 (2026-12-06), reconciled with the 59 built Flyway migrations (V1 to V59).** Table definitions below show the built shape (abbreviated where the Sprint LLD holds the full DDL); tables that do not exist yet are marked **Planned**. Redis keys are the built ones. The 2026-10-25 taxonomy note is folded in: the taxonomy and metadata tables are in Sprint 2 LLD Part C (a listing has one L3 category; common fields stay as listing columns; other details are typed attribute values). pgvector and `listing_image_embeddings` are deferred (not in MVP). Observability data (logs, traces, metrics, analytics, replay) is not stored in these databases; see Part 8.

**Document Version:** 1.1
**Product:** ValueX
**Database:** PostgreSQL 16
**Cache:** Redis 7
**Search:** OpenSearch 2.x
**Vector Search:** pgvector (deferred)
**Object Storage:** Amazon S3 with CloudFront, through a vendor-neutral S3-compatible abstraction (decided 2026-12-07; adapter `S3ObjectStorageAdapter`, US-135)

---

# 1. Data Architecture Overview

ValueX requires multiple storage technologies because a single database is not suitable for all workloads.

## Storage Strategy

| Data Type                | Storage           |
| ------------------------ | ----------------- |
| Transactional Data       | PostgreSQL        |
| User sessions and refresh-token hashes | PostgreSQL (`user_sessions`) |
| Rate limits, OTP attempts, realtime tickets, fan-out, presence, short caches | Redis |
| Search Index             | OpenSearch (rebuildable from PostgreSQL) |
| Visual Search Embeddings | Deferred (pgvector later, if needed) |
| Images (listing, proof, chat) | Amazon S3 + CloudFront |
| Buyer photo-search image | Not stored (held in memory for the request) |
| Audit Logs               | PostgreSQL (`audit_logs`, history tables) |
| Notifications            | PostgreSQL (`notifications`, `device_tokens`) |
| Business metrics (MVP)   | Computed from PostgreSQL; operational metrics go to CloudWatch (Part 8) |
| Logs, traces, product analytics, session replay, crash reports | CloudWatch, X-Ray, PostHog, Firebase Crashlytics (Part 8); never PostgreSQL |

---

## High Level Data Architecture

```mermaid
graph TB

Mobile[Flutter App]
Web[React App]
Admin[Admin Portal]

Backend[Spring Boot Backend]

Mobile --> Backend
Web --> Backend
Admin --> Backend

Backend --> PostgreSQL[(PostgreSQL)]

Backend --> Redis[(Redis)]

Backend --> OpenSearch[(OpenSearch)]

Backend --> Storage[(Amazon S3 + CloudFront)]

AI[valuex-ai]

Backend --> AI
AI --> Backend
```

valuex-ai has **no database of its own**. It receives images and text from the backend, and reads taxonomy data and short-lived media read access from the backend over the internal `/internal/v1/**` API (API key). It does not read PostgreSQL, object storage or pgvector directly. (The first design had AI reading pgvector, object storage and PostgreSQL.)

---

# 2. Database Design Principles

## Primary Principles

### ACID Transactions

Required for:

* registration
* orders
* payments
* escrow
* refunds
* disputes

Therefore:

```text
PostgreSQL = Source of Truth
```

---

### Eventual Consistency

Allowed for:

* notifications
* search indexing
* analytics
* AI enrichment

---

### Immutable Financial Records

Financial data must never be updated.

Examples:

```text
escrow_ledger
payment_events
refund_events
audit_logs
```

Only append.

---

# 3. High Level ERD

```mermaid
erDiagram

USER ||--o{ LISTING : creates
USER ||--o{ ORDER : places
USER ||--o{ ORDER : fulfils
USER ||--o{ RATING : gives
USER ||--o{ CHAT_THREAD : participates

LISTING ||--o{ LISTING_IMAGE : has
LISTING ||--o{ OFFER : receives
LISTING ||--o{ ORDER_ITEM : purchased

USER ||--o{ CHECKOUT : starts
CHECKOUT ||--o{ CHECKOUT_LINE : has
CHECKOUT ||--o{ PAYMENT : paid_by
CHECKOUT ||--o{ ORDER : creates
ORDER ||--o| ESCROW : protected_by
ORDER ||--o| SHIPMENT : shipped_by
ORDER ||--o{ ORDER_PROOF : has
PAYMENT ||--o{ ESCROW : funds
LISTING ||--o{ NEGOTIATION : receives
LISTING ||--o{ CHAT_THREAD : discussed_in
CHAT_THREAD ||--o{ CALL_SESSION : has

%% Planned (Sprints 7 to 11): DISPUTE, RETURN_REQUEST
ORDER ||--o{ DISPUTE : may_have
RETURN_REQUEST ||--|| ORDER : belongs_to

USER {
 uuid id PK
 string mobile
 string email
 string status
}

LISTING {
 uuid id PK
 uuid seller_id
 string title
 decimal price
 string status
}

ORDER {
 uuid id PK
 uuid buyer_id
 string status
 decimal total_amount
}

PAYMENT {
 uuid id PK
 string reference_type
 uuid reference_id
 string status
 decimal amount
}
```

---

# 4. PostgreSQL Schema Design

## 4.1 Identity Domain

### users (as built; key columns)

```sql
-- V1, V2, V3, V4, V6, V9, V12 (abbreviated)
CREATE TABLE users (
    id UUID PRIMARY KEY,
    mobile VARCHAR(15) UNIQUE NOT NULL,
    email VARCHAR(255),
    email_verified BOOLEAN NOT NULL DEFAULT FALSE,
    email_verified_at TIMESTAMPTZ,
    status user_status NOT NULL,            -- NEW, OTP_PENDING, EMAIL_VERIFICATION_PENDING, IDENTITY_VERIFICATION_PENDING,
                                            -- SIGNUP_PENDING, ACTIVE, UNDER_REVIEW, RESTRICTED, SUSPENDED, BANNED, CLOSED
    display_name VARCHAR(50),
    avatar_id VARCHAR(50) DEFAULT 'avatar-01',   -- fixed avatar list; no uploaded profile photo (V6)
    gender VARCHAR(10),                          -- optional, NULL when not given at Sign Up
    terms_version VARCHAR(50),
    aadhaar_hash VARCHAR(64) UNIQUE,             -- SHA-256 hex only, never the number
    aadhaar_name VARCHAR(255),
    aadhaar_verified BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL
);
```

`users.date_of_birth`, `address`, `city`, `state` and `pincode` were dropped by `V12__drop_signup_address_and_dob.sql` (2026-10-15). The Aadhaar hash is held on `users` for the one-account rule and in `identity_verifications` for the verification record; `aadhaar_verification_attempts` limits attempts.

---

### identity_verifications

```sql
CREATE TABLE identity_verifications (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id),
    aadhaar_hash VARCHAR(512) UNIQUE,
    verification_status VARCHAR(50) NOT NULL DEFAULT 'PENDING',
    verified_at TIMESTAMP,
    created_at TIMESTAMP NOT NULL
);
```

---

### user_sessions

```sql
-- V1 created it; V7 reshaped it for session management (US-104, US-105)
CREATE TABLE user_sessions (
    id UUID PRIMARY KEY,                 -- the access and refresh token jti
    user_id UUID NOT NULL REFERENCES users(id),
    refresh_token_hash VARCHAR(64) NOT NULL,   -- hash of the current refresh token, replaced on every refresh
    device_info VARCHAR(255),
    ip_address VARCHAR(50),
    last_active_at TIMESTAMPTZ NOT NULL,
    revoked_at TIMESTAMPTZ,
    revoked_reason VARCHAR(100),
    created_at TIMESTAMP NOT NULL
);
```

Refresh tokens are single use: each refresh rotates `refresh_token_hash`, and a session can be revoked at any time. Refresh tokens are **not** stored in Redis (the first design said they were).

Also built: `user_social_accounts` (Google), `account_status_history`, `aadhaar_verification_attempts`, `contact_change_attempts` (email and mobile change limits). Not created: `device_fingerprints` (planned with fraud controls).

---

# 4.2 User Profile Domain

There is no separate `user_profiles` table: the profile (display name, avatar, optional gender, language when stored) lives on `users`. The profile holds no location, address or date of birth.

### addresses

```sql
CREATE TABLE addresses (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id),
    label VARCHAR(50),
    address_line1 TEXT,
    city VARCHAR(100),
    state VARCHAR(100),
    pincode VARCHAR(10),
    is_default BOOLEAN
    -- plus landmark, verification outcome and review fields (V11, V12, US-108, US-113)
);
```

`label` is nullable and holds the user's name for the address (Home, Office or a custom name). Sign Up does not fill this table. Rows are created when a buyer checks out for home delivery (US-020), when a seller posts an item (US-004, pickup address) and from My Addresses (US-113); the first saved address becomes the default. The city of the pickup address chosen when posting becomes `listings.seller_location`, `NULL` on a new draft. Pickup locations registered with the courier are bound to seller addresses in `pickup_locations` (shipping module).

### payout_methods (Planned, US-072 and US-133)

```sql
CREATE TABLE payout_methods (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    type VARCHAR(20),
    account_number_encrypted TEXT,
    ifsc VARCHAR(20),
    upi_id VARCHAR(255),
    is_primary BOOLEAN
);
```

Not created yet. The provider for bank-account and UPI verification is not chosen (`PayoutVerificationPort`, Sprint 5 LLD Part K).

---

# 4.3 Listing Domain

### listings

```sql
CREATE TABLE listings (
    id UUID PRIMARY KEY,
    seller_id UUID NOT NULL,
    title VARCHAR(255),
    description TEXT,
    condition VARCHAR(50),
    price NUMERIC(12,2),
    status VARCHAR(50),
    plan_type VARCHAR(50),
    expires_at TIMESTAMP,
    created_at TIMESTAMP
);
```

---

### listing_images

```sql
-- V10: a listing image points at a media asset; it never stores a URL
CREATE TABLE listing_images (
    id UUID PRIMARY KEY,
    listing_id UUID NOT NULL,
    media_asset_id UUID NOT NULL REFERENCES media_assets(id),   -- variants live in media_variants (thumbnail, card, detail, zoom)
    sort_order INTEGER
);
```

Delivery URLs are built at read time from the media id and the variant.

---

### categories and metadata (US-006)

```sql
CREATE TABLE categories (
    id UUID PRIMARY KEY,
    parent_id UUID REFERENCES categories(id),
    code VARCHAR(120) NOT NULL UNIQUE,     -- immutable once used
    name VARCHAR(180) NOT NULL,
    slug VARCHAR(180) NOT NULL,
    level SMALLINT NOT NULL,               -- 1 = L1, 2 = L2, 3 = L3
    marketplace_status VARCHAR(20),        -- ALLOWED | CONDITIONAL
    admin_enabled BOOLEAN NOT NULL DEFAULT TRUE,
    ui_popular BOOLEAN NOT NULL DEFAULT FALSE,
    ui_rank INTEGER
);
-- attribute_definitions, attribute_options, metadata_profiles, metadata_profile_attributes,
-- profile_attribute_options, category_metadata_profiles,
-- listing_attribute_values, listing_attribute_option_values, taxonomy_import_log:
-- full DDL in the Sprint 2 LLD, Part C.3
```

A listing points to one enabled L3 category (`listings.category_id`). Taxonomy changes are made by the importer (CSV seed) and by Admins (US-121); category codes are never changed.

---

### listing_status_history

```sql
CREATE TABLE listing_status_history (
    id UUID PRIMARY KEY,
    listing_id UUID,
    from_status VARCHAR(50),
    to_status VARCHAR(50),
    changed_at TIMESTAMP
);
```

---

# 4.4 Negotiation Domain

Built (Sprint 4, V36 to V39): `negotiations`, `offers`, `negotiation_status_history`, `price_agreements`. A negotiation belongs to one buyer, one seller and one listing; offers and counter offers are rows with a status (`OfferStatus`: `PENDING`, `SUPERSEDED`, `ACCEPTED`, `REJECTED`, and others); an accepted offer creates a **price agreement** that locks the price for that buyer for a limited time (used by the cart and Buy Now); expiry and warning jobs move negotiations on (`NegotiationExpiryJob`, `AgreementExpiryJob`). Buy Now (V39, US-068) is stored with the negotiation tables.

```sql
CREATE TABLE negotiations (
    id UUID PRIMARY KEY,
    listing_id UUID, buyer_id UUID, seller_id UUID,
    status VARCHAR(50), expires_at TIMESTAMPTZ
);

CREATE TABLE offers (
    id UUID PRIMARY KEY,
    negotiation_id UUID, offered_by UUID,
    offer_amount NUMERIC(12,2), status VARCHAR(50), created_at TIMESTAMPTZ
);
```

Column-level DDL: Sprint 4 LLD.

---

# 4.5 Cart and Checkout Domain

### carts, cart_items (V41, V42)

```sql
CREATE TABLE carts (id UUID PRIMARY KEY, buyer_id UUID UNIQUE);

CREATE TABLE cart_items (
    id UUID PRIMARY KEY,
    cart_id UUID, listing_id UUID,
    negotiated_price NUMERIC(12,2),          -- from the price agreement, if any
    delivery_mode VARCHAR(20),               -- DELIVERY or SELF_PICKUP (V42)
    shipping_courier_id VARCHAR(50), shipping_courier_name VARCHAR(100),   -- buyer-picked courier (V49)
    added_at TIMESTAMPTZ
);
```

Expired cart lines are removed by `CartItemExpiryJob`. There is no Redis cart lock.

### checkouts, checkout_lines (V54)

```sql
CREATE TABLE checkouts (
    id UUID PRIMARY KEY,
    buyer_id UUID NOT NULL REFERENCES users(id),
    status VARCHAR(30) NOT NULL,       -- CHECKOUT_STARTED, PAYMENT_PENDING, PAYMENT_FAILED, PAID, PARTIALLY_FULFILLED, EXPIRED, CANCELLED
    items_total NUMERIC(12,2) NOT NULL,
    shipping_total NUMERIC(12,2) NOT NULL DEFAULT 0,
    buyer_fee_total NUMERIC(12,2) NOT NULL DEFAULT 0,     -- always 0 now (Sprint 5 LLD D7)
    grand_total NUMERIC(12,2) NOT NULL,                   -- amount paid online (pay-now lines)
    payment_id UUID REFERENCES payments(id),              -- the latest payment
    attempts_used SMALLINT NOT NULL DEFAULT 0,
    terms_version VARCHAR(20) NOT NULL,
    client_request_id UUID NOT NULL,                      -- idempotency of the start call
    deadline_at TIMESTAMPTZ NOT NULL,
    paid_at TIMESTAMPTZ,
    UNIQUE (buyer_id, client_request_id)
);
```

`checkout_lines` hold one row per cart line with its own status (including `DROPPED`). Each paid line creates its own order (`orders.checkout_id`).

---

# 4.6 Order Domain

### orders

```sql
CREATE TABLE orders (
    id UUID PRIMARY KEY,
    order_number VARCHAR(30) UNIQUE,
    buyer_id UUID,
    seller_id UUID,
    delivery_mode VARCHAR(20),
    status VARCHAR(50),
    total_amount NUMERIC(12,2),
    created_at TIMESTAMP
);
```

`order_number` is the public reference shown to both buyer and seller (US-023, US-112). `delivery_mode` is `DELIVERY` or `SELF_PICKUP` (US-020); the seller's Incoming Orders queue lists both and marks self-pickup orders (US-112). `seller_id` is denormalised from `order_items.seller_id` for that queue.

Each cart item becomes its own order: a consolidated payment for any number of items from any number of sellers creates one order per item, each with its own order number, escrow, delivery and refund (US-019, US-021). So every order has exactly one item and exactly one seller, and `seller_id` is a plain column.

The buyer's confirmation window and completion (US-030, US-031; Sprint 6 LLD I.7 and J.7):
- `confirm_by` is the time the buyer must confirm or report a problem by. It is set on delivery or self-pickup hand-over and read by the auto-confirmation job through the partial index `idx_orders_confirm_due`.
- `confirm_reminded_at` marks the one reminder 48 hours before that time.
- `completed_at` and `confirmed_by` (`BUYER` or `SYSTEM`) record the completion.
- `confirm_idempotency_key` holds the key of the buyer's request that completed the order, so the same request again gets the same answer.

---

### order_items

```sql
CREATE TABLE order_items (
    id UUID PRIMARY KEY,
    order_id UUID,
    listing_id UUID,
    seller_id UUID,
    price NUMERIC(12,2)
);
```

---

### order_status_history

```sql
CREATE TABLE order_status_history (
    id UUID PRIMARY KEY,
    order_id UUID,
    from_status VARCHAR(50),
    to_status VARCHAR(50),
    changed_at TIMESTAMP
);
```

---

# 4.7 Payment Domain

The payment gateway provider is **not decided**. The tables are provider-neutral; `gateway_provider` holds the configured adapter name (`mock` today).

### payments (V19, as built)

```sql
CREATE TABLE payments (
    id UUID PRIMARY KEY,
    reference_type VARCHAR(30) NOT NULL,     -- what is paid for (a checkout; listing plan payments use the same table)
    reference_id UUID NOT NULL,
    payer_user_id UUID NOT NULL REFERENCES users(id),
    amount NUMERIC(12,2) NOT NULL CHECK (amount > 0),
    currency VARCHAR(3) NOT NULL DEFAULT 'INR',
    status VARCHAR(30) NOT NULL DEFAULT 'PAYMENT_INITIATED',   -- PaymentState
    gateway_provider VARCHAR(30),
    gateway_order_id VARCHAR(100),
    gateway_payment_id VARCHAR(100),
    failure_reason VARCHAR(100),
    expires_at TIMESTAMPTZ,
    version BIGINT NOT NULL DEFAULT 0,       -- optimistic locking
    created_at TIMESTAMPTZ NOT NULL, updated_at TIMESTAMPTZ NOT NULL
);
```

The first design linked a payment to one order (`order_id`). A payment now belongs to a **checkout** (`reference_type`/`reference_id`) and one payment can pay for several orders, one per cart line.

Also built: `payment_attempts` (each gateway try), `payment_gateway_events` (every webhook or callback received, for duplicate detection and reconciliation), `payment_refunds` (refund requests and their settlement). Payment rows are updated through a state machine with optimistic locking; financial history is the insert-only ledger below plus the event and refund tables.

---

# 4.8 Escrow Domain

The escrow provider is **not decided**; `escrow_accounts.provider` is `internal` (the platform's own record of the held funds) until a third-party provider is chosen behind `EscrowProviderPort`.

### escrow_accounts (V51, as built)

```sql
CREATE TABLE escrow_accounts (
    id UUID PRIMARY KEY,
    order_id UUID NOT NULL UNIQUE REFERENCES orders(id),
    payment_id UUID NOT NULL REFERENCES payments(id),
    seller_id UUID NOT NULL REFERENCES users(id),
    amount NUMERIC(12,2) NOT NULL,           -- item amount plus shipping held
    fee_amount NUMERIC(12,2) NOT NULL,       -- platform fee, fixed at creation (US-025)
    fee_tax_amount NUMERIC(12,2) NOT NULL DEFAULT 0,
    fee_percent_snapshot NUMERIC(5,2) NOT NULL,
    status VARCHAR(30) NOT NULL,             -- EscrowState: ESCROW_CREATED, ESCROW_HELD, RELEASE_PENDING, RELEASED_TO_SELLER,
                                             -- REFUND_REVIEW, REFUND_APPROVED, REFUND_REJECTED, REFUND_PROCESSED, PARTIAL_RELEASE, ADMIN_HOLD
    provider VARCHAR(30) NOT NULL DEFAULT 'internal',
    provider_reference VARCHAR(100),
    version BIGINT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL, updated_at TIMESTAMPTZ NOT NULL
);
```

### escrow_ledger and escrow_status_history

`escrow_ledger` is insert-only (a database trigger `forbid_ledger_change()` refuses updates and deletes, V46 and V51); `escrow_status_history` records each state change. A scheduled job (`EscrowLedgerReconciliationJob`) checks the ledger against the account.

### Important Rule

```text
Never update ledger rows
Only insert new entries
```

Pay at Pickup orders have no escrow and no fee (V56). Release to the seller (US-024) and payouts are not built.

---

# 4.9 Shipping Domain

Built (V46, V48, V49, V50, V52, V57): `shipments` (one per order: package size, pickup address, date and slot, partner booking ids saved as each step succeeds, tracking and ETA fields, failed-delivery counters), `shipment_status_history`, `shipment_events` and `pickup_locations`.

`shipment_events` holds the raw events of the logistics partner: `partner`, `source` (`WEBHOOK`, `POLL` or `DEV`), `dedupe_key`, `awb`, `shipment_id`, `status_code`, `status_label`, `occurred_at`, `payload` (without personal data), `outcome`, `attempts`, `received_at`, `processed_at`. It is unique on `(partner, dedupe_key)` and kept 180 days (`ShipmentEventRetentionJob`). `logistics_requests` is not created.

Other columns added by the shipping work: `categories.delivery_eligibility`, `shipments.courier_substituted`, `shipping_courier_id` and `shipping_courier_name` on `cart_items` and `orders`, and the packed size on listings (`package_weight_kg`, `package_length_cm`, `package_breadth_cm`, `package_height_cm`). Shipment columns: Sprint 6 LLD B.2.

---

# 4.10 Returns, 4.11 Disputes, 4.13 Ratings, 4.14 Support (Planned)

No tables exist yet (Sprints 7 to 11). The intended tables are unchanged: `return_requests`, `return_events`, `return_evidence`, `disputes`, `dispute_evidence`, `dispute_decisions`, `ratings`, `support_tickets` and ticket messages. Seller reviews are read through the listing module today. The shipment return-to-origin and lost-shipment refunds are built (US-032) without a return request table.

---

# 4.12 Communication Domain

Built (Sprint 4, V34, V35, V43, V44, V32, V33):

| Table | Purpose |
|---|---|
| `chat_threads` | One thread per listing, buyer and seller; per-side `read_seq` and `delivered_seq`, `last_message_*` summary, `last_seq` |
| `chat_messages` | Messages with a sequence number per thread |
| `call_sessions` | One row per call (replaces `call_logs` and `video_sessions`): type, caller, callee, state, LiveKit room name (random), ring and join timestamps, duration, end reason |
| `call_events` | State changes of a call |
| `user_blocks`, `communication_reports` | Block and report |
| `contact_attempts` | Contact attempts (V33) |
| `communication_holds`, `communication_hold_requests` | Holds that keep a thread or call out of retention clean-up (for example after a report) |
| `communication_access_log` | Who (an admin) read which thread or call, and why |
| `chat_image_original_cleanup` | Removal of chat image originals after variants exist |

No audio, video or text of a call is recorded or stored; `call_transcript_segments` is deferred beyond the MVP (Sprint 4 LLD D24).

---

# 4.15 Notification Domain

```sql
CREATE TABLE notifications (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id),
    status notification_status NOT NULL DEFAULT 'EVENT_TRIGGERED',
    event_type VARCHAR(50) NOT NULL,
    title VARCHAR(255) NOT NULL,
    body VARCHAR(1000) NOT NULL,
    deep_link VARCHAR(255),
    priority VARCHAR(20) NOT NULL,
    read BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL, read_at TIMESTAMPTZ
    -- plus template parameters and a de-duplication key (V23)
);
```

`device_tokens` (V40) holds the push tokens per user and device (cleaned by `PushTokenCleanupJob`). Notifications older than 90 days are removed by `NotificationRetentionCleanupJob`. Notification preferences are planned.

---

# 4.16 Audit Domain

### audit_logs

```sql
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY,
    actor_id UUID,
    action VARCHAR(255) NOT NULL,
    entity_type VARCHAR(255),
    entity_id UUID,
    metadata JSONB,
    created_at TIMESTAMP NOT NULL
);
```

Written asynchronously by `AuditLogger` and never updated. Domain history tables are additional audit trails (`order_status_history`, `listing_status_history`, `escrow_ledger`, `account_status_history`, `negotiation_status_history`, `shipment_status_history`, `communication_access_log`). Support-access events of the Support Console (`support.diagnostic_lookup`) are stored here (Part 8 §14.13). Audit data is not application logging: it stays in PostgreSQL regardless of CloudWatch retention (Part 8 §19.2).

### Retention

```text
7 Years Minimum
Immutable
```

---

# 5. Redis Design

## Purpose

Redis is NOT a source of truth.

Used for:

* OTP state for the mock provider and attempt limits
* rate limiting
* realtime fan-out, tickets and presence
* caching (photo-search results, lookups)
* short-lived one-time markers

User sessions and refresh tokens are **not** in Redis; they are rows in PostgreSQL (`user_sessions`, section 4.1). The earlier `session:{userId}` design remains only as a small cache helper (`RedisCacheService`).

---

## Redis Keys (as built)

| Key pattern | Purpose | TTL |
|---|---|---|
| `otp:{mobile}`, `otp:email:{...}` | OTP value for the `mock` provider | 5 minutes (`valuex.otp.expiry-seconds`) |
| `otp_rate:*`, `otp_fail:*` (also `email`, `email_change`, `mobile_change`) | Send and verify attempt limits | 10-minute window |
| `otp_token:{token}` | One-time-use marker for an MSG91 widget access token | 15 minutes |
| `rate:{feature}:{userId or key}` | Per-feature rate limits: `search`, `suggest`, `photo-search`, `saved-search`, `saved-listing`, `offers`, `buy-now`, `agreement-status`, `chat-msg`, `chat-new`, `chat-override`, `contact`, `contact-call`, `call-hb`, `report`, `device-token` | Window of the limit; limits are Admin-managed settings |
| `rt:ticket:{id}`, `rt:ticket-rate:{...}` | Single-use WebSocket tickets and their issue limit | see Sprint 4 LLD (US-130) |
| `rt:u:{userId}` | Per-user realtime fan-out | see Sprint 4 LLD (US-130) |
| `rt:presence:{userId}` | Sorted set of live sessions (online while heard from in the last 90 s) | 120 seconds |
| `presence:user:{userId}` | Support presence context: screen, version, ids (Part 8 §13) | 120 seconds (planned) |
| `photosearch:result:{searchId}` | Cached photo-search candidate pool | see Sprint 13 LLD |
| `cart:added:*` | Notification de-duplication for the seller | see Sprint 5 LLD (US-019) |
| `rtc:webhook:*` | LiveKit webhook de-duplication | see Sprint 4 LLD (US-014) |

The first design's `cart-lock:{listingId}` (15 minutes) is not used. Keys never contain an Aadhaar number, and mobile numbers appear only in the OTP keys that expire in minutes.

---

# 6. OpenSearch Design

## Purpose

Marketplace discovery.

Supports:

* keyword search
* category search
* filtering
* sorting

---

## Listing Index

```json
{
  "listingId": "uuid",
  "status": "PUBLISHED",
  "transactionIntent": "SALE",
  "title": "Apple iPhone 14 128GB Blue",
  "description": "...",
  "searchText": "apple iphone 14 128gb blue smartphone",
  "category": {
    "l1Code": "L1-MOBILES_TABLETS", "l2Code": "L2-MOBILES_TABLETS-MOBILE_PHONES", "l3Code": "CAT-0001",
    "l1Name": "Mobiles & Tablets", "l2Name": "Mobile Phones", "l3Name": "Smartphones"
  },
  "price": 42000,
  "condition": "GOOD",
  "location": { "city": "Pune", "cityKey": "pune", "state": "Maharashtra", "stateKey": "maharashtra", "locality": null },
  "attributes": [
    { "key": "brand", "type": "KEYWORD", "keywordValue": "Apple" },
    { "key": "storage_gb", "type": "INTEGER", "numberValue": 128 }
  ],
  "sellerRating": 4.8,
  "planTier": 2,
  "planBadge": "FEATURED",
  "publishedAt": "2026-10-25T12:00:00Z",
  "expiresAt": "2026-11-24T12:00:00Z",
  "primaryMediaId": "uuid"
}
```

`price` is the normalized listing price (`listing_price_inr`). Real Estate searches always filter on `transactionIntent` before any price range or sort. Attributes are nested typed records to avoid a field-mapping explosion. Addresses, phone numbers, the seller name and the pincode are never indexed. Location is city and state (normalised keys, with aliases such as Bangalore and Bengaluru); the property locality is indexed for Real Estate only; there is no point and no distance ranking (decided 2026-11-09). The plan tier and badge are copied from the plan onto the listing when it is chosen. Photo variants are looked up at read time, not indexed. A disabled category (or any listing under a disabled parent) is excluded at query time. Indexing runs from a PostgreSQL outbox after publication (US-120); the index can always be rebuilt from PostgreSQL. Details: `Documents/LLD/Sprint-3-Discovery-Search-LLD.md` Part A.

---

## Ranking Strategy

The order below is implemented as bounded multipliers on the text score (tier, location, rating, recency), so a paid listing lifts a good match but never turns a weak match into the strongest one. All numbers are Admin-managed settings (Sprint 3 LLD, B.5 and 1.6).

```text
1. Exact match
2. Category relevance
3. Seller rating
4. Plan type boost
5. Recency
```

---

# 7. pgvector Design

> **Deferred (2026-10-25):** not used in MVP. Photo search uses the Vision AI service plus OpenSearch. This section is kept for a later phase, to be introduced only for categories where metadata-only photo search proves insufficient.

## Purpose

Visual search.

Stores image embeddings.

---

### listing_image_embeddings

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE listing_image_embeddings (
    id UUID PRIMARY KEY,
    listing_id UUID NOT NULL,
    media_id UUID NOT NULL,
    model_name VARCHAR(100) NOT NULL,
    model_version VARCHAR(100) NOT NULL,
    embedding_version VARCHAR(100) NOT NULL,
    dimensions INTEGER NOT NULL,
    embedding VECTOR(768) NOT NULL,
    index_status VARCHAR(30) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL,
    UNIQUE(media_id, embedding_version)
);
```

The actual vector dimension is finalized with the selected embedding model. HNSW is the initial approximate-nearest-neighbor index candidate and must be benchmarked against representative marketplace images before production tuning.

---

## Search Flow

```text
Buyer uploads temporary private search image to object storage
 ↓
Python AI generates embedding
 ↓
Nearest-neighbor search in pgvector (topK configured, initially 200-500)
 ↓
Backend validates listing eligibility and applies OpenSearch filters/facets
 ↓
Return calibrated, ranked listing results
```

---

# 8. Object Storage Design

## Storage Provider

```text
Amazon S3 (private buckets)
Amazon CloudFront for active marketplace image delivery
Vendor-neutral S3-compatible Spring Boot abstraction
```

> **Decision (2026-12-07):** S3 and CloudFront replace Cloudflare R2 and the Cloudflare CDN (and the earlier Backblaze B2 review trigger). The adapter is now `S3ObjectStorageAdapter` (US-135): provider `s3`, `r2` accepted as an alias, task role credentials and real S3 when the endpoint is blank.

Business modules depend on a shared `ObjectStoragePort`; provider SDK calls are isolated in media infrastructure adapters. Domain tables store media IDs/object references, never signed URLs or provider-specific identifiers.

---

## Buckets

```text
justqlic-{env}-listing-media
justqlic-{env}-evidence
justqlic-{env}-profile-media
justqlic-{env}-search-input
justqlic-{env}-support-media

{env} = dev | staging | prod
```

Object keys use opaque IDs and must not contain Aadhaar, mobile number, email, bank details, or other PII.

---

## Media Metadata Model

Use reusable media metadata instead of raw URLs in domain tables.

### media_assets

```sql
CREATE TABLE media_assets (
    id UUID PRIMARY KEY,
    owner_type VARCHAR(50) NOT NULL,
    owner_id UUID NOT NULL,
    media_purpose VARCHAR(50) NOT NULL,
    storage_provider VARCHAR(50) NOT NULL,
    bucket VARCHAR(255) NOT NULL,
    object_key TEXT NOT NULL,
    original_filename VARCHAR(255),
    detected_content_type VARCHAR(100),
    size_bytes BIGINT,
    width INTEGER,
    height INTEGER,
    checksum VARCHAR(255),
    perceptual_hash VARCHAR(255),
    status VARCHAR(30) NOT NULL,
    visibility VARCHAR(30) NOT NULL,
    created_by UUID,
    created_at TIMESTAMPTZ NOT NULL,
    processed_at TIMESTAMPTZ,
    retention_until TIMESTAMPTZ,
    deleted_at TIMESTAMPTZ
);
```

Purposes include `LISTING_IMAGE`, `PROFILE_IMAGE`, `SELLER_PRE_SHIPMENT_EVIDENCE`, `BUYER_DELIVERY_EVIDENCE`, `RETURN_EVIDENCE`, `DISPUTE_EVIDENCE`, `PHOTO_SEARCH_INPUT`, and `SUPPORT_ATTACHMENT`.

Statuses: `PENDING_UPLOAD`, `UPLOADED`, `VALIDATING`, `PROCESSING`, `READY`, `REJECTED`, `QUARANTINED`, `DELETION_PENDING`, `DELETED`.

### media_variants

```sql
CREATE TABLE media_variants (
    id UUID PRIMARY KEY,
    media_asset_id UUID NOT NULL REFERENCES media_assets(id),
    variant_type VARCHAR(30) NOT NULL,
    object_key TEXT NOT NULL,
    content_type VARCHAR(100) NOT NULL,
    size_bytes BIGINT,
    width INTEGER,
    height INTEGER,
    created_at TIMESTAMPTZ NOT NULL
);
```

---

## Image Variant Strategy

| Variant | Use | Approx. Dimension | Target Payload |
|---|---|---:|---:|
| Thumbnail | compact grid/search | 200-300 px | 20-50 KB |
| Card | feed/listing card | 500-600 px | 60-120 KB |
| Detail | listing detail | 1000-1200 px | 150-300 KB |
| Zoom | enlarged view | ~1600 px | 300-600 KB |
| Original | evidence/AI/reprocessing | source | not routine delivery |

Preferred delivery negotiation is AVIF, then WebP, then JPEG. Public derivatives strip unnecessary metadata and never expose EXIF geolocation.

---

# 9. Media Retention Policy

| Media               | Retention                         |
| ------------------- | --------------------------------- |
| Active Listing Images | Until listing deletion, subject to order/dispute/investigation holds |
| Seller Proof Images | 2 years                           |
| Buyer Proof Images  | 2 years                           |
| Dispute Evidence    | 7 years                           |
| Photo Search Inputs | Not stored: the buyer's photo is held in memory for the request only (US-039). The interpretation and chips are kept in `photo_search_sessions`, cleaned by `PhotoSearchCleanupJob` |
| Call Transcripts | Deferred beyond the MVP (Sprint 4 LLD, D24): nothing of a call is recorded or stored except its call log |
| Chat Messages       | 6 months                          |
| Call Logs           | 6 months                          |

Deletion is lifecycle-controlled. Listing deletion must not destroy evidence required by an active order, return, dispute, fraud investigation, or retention/legal hold.

---

# 10. Indexing Strategy

## PostgreSQL Indexes

### Users

```sql
CREATE INDEX idx_users_mobile
ON users(mobile);
```

---

### Listings

```sql
CREATE INDEX idx_listing_status
ON listings(status);

CREATE INDEX idx_listing_seller
ON listings(seller_id);
```

---

### Orders

```sql
CREATE INDEX idx_order_buyer
ON orders(buyer_id);

CREATE INDEX idx_order_status
ON orders(status);

-- Seller's Incoming Orders queue and summary counts (US-112)
CREATE INDEX idx_order_seller_status
ON orders(seller_id, status, created_at DESC);
```

---

# 11. Partitioning Strategy

Future Scale:

### Audit Logs

```sql
audit_logs_2026_01
audit_logs_2026_02
audit_logs_2026_03
```

Monthly partitions.

---

### Notifications

Partition by month.

---

### Chat Messages

Partition by thread creation date.

---

# 12. Backup Strategy

> Production target from the AWS Deployment Plan ([JustQlic_AWS_Deployment_Plan_v1.0.md](JustQlic_AWS_Deployment_Plan_v1.0.md)); nothing is provisioned.

## PostgreSQL

```text
Daily automated backups (retention not decided)
Manual snapshot before every release that has a migration
```

---

## Object Storage

```text
Versioned Storage
No cross-region copy
```

---

# 13. Data Security

## Encryption At Rest

* PostgreSQL TDE
* Amazon S3 encryption at rest
* Redis Encryption

---

## Sensitive Data

Protected:

```text
Aadhaar: SHA-256 hash only (never the number or an image)
Bank Account and UPI details: encrypted at rest (Planned, US-072)
Refresh Tokens: stored as a hash in user_sessions (V7), never in clear text
OTP values: Redis only, short TTL, never logged
```

Provider secrets (MSG91, Shiprocket, FCM, LiveKit, AI gateway) come from environment variables or the secret manager, never from tables or the repository.

---

## PII Masking

Logs:

```text
98XXXX1234
ab***@gmail.com
```

---

# 14. Data Retention

| Data          | Retention |
| ------------- | --------- |
| Audit Logs    | 7 Years   |
| Transactions  | 7 Years   |
| Disputes      | 7 Years   |
| Orders        | 7 Years   |
| Messages      | 6 Months  |
| Call Transcripts | None in the MVP (deferred, D24; nothing is recorded or transcribed) |
| Notifications | 90 Days   |
| Shipment partner events | 180 Days |
| Telemetry (logs, traces, replay, presence) | Part 8 §20 (for example application logs 30 days hot; Redis presence 120 seconds) |

---

# 15. Data Recovery Objectives

Production targets (AWS Deployment Plan ([JustQlic_AWS_Deployment_Plan_v1.0.md](JustQlic_AWS_Deployment_Plan_v1.0.md))).

### RPO

```text
24 Hours
```

Maximum data loss.

---

### RTO

```text
4 Hours
```

Maximum recovery time.

---

# 16. Built Schema Inventory (Flyway V1 to V59, 2026-12-06)

| Migrations | Domain | Tables added or reshaped |
|---|---|---|
| V1 | Foundation | users, identity_verifications, user_sessions, audit_logs, listings and base tables |
| V2 to V9, V12 | Identity and profile | Aadhaar and email columns, social accounts, session security, notifications, sign-up fields, avatar, dropped sign-up address and date of birth |
| V10, V11, V13 to V15, V17, V20, V22, V24, V26, V28, V30 | Listing, media, plans | media_assets, media_variants, listing_images, addresses, listing status history, seller plans (`plans`), AI suggestions, plan snapshot, edit history, photo variants, closed outcome, area |
| V16, V18, V21 | Taxonomy, restrictions, review | categories and metadata tables, listing attribute values, restriction policies and terms, moderation checks and appeals, Trust & Safety reviews and appeals |
| V19 | Payments | payments, payment_attempts, payment_gateway_events, payment_refunds |
| V23, V27 | Notifications, home | notification parameters and de-duplication, home_promos |
| V25, V29, V31 | Search | search_index_outbox, saved_searches, saved_listings |
| V32 to V40, V43, V44 | Communication and negotiation | user_blocks, reports, contact_attempts, chat tables, realtime settings, negotiations, offers, price_agreements, buy now, device_tokens, call_sessions, call_events, communication access log |
| V41, V42, V54, V56 | Cart and checkout | carts, cart_items, delivery choice, checkouts, checkout_lines, Pay at Pickup |
| V45, V47, V53, V55, V57 | Orders | orders, order_items, order_status_history, order_proofs, buyer receipt, delivery confirmation, failed delivery |
| V46, V48, V49, V50, V52 | Shipping | shipments, shipment_events, shipment_status_history, delivery eligibility, pickup_locations, pickup scheduling, tracking |
| V51 | Escrow | escrow_accounts, escrow_ledger (insert-only), escrow_status_history |
| V58, V59 | Photo search | photo_search_sessions, photo_search_usage, photo match settings |

Admin-managed settings are rows in `platform_settings`. Planned tables (returns, disputes, ratings, support, subscriptions and entitlements, payouts, notification preferences, device fingerprints) are not created yet.

---

# Part 3 Completed

Deliverables:

* Data Architecture
* ERD
* PostgreSQL Schema Design
* Redis Strategy
* OpenSearch Design
* pgvector Design
* Object Storage Design
* Retention Policies
* Backup & Recovery
* Data Security

Next Document:

```text
Part 4 – AI Architecture, Visual Search, Listing AI, Fraud Detection & AI Operations
```

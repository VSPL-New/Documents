# ValueX High Level Design (HLD)

# Part 3 – Data Architecture, ERD, PostgreSQL Design, Redis, OpenSearch, pgvector & Cloudflare R2 Object Storage

> **Update (2026-10-25, category taxonomy):** `categories` and `listing_categories` below are replaced by the taxonomy and metadata tables defined in `Documents/LLD/Sprint-2-Seller Listing Creation-LLD.md` Part C (a listing has one L3 category; common fields stay as listing columns; other details are typed attribute values). The OpenSearch listing index is updated accordingly. pgvector and `listing_image_embeddings` are deferred (not in MVP).

**Document Version:** 1.0
**Product:** ValueX
**Database:** PostgreSQL 16
**Cache:** Redis 7
**Search:** OpenSearch
**Vector Search:** pgvector
**Object Storage:** Cloudflare R2 Standard through a vendor-neutral S3-compatible abstraction

---

# 1. Data Architecture Overview

ValueX requires multiple storage technologies because a single database is not suitable for all workloads.

## Storage Strategy

| Data Type                | Storage           |
| ------------------------ | ----------------- |
| Transactional Data       | PostgreSQL        |
| Sessions                 | Redis             |
| Search Index             | OpenSearch        |
| Visual Search Embeddings | pgvector          |
| Images & Videos          | Cloudflare R2 + Cloudflare CDN |
| Audit Logs               | PostgreSQL        |
| Notifications            | PostgreSQL        |
| Analytics (MVP)          | PostgreSQL        |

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

Backend --> VectorDB[(pgvector)]

Backend --> Storage[(Cloudflare R2 + CDN)]

AI[Python AI Services]

AI --> VectorDB
AI --> Storage
AI --> PostgreSQL
```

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

ORDER ||--|| PAYMENT : has
ORDER ||--|| ESCROW : protected_by
ORDER ||--|| SHIPMENT : shipped_by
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
 uuid order_id
 string status
 decimal amount
}
```

---

# 4. PostgreSQL Schema Design

## 4.1 Identity Domain

### users

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    mobile VARCHAR(15) UNIQUE NOT NULL,
    email VARCHAR(255),
    status VARCHAR(50) NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
);
```

---

### identity_verifications

```sql
CREATE TABLE identity_verifications (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    aadhaar_hash VARCHAR(512) UNIQUE,
    verification_status VARCHAR(50),
    verified_at TIMESTAMP,
    created_at TIMESTAMP
);
```

---

### user_sessions

```sql
CREATE TABLE user_sessions (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    device_id VARCHAR(255),
    refresh_token_hash VARCHAR(512),
    expires_at TIMESTAMP
);
```

---

# 4.2 User Profile Domain

### user_profiles

```sql
CREATE TABLE user_profiles (
    user_id UUID PRIMARY KEY,
    display_name VARCHAR(100),
    profile_image_url TEXT,
    language_code VARCHAR(10)
);
```

The profile holds no location, address or date of birth. Flyway `V12__drop_signup_address_and_dob.sql` (2026-10-15) dropped `users.date_of_birth`, `address`, `city`, `state` and `pincode`. `users.gender` is optional and stays `NULL` when the user does not give it at Sign Up.

---

### addresses

```sql
CREATE TABLE addresses (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    label VARCHAR(50),
    address_line1 TEXT,
    city VARCHAR(100),
    state VARCHAR(100),
    pincode VARCHAR(10),
    is_default BOOLEAN
);
```

`label` is nullable and holds the user's name for the address (Home, Office or a custom name; added by V12). Sign Up no longer fills this table. Rows are created when a buyer checks out for home delivery (US-020) or a seller posts an item (US-004, pickup address); the first saved address becomes the default. The city of the pickup address chosen when posting becomes `listings.seller_location`, which is `NULL` on a new draft.

---

### payout_methods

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
CREATE TABLE listing_images (
    id UUID PRIMARY KEY,
    listing_id UUID NOT NULL,
    image_url TEXT,
    image_hash VARCHAR(255),
    sort_order INTEGER
);
```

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

### negotiations

```sql
CREATE TABLE negotiations (
    id UUID PRIMARY KEY,
    listing_id UUID,
    buyer_id UUID,
    seller_id UUID,
    status VARCHAR(50),
    expires_at TIMESTAMP
);
```

---

### offers

```sql
CREATE TABLE offers (
    id UUID PRIMARY KEY,
    negotiation_id UUID,
    offered_by UUID,
    offer_amount NUMERIC(12,2),
    status VARCHAR(50),
    created_at TIMESTAMP
);
```

---

# 4.5 Cart Domain

### carts

```sql
CREATE TABLE carts (
    id UUID PRIMARY KEY,
    buyer_id UUID UNIQUE
);
```

---

### cart_items

```sql
CREATE TABLE cart_items (
    id UUID PRIMARY KEY,
    cart_id UUID,
    listing_id UUID,
    negotiated_price NUMERIC(12,2),
    added_at TIMESTAMP
);
```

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

### payments

```sql
CREATE TABLE payments (
    id UUID PRIMARY KEY,
    order_id UUID,
    gateway_order_id VARCHAR(255),
    amount NUMERIC(12,2),
    status VARCHAR(50),
    created_at TIMESTAMP
);
```

---

### payment_attempts

```sql
CREATE TABLE payment_attempts (
    id UUID PRIMARY KEY,
    payment_id UUID,
    gateway_transaction_id VARCHAR(255),
    status VARCHAR(50),
    attempted_at TIMESTAMP
);
```

---

# 4.8 Escrow Domain

### escrow_accounts

```sql
CREATE TABLE escrow_accounts (
    id UUID PRIMARY KEY,
    order_id UUID,
    amount NUMERIC(12,2),
    status VARCHAR(50)
);
```

---

### escrow_ledger

```sql
CREATE TABLE escrow_ledger (
    id UUID PRIMARY KEY,
    escrow_id UUID,
    entry_type VARCHAR(50),
    amount NUMERIC(12,2),
    created_at TIMESTAMP
);
```

### Important Rule

```text
Never update ledger rows
Only insert new entries
```

---

# 4.9 Shipping Domain

### shipments

```sql
CREATE TABLE shipments (
    id UUID PRIMARY KEY,
    order_id UUID,
    logistics_partner VARCHAR(255),
    tracking_number VARCHAR(255),
    status VARCHAR(50)
);
```

---

### shipment_events

> **Update (2026-11-28, US-122 built):** the table holds the raw events of the logistics partner (`partner`, `source` WEBHOOK, POLL or DEV, `dedupe_key`, `awb`, `shipment_id`, `status_code`, `status_label`, `occurred_at`, `payload` without personal data, `outcome`, `attempts`, `received_at`, `processed_at`), unique on `(partner, dedupe_key)`, kept 180 days. New tables and columns of `V48` and `V49`: `categories.delivery_eligibility`, `pickup_locations`, `shipments.courier_substituted`, `shipping_courier_id` and `shipping_courier_name` on `cart_items` and `orders`, and the packed size `listings.package_weight_kg`, `package_length_cm`, `package_breadth_cm`, `package_height_cm`. The shipment's own columns are in Sprint 6 LLD B.2; see C.4 and C.14.

```sql
CREATE TABLE shipment_events (
    id UUID PRIMARY KEY,
    shipment_id UUID,
    status VARCHAR(50),
    event_time TIMESTAMP
);
```

---

# 4.10 Returns Domain

### return_requests

```sql
CREATE TABLE return_requests (
    id UUID PRIMARY KEY,
    order_id UUID,
    reason VARCHAR(255),
    status VARCHAR(50)
);
```

---

# 4.11 Dispute Domain

### disputes

```sql
CREATE TABLE disputes (
    id UUID PRIMARY KEY,
    order_id UUID,
    raised_by UUID,
    status VARCHAR(50),
    created_at TIMESTAMP
);
```

---

### dispute_evidence

```sql
CREATE TABLE dispute_evidence (
    id UUID PRIMARY KEY,
    dispute_id UUID,
    evidence_type VARCHAR(50),
    file_url TEXT
);
```

---

# 4.12 Communication Domain

### chat_threads

```sql
CREATE TABLE chat_threads (
    id UUID PRIMARY KEY,
    buyer_id UUID,
    seller_id UUID,
    listing_id UUID
);
```

---

### chat_messages

```sql
CREATE TABLE chat_messages (
    id UUID PRIMARY KEY,
    thread_id UUID,
    sender_id UUID,
    message TEXT,
    sent_at TIMESTAMP
);
```

---

# 4.13 Rating Domain

### ratings

```sql
CREATE TABLE ratings (
    id UUID PRIMARY KEY,
    order_id UUID,
    reviewer_id UUID,
    reviewee_id UUID,
    rating INTEGER,
    review TEXT
);
```

---

# 4.14 Support Domain

### support_tickets

```sql
CREATE TABLE support_tickets (
    id UUID PRIMARY KEY,
    user_id UUID,
    status VARCHAR(50),
    priority VARCHAR(50)
);
```

---

# 4.15 Notification Domain

### notifications

```sql
CREATE TABLE notifications (
    id UUID PRIMARY KEY,
    user_id UUID,
    channel VARCHAR(50),
    status VARCHAR(50),
    payload JSONB
);
```

---

# 4.16 Audit Domain

### audit_logs

```sql
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY,
    actor_id UUID,
    action VARCHAR(255),
    entity_type VARCHAR(255),
    entity_id UUID,
    metadata JSONB,
    created_at TIMESTAMP
);
```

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

* sessions
* OTP
* caching
* rate limiting
* temporary locks

---

## Redis Keys

### Sessions

```text
session:{userId}
```

TTL:

```text
7 days
```

---

### OTP

```text
otp:{mobile}
```

TTL:

```text
5 minutes
```

---

### Rate Limiting

```text
rate:otp:{mobile}
rate:login:{user}
rate:search:{user}
```

TTL:

```text
1 hour
```

---

### Cart Locks

```text
cart-lock:{listingId}
```

TTL:

```text
15 minutes
```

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
Buyer uploads temporary private search image to R2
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
Cloudflare R2 Standard for MVP and early growth
Cloudflare CDN for active marketplace image delivery
Vendor-neutral S3-compatible Spring Boot abstraction
Backblaze B2 + Cloudflare CDN review trigger at approximately 10-20 TB active media
```

Business modules depend on a shared `ObjectStoragePort`; provider SDK calls are isolated in media infrastructure adapters. Domain tables store media IDs/object references, never signed URLs or provider-specific identifiers.

---

## Buckets

```text
valuex-{env}-listing-media
valuex-{env}-evidence
valuex-{env}-profile-media
valuex-{env}-search-input
valuex-{env}-support-media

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
| Photo Search Inputs | short configurable retention with automatic cleanup |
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

## PostgreSQL

### Full Backup

```text
Daily
```

### Incremental

```text
Every 15 Minutes
```

---

## Object Storage

```text
Versioned Storage
Cross Region Replication
```

---

# 13. Data Security

## Encryption At Rest

* PostgreSQL TDE
* Cloudflare R2 encryption
* Redis Encryption

---

## Sensitive Data

Encrypted:

```text
Aadhaar Hash
Bank Account
UPI Details
Refresh Tokens
```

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

---

# 15. Data Recovery Objectives

### RPO

```text
15 Minutes
```

Maximum data loss.

---

### RTO

```text
2 Hours
```

Maximum recovery time.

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

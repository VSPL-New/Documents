# ValueX High Level Design (HLD)

# Part 4 - AI Architecture, Visual Search, Listing AI, Fraud Detection & AI Operations

> **Revision 1.1 (2026-12-06), reconciled with the built `valuex-ai` and the Sprint 2 and Sprint 13 LLDs.** Built: **Listing AI** (US-005: a tiered model cascade that classifies to the taxonomy and prefills attributes) and **buyer photo analysis** (US-039: category candidates and attributes for photo search). Everything else in this part (fraud scoring, image authenticity, restricted-item AI, support bot) is **Planned** (Sprints 9 and 11); restricted-item checks are rule based and run inside the backend (US-007). **Image embeddings and pgvector (sections 5.3, 5.4 stage 1, 11.2) are deferred.** valuex-ai has no database and is called only by the backend; observability is defined in Part 8 §10, which replaces section 12 below.
>
> Listing AI classifies an item to an L1/L2/L3 taxonomy category in one stage (category codes, never free text) and prefills the attributes of that category's schema that the Metadata Dictionary marks AI-extractable (visible facts only). Confidence thresholds and the AI on/off switch are Admin configuration (US-121, Sprint 10; built defaults in `valuex.ai.*` and `config/ai.yaml`); when AI is off, unavailable or low-confidence the seller enters everything.

**Document Version:** 1.1  
**Product:** ValueX  
**AI Stack:** Python 3.11+, FastAPI, Pydantic v2, httpx  
**Backend Integration:** Java Spring Boot 4.x over internal REST with an API key  
**Vector Search:** deferred (pgvector only if metadata-only photo search proves insufficient)  
**Reference Scope:** PRD v1.3, User Stories v2.0, Sprint Plan v2.0, User Flow v0.2, Sprint 2 LLD Part B, Sprint 13 LLD

---

# 1. AI Architecture Overview

ValueX uses AI to improve listing creation, buyer discovery, fraud detection, moderation, support, and marketplace trust.

AI services are implemented as independent Python services and integrated with the Spring Boot backend through internal REST APIs and asynchronous events.

## Primary AI Capabilities

| AI Capability | Purpose | Status |
|---|---|---|
| Listing AI | Suggest title, category, condition, description, price range, attributes | Built (US-005) |
| Visual Search AI | Buyer photo analysis: category candidates and attributes, then OpenSearch (no embeddings in MVP) | Built (US-039 to US-041) |
| Fraud Detection AI | Score suspicious listings, users, images, and behavior | Planned (Sprint 9) |
| Image Authenticity AI | Detect duplicate, reused, edited, or watermarked images | Planned (Sprint 9) |
| Moderation AI | Detect restricted items and inappropriate content | Rule based in the backend (US-007, built); AI assist planned |
| Support AI Bot | Provide user guidance and escalate complex issues | Planned (Sprint 11) |

---

# 2. AI Platform High-Level Architecture

```mermaid
graph TB
    Mobile[Flutter Mobile App]
    Web[React Web App]
    Backend[Spring Boot Backend]

    Mobile --> Backend
    Web --> Backend

    subgraph valuex-ai - one FastAPI service, built
        AIAPI[FastAPI app: /ai/v1, /health]
        ListingAI[Listing suggestion: model cascade]
        PhotoAI[Photo analysis for search]
        Prep[Image preparation]
    end

    Backend -->|X-Internal-Api-Key| AIAPI
    AIAPI --> ListingAI
    AIAPI --> PhotoAI
    ListingAI --> Prep
    PhotoAI --> Prep
    ListingAI --> Models[Vision model providers, tiers in config/ai.yaml]
    PhotoAI --> Models

    AIAPI -->|internal API key: taxonomy, short-lived media read access| Backend

    Backend --> PostgreSQL[(PostgreSQL)]
    Backend --> OpenSearch[(OpenSearch)]
    Backend --> ObjectStorage[(Amazon S3 Media)]

    Planned[Planned services: fraud, authenticity, moderation AI, support bot]
```

valuex-ai holds no database, no vector store and no object-storage credentials. It never persists images. Fraud, authenticity, moderation and support-bot capabilities are added to the same service first (see section 17).

---

# 3. AI Service Design Principles

## 3.1 AI Must Be Advisory Unless Business Rule Requires Blocking

AI suggestions should not override user control unless platform safety is at risk.

Examples:

| Use Case | AI Output | User Override? |
|---|---|---|
| Listing title suggestion | Suggestion | Yes |
| Category suggestion | Suggestion | Yes, within taxonomy |
| Price suggestion | Suggestion | Yes |
| Restricted item detection | Safety decision | No, unless admin override |
| Watermark detection | Safety decision | Admin override only |
| Fraud score | Risk signal | Admin/system decision |

---

## 3.2 Human-in-the-Loop for Risky Decisions

Manual review is required for:

- high fraud score listings
- borderline restricted items
- duplicate image ambiguity
- watermark disputes
- user account risk review
- return/dispute decisions

---

## 3.3 AI Service Isolation

AI must be isolated from core transaction logic.

Spring Boot remains the source of truth for:

- listings
- orders
- payments
- escrow
- shipping
- disputes
- subscriptions
- user account state

Python AI services return predictions and scores only.

---

# 4. AI Components

## 4.1 AI Gateway API

### Purpose

Single internal entry point for the AI capabilities (one FastAPI application, not a separate gateway process).

### Responsibilities

- authenticate internal backend requests (`X-Internal-Api-Key`, constant-time comparison)
- route requests to the listing and photo services
- standardize AI responses (Pydantic models)
- enforce timeout, retry and fallback rules per model tier
- record inference metadata (model, tier, tokens, estimated cost)

The backend side of the call (`AiGatewayClient`, `AiPhotoGatewayClient`) adds timeouts, retries and **Resilience4j circuit breakers** (settings `valuex.ai.gateway.*`); when the breaker is open the seller enters details manually and photo search shows its unavailable message.

### Tech Stack

```text
Python 3.11+
FastAPI, Pydantic v2, httpx
Uvicorn
Pillow and pillow-heif (image preparation, HEIC)
```

### Built Endpoints

```http
POST /ai/v1/listings/suggest         (internal; Listing AI)
POST /ai/v1/search/photo/analyze     (internal; buyer photo, multipart, held in memory)
GET  /health
```

Clients never call these. The first design's `/ai/v1/images/embed`, `/internal/v1/visual-search`, `/internal/v1/embeddings/images` and `/internal/v1/visual-index/reindex` are deferred with embeddings. `/ai/v1/fraud/*`, `/ai/v1/moderation/*` and `/ai/v1/support/*` are Planned. The `/internal/v1/**` path on the **backend** is a different thing: the endpoints valuex-ai calls (taxonomy and media read access).

---

## 4.2 Listing Intelligence Service

### Related User Stories

- US-005: AI-Assisted Listing Creation
- US-006: Category Taxonomy and Category-driven Item Details
- US-007: Restricted Items Prevention
- US-084: Pre-Publication Trust & Safety Review

### Responsibilities

- identify item from uploaded images
- suggest listing title
- suggest category
- suggest condition
- suggest description
- suggest price range
- identify multiple items in image
- detect unclear images

### Input

```json
{
  "listingId": "uuid",
  "sellerId": "uuid",
  "mediaIds": ["uuid-media-1"],
  "sellerLocation": "Bengaluru",
  "optionalText": "iPhone used 1 year"
}
```

`sellerLocation` is optional and can be `null`: a new draft has no location until the seller picks the pickup address when posting the item, so suggest requests made earlier carry none.

### Output

```json
{
  "categorySuggestions": [
    {
      "categoryCode": "CAT-0001",
      "categoryPath": "Electronics > Mobile Phones",
      "confidence": 0.91
    }
  ],
  "titleSuggestion": "Apple iPhone 13 128GB - Good Condition",
  "conditionSuggestion": "GOOD",
  "descriptionSuggestion": "Used Apple iPhone 13 with visible minor wear...",
  "priceRange": {
    "min": 32000,
    "max": 38000,
    "currency": "INR"
  },
  "warnings": [
    "Minor scratches detected on back panel"
  ]
}
```

`mediaIds` carries between 2 and 10 listing photos (the example above shows one for brevity). valuex-ai fetches each photo through the backend's short-lived media read access, prepares it (resize, HEIC), and never stores it. The exact request and response contract is Sprint 2 LLD Part B.

### Model Sources (built)

- A **model cascade** in `config/ai.yaml`: tiers run cheapest first; a tier's answer is accepted when it is valid, the category is an enabled L3 code and its confidence reaches that tier's threshold, otherwise the next tier runs; the last tier's answer is returned whatever its confidence. Models, providers (through an OpenAI-compatible adapter), order, thresholds, image detail and timeouts are configuration, not code
- A hard overall limit (20 seconds) and per-tier timeouts and retries; a **shadow comparison** mode (off by default) compares the served tier with the strongest tier for quality tracking
- Taxonomy rules: the model sees only enabled L3 codes and the AI-extractable attribute keys of the chosen category (from the backend's internal taxonomy API)
- Token and estimated cost accounting per tier

MVP does not use historical listing data or comparable active listings for price yet.

Scale version may use:

- custom fine-tuned classification model
- price prediction model
- regional demand model

---

# 5. Visual Search Architecture

## 5.1 Related User Stories

- US-038: Buyer Upgrades to Premium
- US-039: Photo-Based Search
- US-040: Visual Search Results Ranking
- US-041: Search Refinement with Filters
- US-096: Premium Subscription Lifecycle

---

## 5.2 Visual Search Flow

> **Updated 2026-12-03 (US-039):** MVP photo search is Vision AI plus OpenSearch. There are no embeddings or pgvector, and the buyer's photo is never stored. Sections 5.3 and 5.4 (stage 1) describe the deferred vector phase. Detail: [Sprint 13 LLD](../LLD/Sprint-13-AI-Photo-Search-LLD.md), A.7.

```mermaid
sequenceDiagram
    participant Buyer
    participant Mobile
    participant Backend
    participant Plan as Entitlement port
    participant DB as PostgreSQL
    participant AI as valuex-ai
    participant Search as OpenSearch

    Buyer->>Mobile: Tap Photo Search, take or pick a photo
    Mobile->>Backend: POST /api/v1/search/photo (multipart)
    Backend->>Plan: Check entitlement
    Backend->>DB: Account state, reserve one search
    Backend->>AI: Analyse the photo (held in memory)
    AI-->>Backend: Category candidates, attributes, flags
    loop Strict to loose until enough live results
        Backend->>Search: Category and attribute query
        Backend->>DB: Eligibility recheck
    end
    Backend->>DB: Store the interpretation and chips (no image)
    Backend-->>Mobile: searchId, chips, results, quota
    Mobile->>Backend: Edit chips or next page (no Vision call, no quota)
```

---

## 5.3 Image Embedding Generation

> **Deferred (2026-10-25):** not used in MVP; photo search uses the Vision AI service plus OpenSearch.

### Listing Image Embeddings

Generated asynchronously when:

- seller listing media processing reaches `MediaAsset.status = READY`
- listing is approved or becomes searchable
- listing image is changed or replaced

### Buyer Query Embedding

Generated when:

- buyer takes photo
- buyer uploads gallery image

### Embedding Model

MVP:

```text
Provider-neutral image embedding provider, initially CLIP-like
```

Vector size:

```text
512 or 768 dimensions
```

Storage:

```text
PostgreSQL pgvector
```

Every embedding stores `model_name`, `model_version`, `embedding_version`, and `dimensions`. Never compare vectors from incompatible embedding spaces.

---

## 5.4 Visual Search Ranking

Photo search uses a two-stage ranking model. Stage 1 retrieves a configured pgvector candidate pool (`topK`, initially benchmarked around 200-500). Stage 2 re-ranks candidates with visual similarity, inferred attributes, listing metadata, filters, seller trust, and availability.

Illustrative ranking formula only:

```text
finalScore =
    visualSimilarity * 0.60
  + categoryMatch    * 0.15
  + brandModelMatch  * 0.10
  + conditionMatch   * 0.05
  + locationScore    * 0.05
  + listingQuality   * 0.03
  + sellerTrust      * 0.02
```

Paid listing promotion must not cause a weak visual result to appear as the strongest organic photo-search match.

### Match Bands

| Calibrated Match Score | Label | Handling |
|---|---|---|
| calibrated high band | Best Match | Show first |
| calibrated middle band | Good Match | Show normally |
| calibrated partial band | Partial Match | Show with label |
| below configured threshold | Low Match | Hide by default unless user broadens search |

Do not expose raw cosine similarity as a user-facing percentage. Match bands must be calibrated on a labeled ValueX evaluation dataset.

---

## 5.5 Photo Search Entitlement Rules

| Buyer Plan | Photo Search Limit | Contact Privilege |
|---|---:|---|
| Basic | 3/day | Chat |
| Smart | 10/day | Chat + Voice |
| Vision | Unlimited (subject to an Admin-set daily cap, `PHOTO_UNLIMITED_DAILY_CAP`) | Chat + Voice + Video |

Entitlement validation is always server-side. Built (US-041): the quota is reserved before the Vision call (`photo_search_usage`) and reported by `GET /api/v1/search/photo/quota`; chip edits, filters and paging use no quota. The buyer plans themselves are Sprint 12, so the plan lookup is a development stub until then (Sprint 13 LLD D13).

---

# 6. Fraud Detection AI

> **Planned (Sprint 9).** Nothing in sections 6, 7 and 9 is built. Section 8.1 describes the restriction list that the built rule-based check applies. Fraud actions and thresholds here follow the Sprint 9 stories; the fraud score thresholds in Part 6 §11 (50, 70, 85) and here (40, 70, 85) differ and will be reconciled by those stories.

## 6.1 Related User Stories

- US-048: Fraud Listing Detection
- US-049: Image Proof Authenticity Validation
- US-050: Daily Listing Limit
- US-051: Progressive Penalties
- US-052: Fraud Score and Velocity Checks
- US-081: Block Transactions for Users Under Investigation
- US-082: Image Watermark Detection

---

## 6.2 Fraud Signal Categories

| Signal Type | Examples |
|---|---|
| Identity | Duplicate Aadhaar attempts, device reuse |
| Listing | Too many listings, unrealistic price, duplicate image |
| Communication | Spam messages, repeated calls, harassment reports |
| Payment | Failed payment spikes, suspicious refund patterns |
| Shipping | Frequent cancellations, wrong item reports |
| Returns | Repeated return abuse |
| Device | Multiple users on same device fingerprint |

---

## 6.3 Fraud Score Model

Fraud score range:

```text
0 - 100
```

| Score | Risk Level | Action |
|---:|---|---|
| 0-39 | Low | Allow |
| 40-69 | Medium | Monitor |
| 70-84 | High | Manual review |
| 85-100 | Critical | Block action / restrict account |

---

## 6.4 Fraud Scoring Flow

```mermaid
graph TB
    Event[User/Listing/Payment Event]
    Backend[Spring Boot Backend]
    FraudAI[Fraud Detection AI]
    Rules[Rules Engine]
    Score[Fraud Score]
    Decision[Decision Engine]

    Event --> Backend
    Backend --> FraudAI
    Backend --> Rules
    FraudAI --> Score
    Rules --> Score
    Score --> Decision
    Decision --> Allow[Allow]
    Decision --> Review[Manual Review]
    Decision --> Block[Block]
```

---

## 6.5 Fraud Actions

| Action | Trigger |
|---|---|
| Allow | Low score |
| Soft warning | Repeated minor signals |
| Manual review | High fraud score |
| Restrict account | Critical score or repeat violation |
| Suspend account | Confirmed violation |
| Ban account | Severe/repeated violation |

---

# 7. Image Authenticity & Watermark Detection

## 7.1 Responsibilities

- detect duplicate images
- detect edited images
- detect watermarks from other platforms
- detect screenshots
- identify reused seller proof images

---

## 7.2 Techniques

| Technique | Purpose |
|---|---|
| Perceptual Hashing | Detect same image after crop/filter |
| EXIF Analysis | Detect suspicious metadata |
| OCR | Detect platform watermark text |
| Logo Detection | Detect known marketplace logos |
| Similarity Embeddings | Detect visually similar reused images |

---

## 7.3 Image Authenticity Flow

```mermaid
sequenceDiagram
    participant Seller
    participant Mobile
    participant Backend
    participant AI
    participant DB

    Seller->>Mobile: Upload image
    Mobile->>Backend: Upload listing image
    Backend->>AI: Check authenticity
    AI->>DB: Compare hash/embedding
    AI-->>Backend: Authenticity result
    Backend-->>Mobile: Accept / Reject / Under Review
```

---

# 8. Restricted Item & Content Moderation AI

## 8.1 Restricted Item Categories

Per the Restrictions sheet (detection by AI and keywords).

**Prohibited (blocked):**

- firearms, ammunition, explosives and weapon parts
- illegal drugs and controlled substances
- prescription medicines and prescription-only medical products
- alcohol, tobacco, nicotine and vaping products
- live animals and wildlife products
- counterfeit, replica and pirated goods
- stolen goods or goods with removed identifying marks
- pornographic material and explicit adult products
- human body parts, fluids and organs
- hazardous chemicals, poisons and radioactive material
- government IDs, bank accounts, SIM identities, credentials and non-transferable tickets
- digital, game and software accounts or keys where transfer is not permitted

**Conditional (compliance popup, seller must agree):** opened cosmetics and hygiene products; food, pet food and consumables; high-value jewellery, luxury watches and collectibles; medical equipment; drones; used helmets, child car seats and safety equipment; large batteries; plants and seeds; real estate.

---

## 8.2 Moderation Sources

AI checks:

- listing title
- listing description
- images
- category selection
- seller history

---

## 8.3 Moderation Decision

| AI Result | Action |
|---|---|
| Safe | Continue |
| Unclear | Manual review |
| Restricted | Block listing |
| Severe violation | Restrict seller |

---

# 9. AI Support Bot Architecture

## 9.1 Related Stories

- US-043: On-Screen AI Bot Assistance
- US-045: Chat with Human Support
- US-074: Track Support Ticket Status
- US-095: Support Ticket Lifecycle

---

## 9.2 Bot Responsibilities

- answer general platform questions
- explain how to list item
- explain shipping/payment status
- guide buyer/seller through common flows
- escalate to human support when required

---

## 9.3 Bot Restrictions

Bot must not:

- decide disputes
- approve refunds
- override account penalties
- disclose another user's private information
- provide legal/financial guarantees

---

## 9.4 Support Bot Flow

```mermaid
sequenceDiagram
    participant User
    participant App
    participant Backend
    participant Bot as AI Support Bot
    participant Support as Support Module

    User->>App: Ask help question
    App->>Backend: Submit question
    Backend->>Bot: Get response
    Bot-->>Backend: Response + confidence

    alt High confidence
        Backend-->>App: Show bot answer
    else Low confidence
        Backend->>Support: Create support ticket
        Backend-->>App: Escalate to human support
    end
```

---

# 10. AI Service APIs

## 10.1 Listing Suggestion API

```http
POST /ai/v1/listings/suggest
```

The backend calls it from `POST /api/v1/listings/{id}/ai-suggestions` and stores the result in `listing_ai_suggestions`; the seller's accept or edit is recorded through the feedback endpoint. Illustrative contract (the built one: Sprint 2 LLD Part B):

### Request

```json
{
  "listingId": "uuid",
  "sellerId": "uuid",
  "mediaIds": ["uuid-media-1", "uuid-media-2"],
  "sellerLocation": "Bengaluru",
  "textHint": "used phone"
}
```

`sellerLocation` is optional and may be `null` before the pickup address is chosen.

### Response

```json
{
  "title": "Apple iPhone 13 128GB",
  "categoryId": "uuid",
  "condition": "GOOD",
  "priceMin": 32000,
  "priceMax": 38000,
  "confidence": 0.89
}
```

---

## 10.2 Photo Analysis API (built) and the deferred Visual Search API

Built:

```http
POST /ai/v1/search/photo/analyze      (multipart: searchId, minSidePx, image; image held in memory, size capped while read)
```

It returns category candidates (L3 codes with confidence), extracted attributes and flags (for example unclear or multiple items), plus the model and inference metadata. It does no listing retrieval: the backend builds the OpenSearch query. `INVALID_IMAGE` (422) is returned for an unreadable photo and 413 for an oversized request. Contract: Sprint 13 LLD A.7 and C.

Deferred with embeddings (kept as the later-phase design):

```http
POST /internal/v1/visual-search
```

### Request

```json
{
  "searchId": "uuid",
  "userId": "uuid",
  "queryMediaId": "uuid-media-query",
  "filters": {
    "priceMin": 1000,
    "priceMax": 50000,
    "location": "Mumbai"
  },
  "topK": 300
}
```

### Response

```json
{
  "results": [
    {
      "listingId": "uuid",
      "mediaId": "uuid-listing-media",
      "rawSimilarity": 0.87,
      "normalizedMatchScore": 0.91,
      "matchLabel": "Best Match"
    }
  ]
}
```

Clients call `POST /api/v1/search/photo` on Spring Boot, never this internal endpoint directly.

---

## 10.3 Fraud Score API

```http
POST /ai/v1/fraud/score
```

### Request

```json
{
  "entityType": "LISTING",
  "entityId": "uuid",
  "signals": {
    "sellerAgeDays": 2,
    "listingCountToday": 8,
    "priceDeviationPercent": 65
  }
}
```

### Response

```json
{
  "fraudScore": 78,
  "riskLevel": "HIGH",
  "recommendedAction": "MANUAL_REVIEW",
  "reasons": [
    "New seller with high listing velocity",
    "Price significantly below comparable items"
  ]
}
```

---

# 11. AI Data Stores

## 11.1 PostgreSQL

valuex-ai does not connect to PostgreSQL. The **backend** stores what the AI returns: `listing_ai_suggestions` and `listing_ai_suggestion_feedback` (built), the interpretation and chips of a photo search in `photo_search_sessions` (built, no image), and later fraud scores and moderation outcomes (Planned).

Stores (backend side):

- AI request metadata and decisions per feature
- fraud scores and moderation outcomes (Planned)
- model version references

---

## 11.2 pgvector

> **Deferred (2026-10-25):** not used in MVP.

Stores:

- listing image embeddings
- query image embeddings if needed for audit/quality analysis

---

## 11.3 Object Storage

Object storage holds listing images, proof images and dispute evidence (Part 3 §8). The buyer's photo-search image is **not** stored anywhere: it is received in memory by the backend and passed on in memory.

valuex-ai does not use object storage directly. For listing photos it asks the backend for short-lived read access to each `mediaId` (`POST /internal/v1/media/read-access`, API key) and reads the bytes through that. Python code must not invent bucket or key conventions or persist signed URLs.

---

## 11.4 Model Store

MVP: there is no model store. Models are external vision APIs reached through the OpenAI-compatible adapter. Tier order, model names, thresholds, prices and timeouts are in `config/ai.yaml`; prompt templates are in code (`prompts.py`, `photo_prompts.py`) and versioned with the service.

Scale options (if custom models are trained):

```text
MLflow Model Registry
```

---

# 12. AI Observability

> **Replaced by Part 8 §10 and §15 (approved observability design, 2026-12-06).** valuex-ai moves from `prometheus_client` metrics at `/metrics` and a custom JSON formatter to OpenTelemetry traces and metrics (`valuex.ai.*`), the canonical JSON log schema with correlation ids propagated from the backend, and Langfuse behind a flag for LLM workflow traces, cost and evaluation (story OBS-US-002). Built today: tier, retry, token, estimated-cost, image and shadow-agreement counters and histograms, and JSON logs that never include images, signed URLs, keys or seller text. The targets and quality metrics below stay.

## 12.1 Metrics

| Metric | Target |
|---|---|
| Listing AI latency | < 5 seconds when the cheapest model is accepted; hard limit 20 seconds (model cascade with retries, see Sprint 2 LLD Part B §6.5) |
| Photo search latency | p95 < 4 seconds from upload to first page (Vision p95 < 3 s); p95 < 800 ms for chip edits, filters and paging (Sprint 13 LLD D10) |
| Fraud score latency | < 500ms p95 (Planned) |
| Moderation latency | < 3 seconds (Planned) |
| AI support response | < 5 seconds (Planned) |

---

## 12.2 Quality Metrics

| AI Feature | Quality Metric |
|---|---|
| Listing AI | Seller acceptance rate of suggestions |
| Price AI | Price correction rate by seller |
| Visual Search | Click-through rate on top 5 results |
| Fraud AI | False positive / false negative rate |
| Moderation AI | Admin override rate |
| Support Bot | Human escalation rate |

---

## 12.3 Logs

Must log:

- request ID
- model version
- input metadata
- output score
- confidence
- decision
- latency
- fallback used or not

Do not log:

- raw Aadhaar
- raw bank details
- private messages beyond moderation-safe excerpts

---

# 13. AI Failure Handling

## 13.1 Listing AI Failure

Fallback:

```text
Allow manual listing entry
```

User message:

```text
Auto-suggestions unavailable. Please enter details manually.
```

---

## 13.2 Photo Search Failure

Fallback:

```text
Show keyword/category search suggestion
```

User message:

```text
Photo search is temporarily unavailable. Try keyword search.
```

---

## 13.3 Fraud AI Failure

Fallback:

```text
Use rule-based fraud engine
```

High-risk actions should not bypass all checks.

---

## 13.4 Support Bot Failure

Fallback:

```text
Create support ticket / show help articles
```

---

# 14. Model Versioning

Every AI response must include:

```json
{
  "modelName": "visual-search-clip",
  "modelVersion": "1.0.0",
  "inferenceId": "uuid"
}
```

This enables:

- auditability
- debugging
- rollback
- A/B testing

---

# 15. AI Security & Privacy

## 15.1 Access Control

AI APIs must be internal-only.

Allowed callers:

- Spring Boot backend
- trusted batch workers
- admin moderation tools through backend only

---

## 15.2 Data Privacy

AI services must:

- avoid storing unnecessary PII
- use signed URLs for media access
- redact sensitive fields before prompt/model calls
- respect data deletion requests
- delete temporary query images according to retention policy

---

## 15.3 Prompt Safety

For LLM-based features:

- no direct user-to-model privileged prompt injection
- system prompts controlled centrally
- output validated before showing to users
- no legal/payment/dispute final decisions by AI alone

---

# 16. AI Deployment Architecture

```mermaid
graph TB
    Backend[valuex-backend] --> LB[Internal load balancer]

    LB --> AI1[valuex-ai instance 1]
    LB --> AI2[valuex-ai instance 2]

    AI1 --> Models[Vision model providers]
    AI2 --> Models
    AI1 --> Backend
    AI2 --> Backend

    AI1 --> OTel[OpenTelemetry collector]
    AI2 --> OTel
```

valuex-ai is stateless: it needs no Redis, database, vector store or storage credentials. The container runs behind an internal load balancer reachable only from the backend. It runs on ECS with Fargate (decided 2026-12-07; US-134). Embedding and fraud workers are added only when those features are built.

---

# 17. AI Deployment Units

## MVP

```text
valuex-ai
```

Contains (built):

- listing AI (model cascade)
- buyer photo analysis for search

Planned in the same service: fraud scoring, moderation assist, support bot adapter. Quality gates: coverage must stay at or above 90% (`fail_under = 90` in `pyproject.toml`), plus model validation for model changes.

---

## Scale Phase

```text
valuex-ai-gateway
valuex-visual-search-service
valuex-fraud-service
valuex-support-bot-service
valuex-embedding-worker
```

---

# 18. AI Operations

## 18.1 Model Evaluation

Run scheduled evaluation for:

- photo search accuracy
- fraud scoring accuracy
- restricted item detection accuracy
- price suggestion deviation

---

## 18.2 Feedback Loops

Collect feedback from:

- seller edits to AI suggestions
- buyer clicks on photo search results
- admin moderation decisions
- dispute outcomes
- support bot escalation outcomes

---

## 18.3 Retraining Triggers

Retrain or adjust models when:

- fraud false negatives increase
- admin override rate > threshold
- photo search CTR drops
- new categories are added
- marketplace inventory changes significantly

---

# 19. AI Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Wrong price suggestion | Seller distrust | Show as suggestion only |
| Wrong category | Poor search quality | Seller can edit |
| False fraud positive | Seller friction | Manual review path |
| Fraud false negative | Buyer loss | Rule engine + evidence capture |
| Photo search poor match | Low premium value | Confidence threshold + fallback |
| AI cost spike | Margin impact | Quotas and caching |
| Model drift | Accuracy decline | Monitoring and retraining |
| Prompt injection | Unsafe outputs | Prompt hardening and validation |

---

# 20. AI Roadmap Alignment with Sprint Plan

| Sprint | AI Scope | Status |
|---|---|---|
| Sprint 2 | AI-assisted listing creation (valuex-ai), restricted item checks (rule based, backend) | Built |
| Sprint 9 | Fraud detection, image authenticity, watermark detection | Planned |
| Sprint 11 | AI bot assistance | Planned |
| Sprint 13 | Premium photo search, visual ranking (Vision AI + OpenSearch) | Built early (US-039 to US-041); buyer plans follow in Sprint 12 |
| Cross-cutting | AI observability: OpenTelemetry, Langfuse (Part 8) | Planned (OBS-US-002) |

---

# Part 4 Completed

Deliverables:

- AI Platform Architecture
- Listing AI Design
- Visual Search Architecture
- Fraud Detection Design
- Image Authenticity Design
- Restricted Item Moderation
- Support Bot Architecture
- AI API Contracts
- AI Observability
- AI Security and Privacy
- AI Deployment Model
- AI Operations

Next Document:

```text
Part 5 - Mobile Architecture (Flutter) and Web Architecture (React)
```

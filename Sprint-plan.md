# ValueX Sprint Plan

Version: 2.0

Sprint Duration: 2 Weeks

---

# Sprint 0 - Foundation & Architecture

## Goal

Establish engineering foundation, repositories, CI/CD, environments, architecture skeletons.

## Repository Ownership

* Backend
* Mobile
* Web
* Infra
* AI

## Stories

| ID     | Story                     | Repo    | SP | Dependency |
| ------ | ------------------------- | ------- | -- | ---------- |
| S0-001 | Backend Project Skeleton  | backend | 5  | None       |
| S0-002 | Flutter Project Setup     | mobile  | 5  | None       |
| S0-003 | Admin Web Setup           | web     | 3  | None       |
| S0-004 | PostgreSQL Setup          | infra   | 3  | None       |
| S0-005 | Redis Setup               | infra   | 2  | None       |
| S0-006 | CI/CD Pipeline            | infra   | 8  | None       |
| S0-007 | OpenAPI Framework         | backend | 5  | S0-001     |
| S0-008 | Lifecycle State Framework | backend | 5  | S0-001     |

## Deferred Follow-ups

- **pgvector extension** — LLD §5.3 lists `CREATE EXTENSION vector` for visual
  search, but stock `postgres:16-alpine` doesn't bundle pgvector. Deferred out
  of S0-004 (not required for the "PostgreSQL accessible" exit criterion).
  Needs a `pgvector/pgvector:pg16` base image (or a custom Dockerfile layer)
  and should be scoped as its own story once a visual-search sprint is planned.

---

# Sprint 1 - Identity & User Management

## Goal

Allow users to register and login via multiple auth methods, verify identity, and manage profiles.

## Stories

| ID     | Story                                       | Repo            | SP | Dependency |
| ------ | ------------------------------------------- | --------------- | -- | ---------- |
| US-001 | User Registration via Mobile OTP            | backend, mobile | 8  | S0-001     |
| US-106 | Mobile OTP Login for Returning Users        | backend, mobile | 5  | US-001     |
| US-107 | Access Token Refresh                        | backend, mobile | 5  | US-106     |
| US-101 | Google Sign-In (Optional Convenience Login) | backend, mobile | 5  | US-001     |
| US-002 | One Account Per User Enforcement            | backend         | 3  | US-001     |
| US-003 | User Profile Management                     | backend, mobile | 5  | US-001     |
| US-103 | Profile Hub / Account Menu Navigation       | backend, mobile | 5  | US-003     |
| US-104 | Account Logout                              | backend, mobile | 2  | US-001     |
| US-105 | Account Security Settings                   | backend, mobile | 5  | US-003     |
| US-077 | Critical Event Notifications                | backend, mobile | 5  | US-001     |
| US-088 | Lifecycle State - User Account              | backend         | 3  | US-001     |
| US-108 | Address Entry with Google Places Autocomplete and Address Verification | backend, mobile | 3 | US-001 |

## Exit Criteria

* Mobile OTP registration and login operational
* Returning users can log back in via mobile OTP without re-registering (US-106)
* Access tokens can be silently refreshed via the refresh token, with rotation and type validation (US-107)
* Google Sign-In functional (optional)
* Apple Sign-In functional (optional)
* Aadhaar onboarding complete (skippable until first transaction)
* User profiles operational
* Profile hub navigation, logout, and account security settings operational (menu items to not-yet-built sections show empty/coming-soon states until their sprints land)
* Address entry component and verification operational (US-108); addresses are first saved from checkout (US-020) and from posting a listing (US-004), not at Sign Up

---

# Sprint 2 - Seller Listing Creation

## Goal

Allow sellers to create and publish listings.

## Stories

| ID     | Story                                 | Repo            | SP | Dependency |
| ------ | ------------------------------------- | --------------- | -- | ---------- |
| US-004 | Create Listing with Photo Capture     | mobile, backend | 8  | US-001     |
| US-114 | Listing Item Details Entry            | backend, mobile | 5  | US-004     |
| US-005 | AI-Assisted Listing Creation          | backend, mobile, AI | 13 | US-004     |
| US-006 | Category Taxonomy and Category-driven Item Details | backend, mobile | 13 | US-004, US-114, US-089 (built before US-005 and US-007) |
| US-007 | Restricted Items Prevention           | backend, AI     | 5  | US-005, US-114 |
| US-089 | Lifecycle State - Listing             | backend         | 5  | US-004     |
| US-084 | Pre-Publication Trust & Safety Review (AI moderation parked 2026-11-08; backend built with AI off) | backend, AI     | 5  | US-007, US-009 (built together) |
| US-078 | Listing Plan Features and Pricing     | backend, mobile | 3  | US-004     |
| US-117 | Payment Gateway Integration           | backend, mobile | 5  | S0-001     |
| US-008 | Seller Chooses Listing Plan           | backend, mobile | 5  | US-078, US-007, US-117 |
| US-009 | Listing Publication After Payment     | backend, mobile | 5  | US-008, US-084 (built together) |
| US-010 | View/Edit/Delete My Listings          | backend, mobile | 8  | US-009     |
| US-115 | Listing Lifecycle Notifications       | backend, mobile | 3  | US-077, US-089 |
| US-123 | Preview Listing ([approved plan](US-Implementation-Plans/US-123-Implementation-Plan.md), 2026-11-08; built locally, not yet committed) | mobile, backend | TBD | US-004, US-114, US-006, US-089; US-009/US-084 review context and US-010 preview entry |

## Exit Criteria

* Listings can be created and published
* Sellers can enter item details by hand, or have AI fill them in when AI is enabled (US-114); the details come from the chosen L3 category's schema: common fields, required fields and optional fields under "More details" (US-006)
* Sellers choose one L3 category from the marketplace taxonomy (popular first, then Others); Real Estate listings carry a transaction intent and a derived listing price (US-006)
* AI-assisted metadata generation working
* Moderation workflow operational
* Payment integration for listing plans complete

---

# Sprint 3 - Discovery & Search

## Goal

Enable buyers to discover items.

## Stories

| ID     | Story                      | Repo            | SP | Dependency |
| ------ | -------------------------- | --------------- | -- | ---------- |
| US-120 | OpenSearch Setup and Listing Indexing | backend, infra | 8 | US-006, US-089 |
| US-011 | Browse and Search Listings | backend, mobile | 8  | US-009, US-120 |
| US-118 | Real Estate Listing Specifics | backend, mobile | 5 | US-006, US-011 |
| US-012 | View Listing Details       | backend, mobile | 5  | US-011     |
| US-073 | Save and Bookmark Listings | backend, mobile | 3  | US-012     |
| US-066 | Saved Searches and Alerts  | backend, mobile | 5  | US-011     |
| US-111 | Home Page (backend feed, categories, promos; mobile UI already built on a mock repository) | backend, mobile | 8 | US-011 |
| US-128 | Listing Photo Variants (thumbnail, card, detail, zoom; built in parallel with US-120, [LLD Part H](LLD/Sprint-3-Discovery-Search-LLD.md)) | backend | 5 | US-004 |
| US-129 | Voice Search (speak a search in English or Hindi; native speech recognition fills the search box, [LLD Part I](LLD/Sprint-3-Discovery-Search-LLD.md)) | mobile, backend | 5 | US-011 |

## Exit Criteria

* Search operational with filters (OpenSearch, US-120)
* Real Estate search runs within one transaction intent; the property flow ends at price negotiation (US-118)
* Listing detail view complete
* Saved items and search alerts working
* Home page served by real endpoints for categories, featured listings near the user and promos, replacing the mock repository (US-111)
* Listing photos delivered as thumbnail, card, detail and zoom variants (US-128)
* Buyers can speak a search in English or Hindi; the text lands in the normal search box and no audio is sent to ValueX (US-129)
* Buyers can save a search and get one in-app daily digest of new matches; alerts can be switched off per search (US-066)
* Sprint 3 design: [Sprint-3-Discovery-Search-LLD.md](LLD/Sprint-3-Discovery-Search-LLD.md) (final, 2026-11-09); search, saved-item, Home and rate-limit numbers are Admin-managed settings

**US-129 implementation status:** Code and automated validation are complete on story branches; the iOS simulator
build passed. Android debug build is pending (no local Android SDK); physical-device speech-service validation
remains pending by user direction. Hindi native-speaker and legal/privacy reviews are required before release. See
[US-129 testing guide](Manual%20Testing%20Guides/US-129-Testing-Guide.md).

**US-066 implementation status (2026-11-14):** Code and automated validation are complete on story branches
(`feature/US-066-saved-searches-alerts` in `valuex-backend` and `valuex-mobile`; the plan is
[US-066-Implementation-Plan.md](US-Implementation-Plans/US-066-Implementation-Plan.md), the as-built notes are in
[LLD F.11](LLD/Sprint-3-Discovery-Search-LLD.md)). The story stays at 5 points although the estimate was about 8 working
days (gap G2, accepted). The Windows SonarQube scan, the Android build and the real-iPhone check are pending. Hindi texts
need native-speaker review before release. See the
[US-066 testing guide](Manual%20Testing%20Guides/US-066-Testing-Guide.md).

**US-073 implementation status (2026-11-14):** Code and automated validation are complete on story branches
(`feature/US-073-save-bookmark-listings` in `valuex-backend` and `valuex-mobile`; the plan is
[US-073-Implementation-Plan.md](US-Implementation-Plans/US-073-Implementation-Plan.md), the as-built notes are in
[LLD D.11](LLD/Sprint-3-Discovery-Search-LLD.md)). The Saved Items count badge on the Profile hub is not built. Hindi
texts need native-speaker review before release. See the
[US-073 testing guide](Manual%20Testing%20Guides/US-073-Testing-Guide.md).

---

# Sprint 4 - Communication & Negotiation

## Goal

Enable buyer-seller interaction and price negotiation.

## Stories

| ID     | Story                                     | Repo            | SP | Dependency |
| ------ | ----------------------------------------- | --------------- | -- | ---------- |
| US-069 | Buyer Initiates Contact from Listing ([plan](US-Implementation-Plans/US-069-US-013-Implementation-Plan.md), built 2026-11-17 with US-013) | mobile, backend | 3  | US-012     |
| US-013 | Chat with Seller ([plan](US-Implementation-Plans/US-069-US-013-Implementation-Plan.md), built 2026-11-17: REST and polling, in-app notification; live with US-130, push with US-131) | backend, mobile | 8  | US-069     |
| US-014 | In-App Voice Call ([plan](US-Implementation-Plans/US-014-US-015-Implementation-Plan.md); on LiveKit, built together with US-015, built 2026-11-22: call from the listing or the conversation, ringing push, accept or decline, voice screen, call summary card and missed-call notification; no recording) | backend, mobile | 8  | US-013     |
| US-015 | In-App Video Call (transcript deferred beyond the MVP; on LiveKit, built together with US-014, built 2026-11-22: camera, picture-in-picture, weak-line banner, 720p at 24 frames a second from settings; points not re-estimated) | backend, mobile | 8  | US-014     |
| US-016 | Communication History Storage (call transcripts deferred beyond the MVP; call logs follow the calls) | backend         | 5  | US-014     |
| US-017 | Price Negotiation ([plan](US-Implementation-Plans/US-017-Implementation-Plan.md), built 2026-11-17: offers, counters, accepted price lock, in-app and live updates; seller inbox is US-076) | backend, mobile | 8  | US-013     |
| US-076 | Seller Negotiation Management ([plan](US-Implementation-Plans/US-076-Implementation-Plan.md), built 2026-11-18: offers received list, auto-decline of other offers, Offers screen and badge) | backend, mobile | 5  | US-017     |
| US-018 | Prevent Checkout Without Price Acceptance ([plan](US-Implementation-Plans/US-018-Implementation-Plan.md), built 2026-11-18, backend only: checkout guard and price status endpoints; cart and checkout controls are Sprint 5) | backend         | 3  | US-017     |
| US-080 | Auto-Expire Inactive Negotiations ([plan](US-Implementation-Plans/US-080-Implementation-Plan.md), built 2026-11-18: warning and expiry jobs, unused price lock job, chat counts as activity; app texts are a mobile follow-up) | backend         | 3  | US-017     |
| US-068 | Direct Buy Now Flow ([plan](US-Implementation-Plans/US-068-Implementation-Plan.md), built 2026-11-18: seller switch, 15-minute reservation, search hiding, price change ends it; ships dark until the Sprint 5 checkout) | backend, mobile | 5  | US-012     |
| US-132 | Block and Report User (proposed prerequisite; [plan](US-Implementation-Plans/US-132-Implementation-Plan.md), 2026-11-15) | backend, mobile | 3  | US-003     |
| US-130 | Realtime Gateway (proposed prerequisite; [plan](US-Implementation-Plans/US-130-Implementation-Plan.md), built 2026-11-17 with the chat wiring: 5 SP gateway plus about 2 SP chat) | backend, mobile | 7  | US-107     |
| US-131 | Push Notification Channel (proposed prerequisite; [plan](US-Implementation-Plans/US-131-Implementation-Plan.md), built 2026-11-19: device tokens, FCM, chat and offer pushes; Android verified, iOS ready and on hold for the Apple account) | backend, mobile, infra | 5  | US-077     |

## Exit Criteria

* Chat and communication history working; voice and video calls are app-to-app only, built on LiveKit (nothing recorded or transcribed in the MVP; call logs only)
* Price negotiation flow complete
* Direct buy now option available
* Auto-expiry mechanism functional

> **Update (2026-11-15, Sprint 4 LLD):** Calls are in-app only (no phone network, no VoIP to phone numbers). Nothing is recorded. (2026-11-15: transcripts saved with consent, and US-014, US-015 and the call part of US-016 on hold until a call provider was chosen; both points are superseded by the 2026-11-22 update below.) The Sprint 4 LLD proposes three prerequisite stories, US-130 Realtime Gateway (5 SP), US-131 Push Notification Channel (5 SP) and US-132 Block and Report User (3 SP): 69 SP in total, 53 SP active now and 16 SP on hold. **Update (2026-11-17):** US-130 was built with its chat wiring (7 SP instead of 5), so the active total is about 55 SP. **Update (2026-11-22, product owner):** the call provider is **LiveKit** and US-014 and US-015 are built together; **call transcripts are deferred beyond the MVP** (nothing is recorded or transcribed, call logs only), so US-015 shrinks to a video call on top of the voice call (its 8 SP were not re-estimated) and the call-log part of US-016 follows the calls. Plan: `US-Implementation-Plans/US-014-US-015-Implementation-Plan.md`. See `LLD/Sprint-4-Communication-Negotiation-LLD.md` (decision D24).

---

# Sprint 5 - Cart, Checkout & Payments

## Goal

Enable secure transactions and escrow.

## Stories

| ID     | Story                              | Repo            | SP | Dependency |
| ------ | ---------------------------------- | --------------- | -- | ---------- |
| US-019 | Add to Cart (Multi-Item) ([plan](US-Implementation-Plans/US-019-Implementation-Plan.md), built 2026-11-19: cart grouped by seller, 24-hour lines on an active price agreement, Buy Now hand-off; ships dark until the Sprint 5 checkout) | backend, mobile | 5  | US-018     |
| US-020 | Choose Delivery or Self-Pickup ([plan](US-Implementation-Plans/US-020-Implementation-Plan.md), built 2026-11-21: delivery to a saved or new address with a shipping cost and date, or self-pickup with Pay Now or Pay at Pickup, terms agreed per line; stand-in courier quote until US-122) | backend, mobile | 5  | US-019     |
| US-090 | Lifecycle State - Order ([plan](US-Implementation-Plans/US-090-Implementation-Plan.md), built 2026-11-26: order tables, state machine and transition service, history and status event; no API, orders are created by US-021; built without US-091) | backend         | 5  | US-020     |
| US-091 | Lifecycle State - Payment & Escrow ([plan](US-Implementation-Plans/US-091-Implementation-Plan.md), built 2026-11-30: escrow tables with an insert-only ledger and history, escrow state machine and `EscrowService`, hourly ledger check; no API, escrow is created by US-021; `internal` escrow provider only) | backend         | 5  | US-090     |
| US-021 | Buyer Makes Payment (Escrow) ([plan](US-Implementation-Plans/US-021-Implementation-Plan.md), built 2026-11-30: checkout from cart lines with a 15-minute window, one gateway payment, then one order, one escrow and one shipment per item with notifications and a confirmation screen; failed, late and partly failed payments handled; Pay at Pickup lines refused until US-022; `valuex.checkout.enabled` on in dev and test) | backend, mobile | 13 | US-091 |
| US-022 | Self-Pickup Payment Options ([plan](US-Implementation-Plans/US-022-Implementation-Plan.md), built 2026-12-01: the seller's "Allow Pay at Pickup" switch (off by default), Pay at Pickup offered only when allowed, a checkout of only pickup lines confirmed with no payment and a mixed one paid online for the escrow lines only, orders with no escrow and no fee shown as "Pending Pickup Payment", automatic cancel after 48 hours when nobody collects the item) | backend, mobile | 5  | US-021     |
| US-075 | Retry Failed Payments              | backend, mobile | 3  | US-021     |
| US-023 | Order Creation and Tracking ([plan](US-Implementation-Plans/US-023-Implementation-Plan.md), built 2026-12-01: Order Details for buyer and seller following Figma Make (four progress steps, timeline, courier, escrow or not-protected card, seller photos for the buyer and buyer photos for the seller, Confirm Delivery); My Orders list built early (plan G1); buyer notifications for awaiting pickup, cancelled and returned; `order.updated` on order moves; testing guide `Manual Testing Guides/US-023-Testing-Guide.md`) | backend, mobile | 5  | US-021     |
| US-070 | View Order History ([plan](US-Implementation-Plans/US-070-Implementation-Plan.md), built 2026-12-01: status chips All, Active, Completed, Cancelled and Returned on My Orders, the 2-year window and the `ORDER_PAGE_SIZE` setting, and a seller order history, Sold Orders, under Profile > Selling; about 4 SP with the seller list, so the 3 SP here and the sprint total are not changed; testing guide `Manual Testing Guides/US-070-Testing-Guide.md`) | backend, mobile | 3  | US-023     |
| US-025 | Platform Fee Deduction             | backend         | 3  | US-021     |
| US-072 | Seller Payout Bank/UPI Management  | backend, mobile | 5  | US-025     |
| US-133 | Seller Payout Account Verification (proposed 2026-11-20, 5 SP not yet agreed; real provider behind the US-072 mock verifier) | backend, mobile | 5  | US-072     |
| US-071 | View Payment and Transaction       | backend, mobile | 5  | US-021     |
| US-113 | My Addresses ([plan](US-Implementation-Plans/US-113-Implementation-Plan.md), built 2026-11-23: list, edit, rename, set default and delete saved addresses; Google Places search stays in the app; own offline address checks, no verification API; optional place check switched off by default) | backend, mobile | 5 | US-020, US-108 |

## Exit Criteria

* Cart and checkout flow complete
* Payment gateway integration done
* Escrow system operational
* Order tracking working
* Fee calculation accurate
* Delivery address saved at checkout as the buyer's default address (US-020); My Addresses page (US-113)

---

# Sprint 6 - Shipping & Delivery

## Goal

Enable fulfillment workflow.

## Stories

| ID     | Story                                     | Repo            | SP | Dependency |
| ------ | ----------------------------------------- | --------------- | -- | ---------- |
| US-092 | Lifecycle State - Shipping ([plan](US-Implementation-Plans/US-092-Implementation-Plan.md), built 2026-11-27: shipment tables, state machine and transition service driving the order, history and events; no API, shipments are created by US-021 through `ShipmentCreationPort`) | backend         | 3  | US-023     |
| US-122 | Shiprocket Delivery Integration ([plan](US-Implementation-Plans/US-122-Implementation-Plan.md), built 2026-11-28: delivery eligibility per category, packed size on Item Details, courier list with Admin markup and buyer-picked courier, resumable booking, webhook and polling events; `mock` courier in dev, `stub` quote until Shiprocket credentials exist; order creation is a dev endpoint only until US-021 is merged; US-021 (built 2026-11-30) now creates real orders and shipments) | backend, mobile | 13 | US-006, US-021, US-023 |
| US-112 | Seller Incoming Orders ([plan](US-Implementation-Plans/US-112-Implementation-Plan.md), built 2026-11-28: list, counts, Start Packing and self-pickup hand-over API, Profile badge, NEW_ORDER push row; mobile page with sample-data mode; buttons to US-023 and US-059 show "coming soon" until those ship; US-026 and US-027 are built) | backend, mobile | 5  | US-023, US-103 |
| US-026 | Seller Prepares Package and Uploads Proof ([plan](US-Implementation-Plans/US-026-Implementation-Plan.md), built 2026-11-28: packing photos per section (item 2 to 4, packaging 1 to 2) uploaded one by one as drafts, packed size stored on the shipment, order moves to waiting for pickup scheduling; Make screen opened from Start Packing and Continue Packing; buyer view with US-023, listing prefill with US-122) | backend, mobile | 5  | US-023     |
| US-027 | Pickup Scheduling ([plan](US-Implementation-Plans/US-027-Implementation-Plan.md), built 2026-11-29: options, schedule, reschedule and View Schedule API; booking through the US-122 service, reschedules send only a new pickup request; pickup SLA job with support escalation as a log line and metric; seller notifications; Make screen opened from Incoming Orders and after packing) | backend, mobile | 5  | US-026     |
| US-028 | Item Pickup by Logistics Partner ([plan](US-Implementation-Plans/US-028-Implementation-Plan.md), built 2026-11-29: courier pickup events with the courier's reason; automatic reschedule to the next working day or support escalation; seller notifications for a failed pickup and the pickup receipt; picked-up scan accepted after a failure; no courier app, photo or signature with Shiprocket) | backend         | 5  | US-027     |
| US-029 | Shipment Tracking ([plan](US-Implementation-Plans/US-029-Implementation-Plan.md), built 2026-11-30: tracking API and screen for buyer and seller with checkpoints including hub scans, delivery estimate, courier and AWB; buyer push for picked up, in transit, out for delivery and delivered; stale tracking delayed and escalated once, suspected loss escalated; admin lost and found endpoints; realtime `order.updated`; Hindi text for the US-028 pickup messages) | backend, mobile | 5  | US-028     |
| US-030 | Buyer Receives Item and Uploads Proof ([plan](US-Implementation-Plans/US-030-Implementation-Plan.md), built 2026-11-30: 7-day confirm-by date on delivery or self-pickup hand-over; one "Your item is delivered" message replacing the delivered status message; receipt API and Make "Confirm Delivery" screen with three optional photo slots (1 package, 2 item), seller's packing photos and confirm-by date; Confirm Delivery button on Track order for the buyer; Report a problem says coming soon until Sprint 8/11; confirming built by US-031) | backend, mobile | 5  | US-029     |
| US-031 | Delivery Confirmation via In-App Button ([plan](US-Implementation-Plans/US-031-Implementation-Plan.md), built 2026-11-30: two-step confirm dialog on Confirm Delivery completes the order once (idempotency key, `ERROR_ALREADY_CONFIRMED`, admin hold refused); self-pickup can be confirmed before the hand-over; buyer photos frozen and kept 2 years; `OrderCompletedEvent` for US-024; 15-minute auto-confirmation after the 7-day window and one reminder 48 hours before; seller and both-party messages; rating card coming soon until Sprint 8) | backend, mobile | 3  | US-030     |
| US-032 | Failed Delivery and Rescheduling ([plan](US-Implementation-Plans/US-032-Implementation-Plan.md), built 2026-12-01: courier's reason and a 24-hour reschedule window; reschedule API and Reschedule Delivery screen (7 days, preferred slot, line 2, landmark and phone), also from Track order; automatic re-attempt the next working day; return to the seller after the third failure with the courier asked, and the buyer refunded through escrow (shipping kept when the buyer caused a failure); lost items refunded too; four new notifications) | backend, mobile | 5  | US-029     |
| US-024 | Payment Release After Buyer Confirmation  | backend         | 5  | US-031     |
| US-085 | Seller Payment Release Notification       | backend, mobile | 3  | US-024     |

## Exit Criteria

* End-to-end shipping operational
* Sellers see every order grouped as New, Packing, Scheduled and Shipped on Incoming Orders (Profile > Selling) and can start packing, continue packing, schedule pickup and view the schedule from it (US-112). "Reject" on a New order opens US-059 and is enabled when Sprint 7 ships; until then it shows the coming-soon message
* Logistics partner integration complete (Shiprocket, US-122)
* Payment release mechanism working
* Seller Incoming Orders page reachable from the Profile hub (US-112)

---

# Sprint 6A - Deployment & Observability

## Goal

Deploy ValueX to Dev, Staging and Prod on AWS (ECS with Fargate, Terraform) and make it observable ([HLD Part 8](HLD/08-Observability-Supportability.md)) before the MVP release. Added 2026-12-07; numbered 6A so that Sprints 7 to 15 keep their numbers.

## Stories

| ID         | Story                                                      | Repo                 | SP | Dependency             |
| ---------- | ---------------------------------------------------------- | -------------------- | -- | ---------------------- |
| US-134     | AWS Foundation and Dev Environment (Terraform, ECS Fargate) | infra               | 13 | S0-006                 |
| US-135     | Media Storage on Amazon S3 and CloudFront                  | backend, infra       | 5  | US-134                 |
| US-136     | Continuous Deployment to Dev, Staging and Prod             | infra, backend, ai, mobile | 8 | US-134          |
| OBS-US-002 | Telemetry Alignment (OpenTelemetry, canonical logs, `valuex.` metrics) | backend, ai, infra | 13 | US-134 |
| OBS-US-003 | Mobile Analytics, Crash and Performance Telemetry (adds the backend presence endpoint) | mobile, backend | 8  | OBS-US-002             |
| US-149     | Notification Email through Amazon SES                      | backend, infra       | 3  | US-134                 |
| OBS-US-005 | k6 Performance Tests and Release Gates                     | infra, backend       | 5  | US-137                 |
| US-137     | Staging and Production Environments and Go-Live Readiness  | infra, backend       | 13 | US-134, US-135, US-136 |

Story points are proposals (68 SP). Detailed design and open decisions: [AWS Deployment Plan](HLD/JustQlic_AWS_Deployment_Plan_v1.0.md) and the [Sprint 6A LLD](LLD/Sprint-6A-Deployment-Observability-LLD.md). OBS-US-004 (Langfuse) is not scheduled because Langfuse is disabled at launch.

Decisions of 2026-12-09: web and admin run on Fargate servers and their deployment is prepared in US-134 and US-136 (the apps themselves are US-147); Redis key and search index prefixes (US-134), the Prod startup guard for mocks and the scheduled-job audit (US-137), and the presence endpoint (OBS-US-003) are added to the stories, and **the story points have not been re-estimated** for this extra work, so review them before the sprint starts. Budgets: Prod INR 31,000 and Dev plus Staging INR 10,000 combined per month. Terraform applies and Staging and Prod promotions need approval. Payment, escrow and Aadhaar providers remain go-live blockers.

## Exit Criteria

* Dev, Staging and Prod are created from Terraform and deployed by the pipeline
* Media is served from Amazon S3 through CloudFront
* A request from the app can be followed to its trace and logs by one correlation id
* Dashboards and alarms are live; Prometheus, Logstash-specific and Grafana-style configuration is removed
* Prod refuses to start with any mock, sandbox or dev-only mode active, and every scheduled job is confirmed safe with more than one backend instance
* Web and admin services, CloudFront and pipeline jobs are deployed with a placeholder container in Dev
* The go-live checklist of US-137 is complete or its open blockers are accepted by the product owner

---

# Sprint 6B - App Store Release

## Goal

Release JustQlic on Google Play and the Apple App Store. Added 2026-12-07; US-102 moved here from Sprint 1 and US-098 from Sprint 14 because the stores require them.

## Stories

| ID     | Story                                        | Repo            | SP | Dependency                     |
| ------ | -------------------------------------------- | --------------- | -- | ------------------------------ |
| US-098 | Data Deletion Request (Right to Forget)      | backend, mobile | 5  | US-105                         |
| US-102 | Apple Sign-In                                | backend, mobile | 5  | US-001                         |
| US-138 | Store Submission Readiness                   | mobile, backend | 8  | US-098, US-132, US-137         |
| US-139 | Release to Google Play                       | mobile, infra   | 5  | US-136, US-137, US-138         |
| US-140 | Release to Apple App Store                   | mobile, infra   | 8  | US-102, US-136, US-137, US-138 |
| US-148 | Minimum App Version and Forced Update        | mobile, backend | 3  | US-137                         |

New story points are proposals (34 SP in total).

## Needed from the product owner

* Google Play and Apple Developer accounts
* Legal text for the privacy policy and terms, and a public website to host them
* The payment gateway, escrow and Aadhaar providers (US-145, US-146)

## Exit Criteria

* The app is live on both stores from a Prod build
* Store declarations match what the app collects
* Account deletion and Sign in with Apple work

---

# MVP RELEASE

Includes:

* User Registration & Profiles
* Listing Creation (AI-assisted)
* Search & Discovery
* Communication (Chat, Voice, Video)
* Negotiation & Direct Buy
* Cart & Checkout
* Escrow & Payments
* Shipping & Delivery
* Order Tracking

---

# Sprint 7 - Order Cancellation & Returns

## Goal

Enable order cancellation and return workflows.

## Stories

| ID     | Story                                  | Repo            | SP | Dependency |
| ------ | -------------------------------------- | --------------- | -- | ---------- |
| US-058 | Order Cancellation by Buyer            | backend, mobile | 5  | US-023     |
| US-059 | Order Cancellation by Seller (Penalty) | backend, mobile | 5  | US-023     |
| US-093 | Lifecycle State - Return               | backend         | 3  | US-031     |
| US-033 | Buyer Initiates Return                 | backend, mobile | 8  | US-031     |
| US-034 | Return Approval and Reverse Logistics  | backend, mobile | 8  | US-033     |
| US-035 | Refund Processing                      | backend         | 5  | US-034     |

## Exit Criteria

* Order cancellation working with penalties
* "Reject" on a New order in Seller Incoming Orders (US-112) opens the seller cancellation flow (US-059)
* Return flow complete
* Refund processing operational

---

# Sprint 8 - Ratings & Disputes

## Goal

Enable ratings, reviews, and dispute resolution.

## Stories

| ID     | Story                         | Repo            | SP | Dependency |
| ------ | ----------------------------- | --------------- | -- | ---------- |
| US-036 | Buyer Rates Seller            | backend, mobile | 5  | US-031     |
| US-037 | Seller Rates Buyer            | backend, mobile | 3  | US-031     |
| US-094 | Lifecycle State - Dispute     | backend         | 3  | US-031     |
| US-047 | Raise Dispute/Grievance       | backend, mobile | 8  | US-031     |
| US-055 | Admin Dispute Resolution      | backend, web    | 8  | US-047     |

## Exit Criteria

* Rating system working
* Dispute mechanism functional
* Admin dispute resolution tools ready

---

# Sprint 9 - Trust & Safety

## Goal

Implement fraud detection and safety measures.

## Stories

| ID     | Story                                          | Repo        | SP | Dependency |
| ------ | ---------------------------------------------- | ----------- | -- | ---------- |
| US-048 | Fraud Listing Detection                        | backend, AI | 8  | US-009     |
| US-049 | Image Proof Authenticity Validation            | backend, AI | 5  | US-048     |
| US-082 | Image Watermark Detection                      | backend, AI | 5  | US-049     |
| US-050 | Daily Listing Limit                            | backend     | 3  | US-009     |
| US-052 | Fraud Score and Velocity Checks                | backend     | 8  | US-048     |
| US-081 | Block Transactions for Users Under Invest      | backend     | 5  | US-052     |
| US-051 | Progressive Penalties for Violations           | backend     | 5  | US-052     |
| US-109 | Mobile App Security Hardening                  | mobile      | 5  | US-001     |
| US-110 | Registration UI Accessibility and Readability Review | mobile | 8  | US-001     |

## Exit Criteria

* Fraud detection system operational
* Image validation working
* Velocity checks implemented
* Penalty system functional
* Mobile app security controls in place: SSL pinning, root/jailbreak detection, device ID (US-109)
* Registration screens meet the contrast, touch target, text size and screen reader standards in the design system (US-110)

---

# Sprint 10 - Admin Operations

## Goal

Build admin dashboard and moderation tools.

## Stories

| ID     | Story                            | Repo        | SP | Dependency |
| ------ | -------------------------------- | ----------- | -- | ---------- |
| US-083 | System Audit Trail               | backend     | 8  | S0-001     |
| US-053 | Admin User Management            | backend,web | 8  | US-001     |
| US-054 | Admin Listing Moderation         | backend,web | 5  | US-084     |
| US-057 | Admin Content Moderation         | backend,web | 5  | US-016     |
| US-056 | Admin Transaction Monitoring     | backend,web | 5  | US-023     |
| US-100 | Admin Analytics Dashboard        | backend,web | 8  | US-056     |
| US-116 | Admin Manage Listing Plans, Tax Settings and Discovery Settings | backend,web | 5  | US-078, US-053 |
| US-119 | Category-wise Listing Plans      | backend,mobile,web | 5 | US-078, US-116 |
| US-121 | Admin Categories, Attributes, Options and AI Settings | backend,web | 8 | US-006, US-053 |
| OBS-US-001 | Support Console, Correlated User Troubleshooting | backend,web,mobile | 13 | OBS-US-002, US-053, US-054 |

## Exit Criteria

* Admin dashboard operational
* Moderation queues working
* Analytics and monitoring in place
* Audit trail complete
* Management can change listing plans, features, prices and the GST setting from the admin console (US-116), per L1 category (US-119)
* Management can change the Admin-managed discovery settings (ranking weights, search and saved-item limits, retention, alert time, Home limits, rate limits) from the admin console (US-116)
* Admins can enable or disable categories, set popular categories, manage attributes and options (including bulk upload) and switch AI on or off (US-121)

---

# Sprint 11 - Support & Notifications

## Goal

Build support system and notification infrastructure.

## Stories

| ID     | Story                                | Repo            | SP | Dependency |
| ------ | ------------------------------------ | --------------- | -- | ---------- |
| US-095 | Lifecycle State - Support Ticket     | backend         | 3  | None       |
| US-043 | On-Screen AI Bot Assistance          | backend, mobile | 8  | None       |
| US-045 | Chat with Human Support              | backend, mobile | 5  | US-095     |
| US-046 | Call Human Support                   | backend, mobile | 5  | US-095     |
| US-074 | Track Support Ticket Status          | backend, mobile | 3  | US-095     |
| US-086 | WhatsApp Notifications               | backend         | 5  | US-077     |
| US-087 | Notification Preferences Management  | backend, mobile | 3  | US-077     |

## Exit Criteria

* AI bot working
* Human support system operational
* Notification infrastructure complete
* WhatsApp integration done

---

# Sprint 12 - Premium Features (Buyer)

## Goal

Launch premium buyer subscription plans.

## Stories

| ID     | Story                                | Repo            | SP | Dependency |
| ------ | ------------------------------------ | --------------- | -- | ---------- |
| US-096 | Lifecycle State - Premium Subscript  | backend         | 3  | None       |
| US-079 | Buyer Premium Plan Features          | backend, mobile | 3  | None       |
| US-038 | Buyer Upgrades to Premium            | backend, mobile | 8  | US-079     |
| US-042 | Subscription Management              | backend, mobile | 5  | US-038     |

## Exit Criteria

* Premium subscription plans launched
* Payment and auto-renewal working
* Feature gating by plan operational

---

# Sprint 13 - AI Photo Search (Premium Feature)

## Goal

Enable visual search for premium users.

## Stories

| ID     | Story                             | Repo            | SP | Dependency |
| ------ | --------------------------------- | --------------- | -- | ---------- |
| US-039 | Photo-Based Search                | backend,AI      | 13 | US-038     |
| US-040 | Visual Search Results Ranking     | backend, AI     | 8  | US-039     |
| US-041 | Search Refinement with Filters    | backend, mobile | 5  | US-040     |

## Exit Criteria

* Photo search working for premium users
* Visual similarity ranking accurate
* Search refinement filters functional

---

# Sprint 14 - Localization & Compliance

## Goal

Add language selection (English and Hindi for MVP, English default) and compliance features.

## Stories

| ID     | Story                                    | Repo            | SP | Dependency |
| ------ | ---------------------------------------- | --------------- | -- | ---------- |
| US-044 | Multi-Language Support (English, Hindi)  | mobile          | 5  | None       |
| US-097 | Data Export Request (GDPR Compliance)    | backend, mobile | 5  | US-001     |
| US-099 | Screen Reader and Accessibility Support  | mobile, web     | 8  | None       |

Follow-up stories split out of US-044: web language support (US-141), the "Translate" toggle (US-142) and server-side language preference (US-143); not scheduled.

## Exit Criteria

* English (default) and Hindi supported; other Indian languages are post-MVP
* GDPR compliance features working
* Accessibility WCAG 2.1 AA compliant

---

# Sprint 15 - Enhancement & Optimization

## Goal

Add advanced features and optimize platform.

## Stories

| ID     | Story                        | Repo            | SP | Dependency |
| ------ | ---------------------------- | --------------- | -- | ---------- |
| US-064 | Upgrade Listing Plan         | backend, mobile | 5  | US-009     |
| US-065 | Bulk Listing Upload          | backend, web    | 8  | US-009     |
| US-067 | Seller Performance Analytics | backend, mobile | 5  | US-023     |
| US-060 | Logistics Partner Tasks View | backend         | 5  | US-028     |

## Exit Criteria

* Listing upgrades working
* Bulk upload for power sellers
* Analytics dashboards complete
* Logistics partner app features ready

---

# Summary

## Sprint Statistics

| Sprint | Focus Area                          | Stories | SP  | Duration |
| ------ | ----------------------------------- | ------- | --- | -------- |
| S0     | Foundation & Architecture           | 8       | 41  | 2 weeks  |
| S1     | Identity & User Management          | 12      | 54  | 2 weeks  |
| S2     | Seller Listing Creation             | 14      | 78* | 2 weeks  |
| S3     | Discovery & Search                  | 9       | 52  | 2 weeks  |
| S4     | Communication & Negotiation         | 10      | 56  | 2 weeks  |
| S5     | Cart, Checkout & Payments           | 13      | 62* | 2 weeks  |
| S6     | Shipping & Delivery                 | 12      | 62  | 2 weeks  |
| S6A    | Deployment & Observability          | 8       | 68* | 2 weeks  |
| S6B    | App Store Release                   | 6       | 34* | 2 weeks  |
| S7     | Order Cancellation & Returns        | 6       | 34  | 2 weeks  |
| S8     | Ratings & Disputes                  | 5       | 27  | 2 weeks  |
| S9     | Trust & Safety                      | 9       | 52* | 2 weeks  |
| S10    | Admin Operations                    | 10      | 70* | 2 weeks  |
| S11    | Support & Notifications             | 7       | 32  | 2 weeks  |
| S12    | Premium Features (Buyer)            | 4       | 19  | 2 weeks  |
| S13    | AI Photo Search                     | 3       | 26  | 2 weeks  |
| S14    | Localization & Compliance           | 3       | 21  | 2 weeks  |
| S15    | Enhancement & Optimization          | 4       | 23  | 2 weeks  |
| **Total** | **18 Sprints (36 weeks)** | **141** | **811*** | **36 weeks** |

\* Deployment and observability (2026-12-07): Sprint 6A adds 8 stories (68 SP) and Sprint 10 adds OBS-US-001 (13 SP); all proposed.

\* App store release (2026-12-07): Sprint 6B adds US-138 to US-140 (21 SP, proposed) and takes US-102 (from Sprint 1) and US-098 (from Sprint 14).

\* AWS Deployment Plan alignment (2026-12-08): US-149 (3 SP) replaces OBS-US-004 in Sprint 6A, and US-148 (3 SP) is added to Sprint 6B.

\* Category taxonomy (2026-10-25): US-006 is rewritten and raised from 3 to 13 SP (Sprint 2 and total points +10). Added US-118 (5) and US-120 (8) in Sprint 3, US-122 (13) in Sprint 6, and US-119 (5) and US-121 (8) in Sprint 10. Story points for these are proposals.

\* Sprint 1 points are the sum of its listed stories (including US-108). Sprint 2 and total points add US-114 (5, proposed), US-115 (3, proposed) and US-117 (5, proposed). Sprint 10 adds US-116 (5, proposed). Sprint 9 and total points add US-109 (5, proposed) and US-110 (8, proposed). Sprint 6 and total points add US-112 (5). Sprint 3 and total points add US-111 (8, proposed: the mobile UI is already built, the points cover the backend endpoints and switching the app from the mock repository to them). Sprint 3 and total points also add US-128 (Listing Photo Variants, 5, proposed, 2026-11-09) and US-129 (Voice Search, 5, proposed, 2026-11-11). Sprint 5 adds US-113 (My Addresses, 5 SP agreed 2026-11-23; not yet added to the 62 or the total). Sprint 2 adds US-123 (Preview Listing, implementation plan approved on 2026-11-08; built locally and not yet committed, no estimate yet, so its points are not included in the 78 or the total). US-010 is raised from 5 to 8 (2026-11-02): the My Listings screen is now part of it. US-124 (Pause and Resume Listing) and US-125 (Relist Listing) are placeholders with no estimate and no sprint yet, so they are not counted. US-126 (Sold Listing Details) is a placeholder with no estimate and no sprint yet (it needs order, payout and shipping data), so it is not counted. US-127 (Listing Archival and Retention) is also a placeholder with no estimate (proposed Sprint 10, with the audit trail), so it is not counted.

## Coverage

### Stories Planned: 141 / 124 total user stories

**Planned in Sprints:**
- All MVP core stories (US-001 to US-059): ✅ 59 stories
- Enhancement backlog (US-060, US-064, US-065, US-067): ✅ 4 stories
- New features (US-068 to US-087): ✅ 20 stories
- Lifecycle states (US-088 to US-096): ✅ 9 stories
- Compliance (US-097 to US-100): ✅ 4 stories
- Social Login (US-101 to US-102): ✅ 2 stories
- Profile Management Extensions (US-103 to US-105): ✅ 3 stories
- Authentication Extensions (US-106 to US-107): ✅ 2 stories
- Address Management (US-108, US-113): ✅ 2 stories (US-108 in Sprint 1, US-113 in Sprint 5)
- Mobile App Security (US-109): ✅ 1 story (Sprint 9)
- UI Quality (US-110): ✅ 1 story (Sprint 9)
- Home (US-111): ✅ 1 story (Sprint 3)
- Listing Photo Variants (US-128): ✅ 1 story (Sprint 3, proposed 5 SP)
- Voice Search (US-129): ✅ 1 story (Sprint 3, proposed 5 SP)
- Seller Order Management (US-112): ✅ 1 story (Sprint 6)
- Listing Details (US-114): ✅ 1 story (Sprint 2)
- Listing Notifications (US-115): ✅ 1 story (Sprint 2)
- Plan Administration (US-116): ✅ 1 story (Sprint 10)
- Payment Gateway (US-117): ✅ 1 story (Sprint 2)
- Listing Preview (US-123): ✅ 1 story (Sprint 2, implementation plan approved 2026-11-08; not implemented; points TBD)
- Category Taxonomy (US-118 to US-122): ✅ 5 stories (US-118 and US-120 in Sprint 3, US-122 in Sprint 6, US-119 and US-121 in Sprint 10)

- Deployment and Observability (US-134 to US-137, US-149, OBS-US-001 to OBS-US-003, OBS-US-005): 9 stories (8 in Sprint 6A, OBS-US-001 in Sprint 10)
- App Store Release (US-138 to US-140, US-148): 4 stories (Sprint 6B)
- Written but not scheduled (2026-12-07): US-141 to US-147, OBS-US-004 and OBS-US-006

**Not Yet Planned (Future Backlog):**
- US-061: Screen Reader Compatibility (merged into US-099)
- US-062: Data Export Request (merged into US-097)
- US-063: Data Deletion Request (merged into US-098)
- US-066: Saved Searches and Alerts (included in Sprint 3)

All 109 user stories from the user-stories.md file are now covered in the sprint plan.

## Key Milestones

### MVP Release (End of Sprint 6B - Week 18)
**Core Features:**
- User registration with Aadhaar verification
- AI-assisted listing creation
- Search and discovery
- Multi-channel communication (chat, voice, video)
- Price negotiation
- Cart and checkout
- Escrow payments
- End-to-end shipping and delivery
- Order tracking
- Deployed to Dev, Staging and Prod with observability (Sprint 6A)
- Published on Google Play and the Apple App Store (Sprint 6B)
- Before real use: live payment, escrow and Aadhaar providers (US-145, US-146; not scheduled)

### Production Release (End of Sprint 8 - Week 22)
**Added Features:**
- Order cancellation
- Returns and refunds
- Ratings and reviews
- Dispute resolution

### Full Platform (End of Sprint 15 - Week 36)
**Complete Feature Set:**
- Fraud detection and safety
- Admin operations
- Support system
- Premium subscriptions
- AI photo search
- Language selection (English default, Hindi)
- Compliance (GDPR)
- Accessibility
- Analytics and optimization

## Dependencies & Critical Path

**Critical Path Stories:**
1. S0-001 (Backend Skeleton) → Foundation for all backend work
2. US-001 (User Registration) → Required for all user-facing features
3. US-004 (Create Listing) → Required for marketplace functionality
4. US-009 (Listing Publication) → Required for buyers to see items
5. US-021 (Payment & Escrow) → Required for transactions
6. US-031 (Delivery Confirmation) → Required for payment release

**Parallel Tracks:**
- Infrastructure (CI/CD, databases) - Sprint 0
- Mobile + Backend + Web development teams can work in parallel
- AI features (US-005, US-039-041) - Can be developed alongside core features
- Admin tools (Sprint 10) - Can be built after core features are stable

## Repo Distribution

| Repo    | Primary Sprints                                      | Story Count |
| ------- | ---------------------------------------------------- | ----------- |
| backend | All sprints (S0-S15)                                 | ~80 stories |
| mobile  | S1-S9, S11-S14                                       | ~65 stories |
| web     | S0, S1, S2, S10, S14, S15                            | ~20 stories |
| AI      | S2, S9, S13                                          | ~10 stories |
| infra   | S0, S6A                                              | ~10 stories |

## Risk Areas

**High Complexity:**
- Escrow payment system (US-021, US-091) - 13 SP
- AI photo search (US-039) - 13 SP
- In-app video calls (US-015, on LiveKit, no recording or transcript in the MVP) - 8 SP
- Fraud detection (US-048, US-052) - 8 SP each

**External Dependencies:**
- Aadhaar verification API (US-001)
- Payment gateway integration (US-021)
- Logistics partner APIs (US-027, US-028)
- WhatsApp Business API (US-086)

**Performance Critical:**
- Search with filters (US-011) - Must scale to millions of listings
- Real-time notifications (US-077) - Must handle high throughput
- Image processing (US-005, US-039) - Must be fast (<2 seconds)

## Recommendations

1. **Start with Sprint 0** - Critical foundation work
2. **MVP Focus** - Prioritize Sprints 1-6B for fastest time to market (18 weeks)
3. **Parallel Development** - Mobile, backend, and web teams work concurrently
4. **CI/CD Early** - S0-006 enables continuous delivery
5. **API-First** - S0-007 OpenAPI framework ensures consistency
6. **State Machines** - Lifecycle states (US-088 to US-096) are architectural - implement early
7. **Incremental AI** - Start with basic AI (US-005) before advanced features (US-039)
8. **Admin Tools** - Can be deprioritized if needed (Sprint 10)
9. **Premium Features** - Launch after MVP is stable (Sprints 12-13)

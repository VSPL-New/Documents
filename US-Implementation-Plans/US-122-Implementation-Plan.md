# US-122: Shiprocket Delivery Integration - Implementation Plan

## 1. Header

| Field | Value |
|---|---|
| Story | US-122 - Shiprocket Delivery Integration |
| Sprint | Sprint 6 - Shipping & Delivery (pulled forward by the product owner on 2026-11-27) |
| Story points | 13 |
| Repos involved | valuex-backend (`shipping`, `taxonomy`, `listing`, `cart`, `order` dev fixture, `plans`, `common` config) and valuex-mobile (Item Details package fields, courier choice on the delivery screen). No `valuex-ai`, `valuex-web` or infra code change (Shiprocket secrets are environment variables). |
| Dependencies | US-006 (taxonomy and Item Details, built), US-020 (delivery choice and the `shipping` ports, built), US-090 (orders, built), **US-092 (shipment lifecycle, merged 2026-11-27: `shipments` table, `ShipmentTransitionService`, `ShipmentCreationPort`)**, **US-112 (seller incoming orders, merged 2026-11-28: Start Packing is real, the queue reads `shipments.booking_error`)**. **Not built and mocked here (section 3.2):** US-021 (order creation), US-026 (package proof and confirmation), US-027 (pickup scheduling), US-023. |
| Blocks | US-027 (calls the booking service), US-028, US-029, US-032 (consume the event processor), US-030, US-031, US-024. |
| Date | 2026-11-27, updated 2026-11-28 after pulling `main` (US-112 merged, Sprint 6 LLD 0.6 with as-built notes B.7 and A.12). Version 2 supersedes version 1, which was written from out-of-date documents. |
| Design source | [Sprint 6 LLD](../LLD/Sprint-6-Shipping-Delivery-LLD.md) **Part C (US-122)** with 0.1 to 0.6 (module ownership, `FulfilmentSetting`, error codes, decisions S1 to S11), **B.7 (US-092 as built) and A.12 (US-112 as built)**, Part B (US-092) and Part E (US-027), [Sprint 5 LLD](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md) (B.3 ports, C order, D6), the [US-020 plan](US-020-Implementation-Plan.md), the MVP design doc [ValueX_Category_Taxonomy_MVP_Design.md](../ValueX_Category_Taxonomy_MVP_Design.md) Parts G and H where the LLD does not say otherwise, and the product owner's answers of 2026-11-27 (section 7). The existing design wins; the places where the owner's decisions differ from the LLD are listed in 3.3 and recorded in the LLD in step 7. |
| Code baseline | `origin/main` at `6dcc3b3` (PR #96, US-112) for `valuex-backend`, `e24fd0a` (US-112) for `valuex-mobile`, `79ed753` for `Documents`. Checked 2026-11-28: no migration since `V46`, nothing changed under `shipping`, `cart` or `taxonomy` since US-092. The local backend checkout was on a dependabot branch, so the work branches from `origin/main`. |
| Branches (proposed) | `feature/US-122-shiprocket-delivery` in `valuex-backend` (a worktree at `wt/US-122-backend`, like the other open stories) and in `valuex-mobile`; `docs/US-122-shiprocket-delivery` in `Documents`; all cut from updated `main`. |
| Flyway numbers | `V48__delivery_eligibility.sql` and `V49__shipping_partner.sql` (`V46` is `shipments`, US-092). Re-check at branch time. |

## 2. Story Recap

**As a** buyer and seller **I want** delivery to be offered only where it can actually be shipped **so that** orders are picked up and delivered reliably.

**Acceptance criteria** (`user-stories.md`):

| ID | Criterion |
|---|---|
| AC1 | Given an L3 category is delivery-eligible (database policy, not hard-coded), when the seller lists an item, then the packed weight and size are captured on Item Details. |
| AC2 | When a buyer enters a delivery PIN, then delivery options are shown only if Shiprocket serviceability returns a valid courier for the seller's pickup PIN, the package and the buyer's PIN. |
| AC3 | When an order is confirmed, then a shipment is created, the seller pickup is arranged (pickup locations are reused per address) and tracking updates are stored locally. |
| AC4 | Whole vehicles and Real Estate are never delivery-eligible. |

**How AC3 maps onto the merged design (decision S1 to S3):** the shipment row is created together with the order (US-092, `ShipmentCreationPort`); the courier is booked and the pickup arranged when the seller schedules the pickup (US-027), through the booking service built here; tracking is stored locally from the webhook, polling and the event processor built here.

**Edge cases:** PIN not serviceable; courier changes between quote and booking; partial failure creating a shipment (reconcile before retry); duplicate webhook events; weight or dimensions changed after listing.

**Error scenarios:** `ERROR_DELIVERY_NOT_AVAILABLE` "Delivery is not available for this item"; `ERROR_PIN_NOT_SERVICEABLE` "Delivery is not available to this PIN code"; `ERROR_SHIPMENT_CREATION_FAILED` "We could not arrange the shipment. Please try again".

**Open items the story says are decided inside it:** all seven are decided (section 7).

## 3. Design Reference

### 3.1 What exists on `main` and what this story adds

| Area | Built (do not redo) | This story adds |
|---|---|---|
| Shipment tables (US-092, `V46`) | `shipments` (one row per order, with booking columns `booking_step`, `booking_attempts`, `booking_next_try_at`, `booking_error`, `partner_order_id`, `partner_shipment_id`, `courier_id`, `courier_name`, `awb`, `pickup_token`, `label_url`, `quoted_cost`, `booked_cost`, package columns, pickup columns and `pickup_location_id` with no foreign key yet), `shipment_status_history` (insert-only) | A foreign key from `pickup_location_id` to the new `pickup_locations`; the column `courier_substituted`; the `Shipment` entity maps the booking, package and courier columns and the few pickup columns booking reads (it maps only status, costs, counters and checkpoint times today, LLD B.7) |
| Shipment lifecycle (US-092) | `ShipmentStateMachine` (`SELECT_SLOT`, `START_BOOKING`, `BOOKED`, `BOOKING_FAILED`, `FORWARD_TRIGGERS`, `forwardPath`), `ShipmentTransitionService` (`move`, `advanceTo`, order moves through `OrderFulfilmentPort`), `ShipmentStatusChangedEvent`, `ShipmentActor` (`LOGISTICS` actor), `FulfilmentSetting` and `FulfilmentSettings` registry (today `PICKUP_MAX_RESCHEDULES`, `DELIVERY_MAX_ATTEMPTS` and, from US-112, `PICKUP_SLA_HOURS`), `OrderFulfilmentPort` (in `shipping`, adapter in `order`), `ShipmentCreationPort` and `ShipmentCreationRequest(orderId, deliveryMode, quotedCost, declaredValue, eta)` (port in `order.application.port`, adapter `shipping.infrastructure.order.ShipmentCreationAdapter`; package size and `partner` deliberately left for US-122, LLD B.7) | The booking service and job, the event processor, the webhook, polling and retention jobs, all of which call these; the creation request and adapter are extended (step 3) |
| Quotes (US-020, Sprint 5) | `ShippingQuotePort` (one `ShippingQuote` per request), `StubShippingQuoteAdapter` (`provider=stub`, default), `DeliveryEligibilityPort` and its listing adapter (reads the category group only), `DeliveryOptionsService`, `DeliveryChoiceService`, cart delivery endpoints and screen | `LogisticsPartnerPort`, `ShiprocketLogisticsAdapter`, `MockLogisticsAdapter`, a partner-backed quote adapter returning a **list** of couriers, the quote cache, the eligibility column, the courier choice |
| Item Details | `UpdateListingDetailsRequest`, `ListingDetailsService`, `ListingSchemaService`; `weight_kg` and `dimensions_cm` already reserved in `AttributeRules` (Taxonomy D17) | Required on Item Details for eligible categories; `deliveryEligibility` in the schema response |
| Orders | V45 `orders` (`delivery_mode`, `delivery_address`, `shipping_amount`), `OrderTransitionService`, `OrderStatusChangedEvent`; from US-112 the seller queue (`SellerOrderQueryRepository` joins one shipment per order and shows `shipments.booking_error` on the card), Start Packing (`CONFIRM_SHIPPING`) and the self-pickup `HANDED_OVER` trigger | Two courier columns on `orders` (the courier the buyer picked); no change to the order state machine. The booking must write `booking_error` so the seller's card shows why it failed (step 4) |
| Payments | Mock gateway with dev simulation | Nothing |

### 3.2 Stories that are not built, and how this plan treats them

The product owner's rule (2026-11-27): there is no real payment gateway or escrow account yet, so anything this story needs from unbuilt stories is mocked.

| Unbuilt story | Why US-122 needs it | Treatment |
|---|---|---|
| US-021 (checkout, `OrderCreationService`) | Nothing creates orders, so nothing creates shipments (S1). | **Mock:** `DevOrderSimulationService` and `POST /api/v1/dev/orders` (dev and test profiles only, same guard as the dummy payment gateway). It inserts an order with one item for a chosen listing (courier, marked-up `shipping_amount` and delivery address included), moves it `SELLER_PRICE_ACCEPTED` to `SHIPPING_MODE_SELECTED` through `OrderTransitionService`, and calls the real `ShipmentCreationPort`. `checkout_id` is a random UUID (V45 has no foreign key yet). A test-source `OrderTestFixture` does the same for integration tests. |
| US-026 (package proof and confirmation; US-112 is built, so **Start Packing is real** and moves the order to `SELLER_PACKING_PENDING`) | The order must be in `SELLER_PROOF_UPLOADED` before the booking can move it to `PICKUP_SCHEDULED` (`ShipmentOrderMapping`: `BOOKED` fires `SCHEDULE_PICKUP`). The package weight and size are re-confirmed in US-026 (LLD C.4.1). | **Mock:** the dev trigger below moves the order through `CONFIRM_SHIPPING` only if it is still at `SHIPPING_MODE_SELECTED` (so either the real Start Packing or the trigger can be used) and then `UPLOAD_PROOF` with a `SYSTEM` actor, and confirms the listing's package on the shipment (what US-026 will do). |
| US-027 (pickup scheduling, the real trigger of booking) | Booking starts after the seller picks a date, slot and address (`SELECT_SLOT` then `START_BOOKING`). | **Mock:** `POST /api/v1/dev/shipments/{shipmentId}/schedule-and-book` (dev and test only) sets the pickup address, date, slot and a consent time, moves the shipment through `SELECT_SLOT` and `START_BOOKING`, and starts the booking service. US-027 calls `ShipmentBookingService` the same way. |
| US-023 (order detail with the `shipment` block), US-029 (tracking API) | Reading the shipment as a buyer. | Not built here. The LLD gives US-029 the tracking API (Part G), so this plan adds **no** public shipment endpoint (version 1 had two; dropped). |
| US-091 (escrow), real payment gateway | No. `orders.shipping_amount` already carries what the buyer pays. | Not touched. |

### 3.3 Decisions, including where the owner's answers differ from the LLD

| Topic | Decision | Source |
|---|---|---|
| Eligibility (G1) | `categories.delivery_eligibility` with `ELIGIBLE`, `NOT_ELIGIBLE`, `UNKNOWN`. The importer maps the CSV: Likely Eligible (450 L3) and Conditional / Partner Check (389) to `ELIGIBLE`, Not Delivery Eligible (68) to `NOT_ELIGIBLE`, blank to `UNKNOWN`. Whole vehicles and Real Estate are forced to `NOT_ELIGIBLE` whatever the CSV says. Only `ELIGIBLE` offers delivery; the partner's serviceability answer is the final gate. | LLD C.4 and M.4 G1; owner: Conditional maps to `ELIGIBLE` (839 of 907 categories) |
| Package data (G2) | `weight_kg` (0.05 to 30) and `dimensions_cm` (three numbers, each 1 to 150) are **required** on Item Details for eligible categories and hidden otherwise. The seller re-confirms them in US-026; the confirmed values are stored on the shipment, never written back to the listing. Existing listings without them are not delivery-eligible until edited. | LLD C.4.1, M.4 G5; owner: mandatory |
| Booking trigger (G4) | Booking starts when the seller schedules the pickup (US-027), not at order confirmation. The shipment row exists from order creation. Until US-027 exists the dev trigger of 3.2 starts it. | LLD S2, S3; owner: follow the LLD |
| **Courier choice (G6)** | **The buyer picks the courier** from all couriers Shiprocket lists, by price or speed. **This differs from LLD S6 (automatic choice).** The quote port returns a list; the cart line and the order store the chosen courier; the booking's `COURIER` step books it. If it is gone at booking, the closest alternative by ETA then price is booked, `shipments.courier_substituted` is set, the buyer's price and date promise are kept, the platform absorbs any extra cost, and a metric and support escalation are raised. | Owner (G6, G16) |
| **Markup (G5)** | **The buyer pays the courier rate plus a markup of 10 percent.** **This differs from LLD S5 and M.4 G4 (no markup).** The markup is the Admin-managed `FulfilmentSetting` `SHIPPING_MARKUP_PERCENT` (default 10, range 0 to 100, decimals allowed up to 2 places such as 7.5), read on every quote, seeded `ON CONFLICT DO NOTHING`. The Admin screen is US-116 (Sprint 10); until then it is changed by a database update, like every other Admin setting (G17). After the markup the cost is rounded up to the whole rupee (LLD C.5). The stub's flat rate is already a buyer price and carries no markup. GST on the markup is a finance decision (G18). The shipment keeps `quoted_cost` (what the buyer paid, markup included, copied from `orders.shipping_amount`) and `booked_cost` (what Shiprocket charged); the platform keeps the difference, reported by a metric. No percent is stored on the shipment, because the setting can change between the quote and the booking. | Owner |
| Prepaid only (G2 of the LLD) | Every shipment is booked prepaid (`cod=0`). | LLD S4 |
| Pickup address and consent (G7) | The pickup address is chosen at scheduling (US-027). The seller agrees once per address to share name, phone and address with the courier, stored as `pickup_locations.consent_at`; the buyer agrees through delivery terms `DELIVERY-2`. A platform operations e-mail is sent to Shiprocket instead of the seller's. | LLD C.12, M.4 G6; owner agrees |
| Webhook | `POST /api/v1/webhooks/logistics` with the secret in header `x-api-key`. Shiprocket rejects webhook URLs that contain "shiprocket", "kartrocket", "sr" or "kr", so the path must not name the partner (version 1 was wrong). | LLD C.7, C.2 |
| Impact on other stories (G8) | Confirmed: US-028's pickup is Shiprocket's own, so only its exception handling is built (after this story); US-029 builds the tracking API and notifications; US-032 builds NDR handling on top of the event processor; US-034 and US-060 follow the LLD (M.4 G13). | LLD Parts F to H; owner confirmed |
| Tokens and secrets | `ShiprocketTokenManager` keeps the token in Redis (`shiprocket:token`), refreshed after 216 hours or on a 401, one refresh at a time through a Redis lock; credentials and the webhook token come from the environment; startup fails fast with `provider=shiprocket` and missing credentials. | LLD C.3, C.11 |
| Quote cache (G12) | Redis, key pickup pincode, delivery pincode, weight band (500 g), declared-value band (1,000 rupees), TTL `QUOTE_CACHE_MINUTES`; stores the partner courier list before markup, so an Admin markup change applies at once. Fail-open. | LLD C.5 |

### 3.4 Data model

```sql
-- V48__delivery_eligibility.sql (taxonomy)
ALTER TABLE categories ADD COLUMN delivery_eligibility VARCHAR(20) NOT NULL DEFAULT 'UNKNOWN';
ALTER TABLE categories ADD CONSTRAINT chk_categories_delivery_eligibility
    CHECK (delivery_eligibility IN ('ELIGIBLE', 'NOT_ELIGIBLE', 'UNKNOWN'));
```

`V49__shipping_partner.sql` (shipping, cart, order):

| Object | Content |
|---|---|
| `pickup_locations` | As LLD C.4: `seller_id`, `address_id`, `address_hash`, `partner`, `partner_nickname` (`VX-` plus a short id, no personal data), `status` (`ACTIVE`, `PENDING_VERIFICATION`, `FAILED`), `consent_at`, UNIQUE (`partner`, `address_id`, `address_hash`); then `ALTER TABLE shipments ADD CONSTRAINT fk_shipments_pickup_location FOREIGN KEY (pickup_location_id) REFERENCES pickup_locations (id)` |
| `shipment_events` | As LLD C.4: raw partner events with `source` (`WEBHOOK`, `POLL`, `DEV`), `dedupe_key` (SHA-256 of AWB, status code and event time), `outcome` (`PENDING`, `APPLIED`, `IGNORED`, `UNKNOWN_SHIPMENT`, `FAILED`), `attempts`, UNIQUE (`partner`, `dedupe_key`), the pending and per-shipment indexes; payload stored without personal data |
| `shipments` (added column) | `courier_substituted BOOLEAN NOT NULL DEFAULT FALSE` |
| `cart_items`, `orders` (added columns) | `shipping_courier_id VARCHAR(20)`, `shipping_courier_name VARCHAR(100)`, nullable; the courier the buyer picked. US-021 copies them from the cart line to the order. |
| `platform_settings` seeds | `SHIPPING_MARKUP_PERCENT` = 10 (plus `QUOTE_CACHE_MINUTES` and `TRACKING_POLL_MINUTES`; US-092 and US-112 did not seed them), `ON CONFLICT (setting_key) DO NOTHING` |

Raw events are deleted after 180 days by `ShipmentEventRetentionJob`; the applied history stays in `shipment_status_history`. HLD 02's `logistics_requests` is not created (LLD C.4).

### 3.5 API and flows

| Item | Design |
|---|---|
| Buyer delivery options | `GET /cart/items/{itemId}/delivery-options?addressId=` returns `delivery.couriers[]` (`courierId`, `name`, `cost` with markup, `etaDate`, `cheapest`, `fastest`) instead of one cost and date. Reasons: `ERROR_DELIVERY_NOT_AVAILABLE` (category not eligible, no or out-of-limit package, no pickup pincode, partner unavailable) and `ERROR_PIN_NOT_SERVICEABLE` (no courier for the pincode pair). With the stub provider the list has one entry, "Standard delivery". |
| Buyer choice | `PUT /cart/items/{itemId}/delivery` takes `courierId`; the server re-quotes, matches the courier, stores id, name, cost and ETA, and answers `ERROR_SHIPPING_CHANGED` (existing, 409, with the new options) when the price differs from `expectedShippingCost`, or `ERROR_COURIER_NOT_AVAILABLE` (new, 409) when the courier is gone. `ERROR_NO_DELIVERY_AVAILABLE` stays the checkout refusal (LLD 0.4). |
| Seller package fields | `UpdateListingDetailsRequest` already carries attributes by key; `weight_kg` and `dimensions_cm` become required for an eligible category; `ListingSchemaResponse` gains `deliveryEligibility` so the app knows when to show and require them. |
| Webhook | `POST /api/v1/webhooks/logistics`, `permitAll` in `SecurityConfig` beside `/api/v1/webhooks/payment`; token checked in constant time before the body is parsed (wrong or missing: 401, nothing stored); body limit 64 KB; each event inserted with `ON CONFLICT (partner, dedupe_key) DO NOTHING`; 200 even for an unknown AWB; 500 only when the insert failed. |
| Dev only | `POST /api/v1/dev/orders` (order fixture), `POST /api/v1/dev/shipments/{shipmentId}/schedule-and-book` (stand-in for US-026 and US-027), `POST /api/v1/dev/logistics/{awb}/events` (pushes a tracking event through the real processor, as `DevPaymentSimulationController` does for payments). All exist only in dev and test profiles. |

```mermaid
sequenceDiagram
    participant D as Dev trigger (US-027 later)
    participant T as ShipmentTransitionService
    participant B as ShipmentBookingService
    participant P as LogisticsPartnerPort (Shiprocket / mock)
    participant E as ShipmentEventProcessor
    D->>T: SELECT_SLOT, START_BOOKING
    D-)B: after commit: book(shipmentId)
    B->>P: ensurePickupLocation (pickup_locations reused)
    B->>P: findShipment(orderNumber) / createShipment
    B->>P: serviceability, assignCourier (buyer's courier)
    B->>P: requestPickup(date), label
    B->>T: BOOKED (order SCHEDULE_PICKUP)
    P-->>E: webhook or poll event
    E->>E: store raw event, apply once
    E->>T: advanceTo or move (shipment and order)
```

## 4. Implementation Steps

### 0. Workflow (CLAUDE.md section 5)
- [x] `git fetch`, then create the worktree `wt/US-122-backend` on `feature/US-122-shiprocket-delivery` from `origin/main`; create the same branch in `valuex-mobile` and `docs/US-122-shiprocket-delivery` in `Documents` from `origin/main`. Leave the other checkouts and their uncommitted work alone.
- [x] Re-check the next free Flyway numbers on `main` and open branches.
- [ ] **API verification (LLD G19), first coding task:** confirm every request field, status id and limit of LLD C.2 against the sandbox with the opt-in smoke test (step 4), using the API reference or the Postman collection if you can supply it, then correct C.2 and C.7.1 in the LLD. This also settles whether the sandbox accepts a webhook URL and token (otherwise tracking is tested by polling and the dev endpoint) and the minimum and maximum weight and size it accepts, which may change the limits above. **Not done:** nothing was run against Shiprocket (credentials not available to the build); the smoke test is written and G19 stays open.
- [x] Follow `Documents/CODING_STANDARDS.md`.

### 1. Database
- [x] `V48__delivery_eligibility.sql` and `V49__shipping_partner.sql` as in 3.4.

### 2. Backend - taxonomy and eligibility
- [x] Taxonomy importer: read the CSV column "Delivery Eligibility (Provisional)" per L3 row and set `categories.delivery_eligibility` with the mapping of 3.3; force vehicles and Real Estate to `NOT_ELIGIBLE`; validator rejects an unknown value with the row number. The import is skipped when the CSV checksum is unchanged, so `isUpToDate` also requires a delivery value on the leaf rows, otherwise existing databases would never get it. `CategoryLeaf` exposes `deliveryEligibility`.
- [x] `DeliveryEligibilityAdapter` (listing): eligible only when the L3 is `ELIGIBLE`, the listing has `weight_kg` and `dimensions_cm` within the limits, and the pickup place has a pincode (the typed-place fallback has none); whole vehicles and Real Estate return false first; every failure reads as `ERROR_DELIVERY_NOT_AVAILABLE`. With `provider=stub` or `mock` the weight and size rule is skipped so existing dev data keeps working.

### 3. Backend - package data on Item Details
- [x] `ListingDetailsService` and the attribute validation: `weight_kg` and `dimensions_cm` required for an `ELIGIBLE` category (`ERROR_VALIDATION` field errors with the limits, texts drafted in the PR), ignored and cleared otherwise; a live-listing edit of them is not a major edit and needs no new review. `ListingSchemaService` and `ListingSchemaResponse`: add `deliveryEligibility`. Existing tests and fixtures that save details for eligible categories gain the two values.
- [x] Extend the creation contract of US-092 (LLD B.5, B.7): `ShipmentCreationRequest` (order module, built by US-021's `OrderCreationService` and by the dev fixture) gains `listingId`, `courierId` and `courierName`; `ShipmentCreationAdapter` copies `weight_kg` and `dimensions_cm` from the listing through a new `shipping` port `ShipmentPackagePort` (adapter in `listing`), copies the courier, and sets `partner` from `valuex.shipping.provider`; `Shipment.forDelivery` takes them. The existing US-092 tests that build the request are updated. `ShippingQuoteRequest` gains `lengthCm`, `breadthCm`, `heightCm` (the stub ignores them).

### 4. Backend - shipping module
- [ ] `LogisticsPartnerPort` and records exactly as LLD C.3 (`serviceability`, `ensurePickupLocation`, `createShipment`, `findShipment`, `assignCourier`, `requestPickup`, `label`, `track`, `deliveryAction`, `parseWebhook`); `UnconfiguredLogisticsPartner` for `provider=stub` (refuses bookings with `ERROR_SHIPMENT_CREATION_FAILED`). **Not built:** `deliveryAction` (belongs to US-032); the rest is as listed.
- [x] `ShiprocketApi` (all paths and field names in one class), `ShiprocketLogisticsAdapter` (`RestClient`, connect 3 s, read 10 s, GET retried twice on 5xx or timeout, POST never retried blindly, every call timed in `shipping.partner.call{op,result}`), `ShiprocketTokenManager` (Redis token, lock for one refresh). `cod=0`, prepaid orders.
- [x] `MockLogisticsAdapter` (`provider=mock`, the dev and test default, refuses to start in other profiles like `PaymentProviderConfig`): serviceable unless the delivery pincode starts with 9; three deterministic couriers (cheap and slow, middle, dear and fast) so courier choice is testable; ids derived from the order number; switches to force a failure at a step and to drop a chosen courier. `ShippingProviderConfig` selects the beans; `ValuexProperties.ShippingSettings` holds the YAML of LLD C.11.
- [x] `ShippingMarkup` (reads `SHIPPING_MARKUP_PERCENT` on every call, applies it, rounds up to the rupee); `FulfilmentSetting` (now `PICKUP_MAX_RESCHEDULES`, `DELIVERY_MAX_ATTEMPTS`, `PICKUP_SLA_HOURS`) gains `SHIPPING_MARKUP_PERCENT`, `QUOTE_CACHE_MINUTES` and `TRACKING_POLL_MINUTES`, with decimal support for the markup (the registry parses whole numbers only today; a per-key flag, as noted for `CheckoutSetting`) and `FulfilmentSettingTest` updated.
- [x] `PartnerShippingQuoteAdapter` (`ShippingQuotePort`, `provider != stub`): chargeable weight `max(actual, L x B x H / 5000)` (divisor to verify, LLD G19), cache of 3.3, `serviceability`, every courier priced through `ShippingMarkup`, ordered by price, flagged `cheapest` and `fastest`; empty list means not serviceable; partner down gives `ERROR_DELIVERY_NOT_AVAILABLE` and the metric `shipping.quote.failed`. `ShippingQuotePort.quote` becomes `quotes` and returns a list (stub: one entry). `validUntil` stays 10 minutes.
- [x] `PickupLocationService` and the `pickup_locations` entity and repository: reuse a row for the same address and hash, else `ensurePickupLocation`; requires `consent_at`; the courier gets the platform operations e-mail and the seller's verified mobile number.
- [x] `Shipment` entity: map the booking, package, courier and `pickup_location_id` columns US-092 left for US-122, plus the pickup columns booking reads (`pickup_address`, `pickup_date`, `pickup_slot`; US-027 owns the real writes, the dev trigger writes them now), with domain methods for each booking step so the status field is still only changed through `ShipmentTransitionService`.
- [x] `ShipmentBookingService.book(shipmentId)` as LLD C.6: steps `LOCATION`, `ORDER` (ask `findShipment` before any create), `COURIER` (the buyer's courier; closest alternative when gone, G16), `PICKUP` (date refused: next working day once), `DONE` (`ShipmentTransitionService.move(BOOKED)`); each step saves its result and the next `booking_step` in a short transaction; retryable failures set `booking_next_try_at` with back-off 1, 5, 15, 60 and 240 minutes; every failure also writes `booking_error` (for example `ERROR_SHIPMENT_CREATION_FAILED` or `ERROR_NO_LOGISTICS_AVAILABLE`, at most 60 characters), because the seller's Incoming Orders card (US-112) already shows it as `bookingError`, and a successful booking clears it; after 5 attempts `BOOKING_FAILED`, `ShipmentBookingFailedEvent` (seller notification, support escalation through the Sprint 6 adapter of LLD M.4 G14). `ShipmentBookingJob` (every minute, `FOR UPDATE SKIP LOCKED` on `idx_shipments_booking_due`); first attempt after commit on an async executor. Records `booked_cost`, the metric `shipping.cost_difference`, and `shipping.shipment.substituted`.
- [x] Webhook and processing as LLD C.7: `LogisticsWebhookController`, `LogisticsPartnerPort.parseWebhook`, personal data stripped from stored payloads, `ShipmentEventProcessor` (every 30 seconds and right after a webhook commits, `SKIP LOCKED`, oldest first per shipment, status mapping of LLD C.7.1 by label through `ShipmentTransitionService.advanceTo` or `move`, outcomes `APPLIED`, `IGNORED`, `UNKNOWN_SHIPMENT`, `FAILED` after 5 attempts with the metric `shipping.event.failed`). Pickup exception, NDR and RTO handling beyond the plain shipment move is left to US-028 and US-032 through a handler interface the processor calls.
- [x] `ShipmentTrackingPollJob` (LLD C.8: moving shipments with no event for 6 hours, 100 per run, `source = POLL`, same dedupe key as the webhook) and `ShipmentEventRetentionJob` (180 days).
- [x] `ShippingErrors`: the three story codes with their texts (LLD 0.4) and `ERROR_COURIER_NOT_AVAILABLE` (new). Metrics as named above. Logs carry order ids, shipment ids and AWBs only. `package-info.java` updated.
- [x] `ShiprocketLiveSmokeTest` (skipped unless sandbox credentials are in the environment, like `LiveKitLiveSmokeTest`): login, serviceability, add pickup location, create order, assign courier, request pickup, label, track, and a probe of the weight and size limits. You keep `SHIPROCKET_API_EMAIL`, `SHIPROCKET_API_PASSWORD` and `SHIPROCKET_WEBHOOK_TOKEN` in local environment variables; do not paste them in chat.

### 5. Backend - cart hand-over and the mocks
- [x] `cart`: `DeliveryOptions.DeliveryOption` carries `couriers[]`; `DeliveryChoiceService.choose` takes `courierId`, re-quotes, matches it and stores id, name, cost and ETA; `CartRepository`, `CartItemRow`, `CartLine.Delivery` and `GET /cart` carry the courier; reasons per 3.5; `CartController` OpenAPI text; existing tests updated.
- [x] `order`: the two courier columns on the `Order` entity; `DevOrderSimulationService` and controller, and `OrderTestFixture` (3.2); the dev schedule-and-book trigger (it also confirms the package and moves the order to `SELLER_PROOF_UPLOADED`, using the real Start Packing result when the seller already did it) and `DevLogisticsSimulationController`. The fixture creates the shipment through `ShipmentCreationPort` so the order appears in the seller's Incoming Orders page (US-112).

### 6. Mobile (`valuex-mobile`)
- [x] `features/listing`: `weight_kg` and `dimensions_cm` fields shown and required when `deliveryEligibility` is `ELIGIBLE` ("Packed size and weight", weight in kg with a decimal keyboard, length, breadth and height in cm, the limits of 3.3, help text "Used to book a courier. Measure the item as it will be packed"), hidden otherwise; values kept on edit; the schema model gains `deliveryEligibility`.
- [x] `features/cart` (`delivery.dart`, `delivery_providers.dart`, `delivery_screen.dart`, `delivery_format.dart`, `cart_error_messages.dart`): list every courier with name, price and estimated date, the labels Cheapest and Fastest, a sort by price or speed, one selected courier sent as `courierId`; the cart line summary shows the courier; reason texts for `ERROR_DELIVERY_NOT_AVAILABLE`, `ERROR_PIN_NOT_SERVICEABLE` (try another address) and `ERROR_COURIER_NOT_AVAILABLE` (the list reloads); the shipping-above-price notice uses the chosen courier's cost; delivery terms version `DELIVERY-2` with the sentence on sharing with the courier (LLD C.12).
- [x] `app_en.arb` and `app_hi.arb`: every new text in English and Hindi; `flutter gen-l10n`; 320 px width and 200 percent text; 48 dp targets, brand design tokens only.

### 7. Docs (with the code, CLAUDE.md 5.10)
- [x] Sprint 6 LLD Part C: "As built" block, closing the US-122 hand-offs written in B.7 (package size, `partner`, courier) and noting that US-112's `bookingError` is now filled; and the two **owner overrides** recorded in S5, S6, M.4 G4 and C.5 (markup, buyer-picked courier) and in the 0.3 settings table (`SHIPPING_MARKUP_PERCENT`); change-log row; correct C.2 and C.7.1 from the smoke test (G19).
- [x] Sprint 5 LLD: B.3, B.6 and E.5 (stand-in replaced, shipment created with the order, delivery option shape); HLD 02 (`logistics_requests` not created), HLD 03 and HLD 07 (webhook path and auth); `user-stories.md` (built note and decisions on the seven open items); `Sprint-plan.md` (US-122 row); taxonomy CSV note.
- [x] `Documents/Manual Testing Guides/US-122-Testing-Guide.md` using the mock provider and the dev endpoints, then once against the sandbox.

### 8. Quality gates (CLAUDE.md 5.7 and 5.8)
- [ ] Build, Checkstyle, JaCoCo above 90% on new code, then SonarQube; fix every finding before pushing. `dart format`, `dart analyze --fatal-infos`, mobile coverage above 90%. **Open:** backend done (build, Checkstyle, JaCoCo, SonarQube gate OK); the mobile `dart format`, `dart analyze` and `flutter test` and mobile coverage must be run on a machine with pub access.
- [ ] Final tally against section 6, then ask before commit, push and PRs. **Tally:** section 8; commit, push and PRs approved by the product owner on 2026-11-28 (mobile PR as a draft until its checks run).

## 5. Test Plan (target above 90% on new and changed code)

| Area | Tests |
|---|---|
| Taxonomy import | Each CSV value maps as in 3.3; vehicles and Real Estate forced to `NOT_ELIGIBLE`; bad value fails with the row; an unchanged CSV still seeds an existing database; `CategoryLeaf` carries the value. |
| `DeliveryEligibilityAdapter` (AC1, AC4) | `ELIGIBLE` with package and pincode yes; `UNKNOWN`, `NOT_ELIGIBLE`, missing or out-of-limit package, no pincode all `ERROR_DELIVERY_NOT_AVAILABLE`; vehicle and Real Estate no even when the database says `ELIGIBLE`; stub and mock skip the package rule. |
| Package data (AC1) | Required for eligible categories with limits (0.05 to 30 kg, 1 to 150 cm), too many decimals, cleared for non-eligible; live edit keeps the status; schema `deliveryEligibility`; existing details tests updated. |
| `ShiprocketLogisticsAdapter` (WireMock, recorded samples) | Login and token reuse; 401 then one refresh under concurrency; expiry refresh; GET retry on 5xx, POST never retried; timeouts; every call's request body (`cod=0`, weight, size, pincodes, prepaid); credentials and tokens never logged. Live: `ShiprocketLiveSmokeTest` when credentials are set. |
| Quotes and markup (AC2) | All couriers returned, ordered by price, `cheapest` and `fastest` flags; empty list gives `ERROR_PIN_NOT_SERVICEABLE`; partner down gives `ERROR_DELIVERY_NOT_AVAILABLE`; markup 10 percent, 7.5 percent, 3 decimal places refused, 0 and 100 percent, rounding up to the rupee, a changed setting applies on the next quote, an invalid stored value falls back to 10; cache bands, hit, miss and Redis failure; mock rules; stub unchanged and unmarked; chargeable weight. |
| Cart delivery | Options list every courier; `PUT` with a courier stores id, name, cost, ETA; unknown courier gives `ERROR_COURIER_NOT_AVAILABLE`; price moved gives `ERROR_SHIPPING_CHANGED` with new options; existing cart tests updated. |
| `ShipmentCreationAdapter` (US-092 hand-off) | A delivery shipment is created with the listing's weight and dimensions, the buyer's courier and `partner`; a listing without a package still creates the shipment (the real partner then refuses to book); self-pickup unchanged; a second shipment for an order still refused; the US-092 tests updated for the extended request. |
| `PickupLocationService` | Reuse for the same address and hash, new row after an address edit; one partner call under parallel use; consent required; the operations e-mail is sent; no personal data in the nickname. |
| `ShipmentBookingService` (AC3, edge cases) | Happy path through all steps with each saved; failure at each step then resume without a duplicate partner order (create timed out but exists); the buyer's courier booked; courier gone books the closest alternative and sets `courier_substituted` with the buyer price unchanged; `booked_cost` stored and the cost-difference metric; every failure writes `booking_error` and success clears it (the US-112 card shows it); date refused then next working day; five failures end in `BOOKING_FAILED` and the event; back-off times; job picks only due shipments, `SKIP LOCKED` with two workers; package edited after the order does not change the booked shipment. |
| Webhook and events (AC3, edge cases) | Wrong or missing token gives 401 and stores nothing; valid event stored then applied; duplicate stored once; unknown AWB stored as `UNKNOWN_SHIPMENT` with 200; personal data stripped; out-of-order events produce inferred rows and never move a shipment backwards; every label of LLD C.7.1 maps; unmapped label stored and shown, no move; poll and webhook for one scan applied once; five failures end `FAILED`; retention job deletes after 180 days. |
| Integration (Testcontainers) | `V48` and `V49` apply and constraints hold; end to end with `provider=mock`: eligible listing with package, delivery options list three couriers with markup, choose one, `POST /dev/orders`, `schedule-and-book`, shipment booked with that courier, AWB, pickup date and label, order `PICKUP_SCHEDULED`, dev events move the shipment and order to delivered; duplicate event; forced failure and resume; concurrent bookings of one shipment book once. |
| Mobile | Package fields shown and required only for eligible categories; limits and error texts; courier list, labels, sort, selection sent as `courierId`; reason texts and courier-gone reload; terms `DELIVERY-2`; English and Hindi; 320 px and 200 percent text; semantics and 48 dp targets. |
| Manual | `US-122-Testing-Guide.md` with `provider=mock`, then once with the sandbox: eligible and non-eligible categories, mandatory package, serviceable and unserviceable pincode, courier list and choice, mock order, schedule-and-book, tracking events, duplicate event, forced failure, markup change in `platform_settings`. |

## 6. Validation Checklist

- [x] AC1: weight and size are captured, and required, on Item Details for `ELIGIBLE` categories, from a database policy.
- [x] AC2: delivery is offered only when at least one courier is returned for the seller pincode, the package and the buyer pincode, and the buyer can pick any of them; the two reason codes use the exact story texts in English and Hindi.
- [x] Markup: the buyer's shipping cost is the Shiprocket rate plus `SHIPPING_MARKUP_PERCENT` (default 10, decimals accepted), rounded up to the rupee, read on every quote; the shipment keeps the price the buyer paid (`quoted_cost`) and the booked cost.
- [x] AC3: every order has its shipment from creation (US-092); booking uses the buyer's courier, a reused pickup location, an AWB, a pickup request and a label; tracking is stored locally from webhook and polling.
- [x] AC4: whole vehicles and Real Estate are never delivery-eligible, including when the database says otherwise.
- [x] Edge cases each have a test: PIN not serviceable; courier change between quote and booking; partial failure reconciled before retry; duplicate webhook; weight or size changed after listing.
- [x] Error scenarios: the three story codes with their texts; `ERROR_COURIER_NOT_AVAILABLE` added.
- [x] Open items 1 to 7 recorded with their decisions in `user-stories.md` and the LLD.
- [x] No secret, token, phone, e-mail or full address in logs or metrics; webhook token checked in constant time before parsing; the webhook is the only new open path; its URL does not contain a forbidden word.
- [x] No code writes `orders.status` or `shipments.status` except through `OrderTransitionService` and `ShipmentTransitionService`.
- [x] Dev endpoints and the mock provider cannot run in a production profile.
- [x] Hand-offs written down: US-021 (create the shipment through `ShipmentCreationPort`, copy the cart line's courier and marked-up `shipping_amount` to the order, re-quote at checkout), US-026 (confirm the package), US-027 (consent, `SELECT_SLOT`, `START_BOOKING`, then `ShipmentBookingService`; US-112's Schedule Pickup and Reschedule Pickup buttons open it), US-028 and US-032 (handler interface of the event processor), US-029 (tracking API), US-116 (Admin field for `SHIPPING_MARKUP_PERCENT`).
- [x] The seller's Incoming Orders card (US-112) shows `bookingError` from `shipments.booking_error`; the booking writes and clears it.
- [ ] Checkstyle, build, SonarQube clean; `dart format` and `dart analyze --fatal-infos` clean; coverage above 90% in both repos. **Open for mobile:** see the line 179 note.

## 7. Decisions and Open Gaps

### 7.1 Owner's answers of 2026-11-27 (all still stand)

| # | Gap | Decision |
|---|---|---|
| G1 | Launch eligibility states | Agreed; Conditional maps to `ELIGIBLE` (3.3). |
| G2 | Weight and size | Mandatory for eligible categories; Shiprocket documentation could not be opened from this environment, so the requirement and the limits are confirmed in the sandbox smoke test (step 0 and 4). |
| G3 | Shiprocket account | Account and sandbox exist; credentials stay in local environment variables. |
| G4 | Booking timing | Version 1 said "at order confirmation"; the owner then chose the LLD behaviour: booking starts when the pickup is scheduled, with a dev trigger until US-027. |
| G5 | Shipping charge | 10 percent markup, Admin-configurable, decimals allowed (overrides LLD S5). |
| G6 | Courier choice | The buyer picks from all couriers (overrides LLD S6). |
| G7 | Pickup address and consent | Agreed; consent stored per pickup address. |
| G8 | Other stories | Confirmed, including US-028 (Shiprocket's own pickup). |
| G9 to G15 | Error codes, LLD, migration number, quote cache, importer, endpoints, mock order source | Agreed in version 1; restated here against the LLD (G10 "no LLD section" no longer applies; G11 numbers are V47 and V48 in version 2; renumbered to V48 and V49 on 2026-11-28 because US-026 took V47; G14's two public endpoints are dropped because the LLD gives the tracking API to US-029 and rescheduling to US-027, see 7.2). |
| G16 | Courier gone at booking | Closest alternative by ETA then price; buyer price kept; platform absorbs. |
| G17 | Admin-configurable markup | Registry setting now, Admin screen with US-116; decimals accepted. |
| G18 | GST on the markup | One shipping amount, no breakdown; finance decides the tax. |
| G19 | Package data required at Item Details save | Agreed (matches the LLD). |

### 7.2 Changes from the approved version 1, and what still needs your confirmation

| # | Change or question | Proposal |
|---|---|---|
| C1 | Version 1 was approved on documents that were out of date: US-092 had already created the shipments table and lifecycle, and the LLD already had Part C. | Rebased as above; you chose to keep your decisions G5 and G6 and to follow the LLD for the rest. |
| C2 | The LLD says "no markup" and "automatic courier" (S5, S6, M.4 G4); the owner decided otherwise. | The LLD is updated in step 7 so the documents agree. Finance should confirm how the markup and the absorbed differences are booked (LLD M.4 G4). |
| C3 | Markup rounding: version 1 said 2 decimal places, the LLD says rounded up to the whole rupee. | Round up to the rupee after the markup (the LLD, one price shown to the buyer). Say if you prefer 2 decimals. |
| C4 | Version 1's `GET /orders/{id}/shipment` and seller retry endpoints are dropped. | The LLD gives the tracking API to US-029 and reschedule to US-027; the booking job retries by itself. Say if you still want either now. |
| C5 | Booking needs the order in `SELLER_PROOF_UPLOADED`, which US-112 and US-026 produce. | The dev trigger advances the order with a `SYSTEM` actor and copies the package; it is removed from the dev profile when those stories ship. |
| C6 | Weight and size limits: 0.05 to 30 kg and 1 to 150 cm (LLD) replace version 1's 50 kg and 200 cm. | LLD limits, adjusted after the sandbox probe. |
| C7 | Seller consent text and `DELIVERY-2` terms need legal review (LLD M.4 G6). | Drafted in the PR; legal review does not block development, only the production switch. |
| C8 | Production switch depends on the Shiprocket plan allowing webhooks (LLD M.4 G7). | Polling alone is a complete fallback; the sandbox probe tells us. |
| C9 | **Review of `main` on 2026-11-28 (US-112 merged, LLD 0.6).** US-112 made Start Packing real, so the dev trigger no longer has to fake it. The seller card reads `shipments.booking_error`, so the booking must write it. B.7 says US-092 left the package size, `partner` and courier to US-122, and its `ShipmentCreationRequest` has no listing or courier. `FulfilmentSetting` holds only three keys. The shipment's `markup_percent` column in version 2 would have shown a percent that can change between quote and booking. | Applied above: dev trigger moves `CONFIRM_SHIPPING` only if still needed; booking writes and clears `booking_error`; creation request and adapter extended (step 3); the three new settings are added (step 4); the `markup_percent` column is dropped (the shipment keeps `quoted_cost` and `booked_cost`). No migration number, API or decision from your answers changed. |

## 8. Implementation notes (2026-11-28)

Deviations from this plan found while building, all recorded in the Sprint 6 LLD C.14:

- **Package data** is stored in four columns on `listings` (`package_weight_kg`, `package_length_cm`, `package_breadth_cm`, `package_height_cm`, with `chk_listings_package`: all four set and above zero, or all four empty) instead of Common attributes `weight_kg` and `dimensions_cm`; they are common fields like quantity and condition. The limits are unchanged. The request, the draft response and the schema flag are `packageWeightKg`, `packageLengthCm`, `packageBreadthCm`, `packageHeightCm`, `packageDetails` and `deliveryEligible`.
- **`deliveryAction`** (NDR actions of C.3) is not built; it belongs to US-032.
- **Dev order** endpoint `POST /api/v1/dev/orders {cartItemId}` and the shipment endpoints exist as planned in 3.2.
- **Live check:** `ShiprocketLiveSmokeTest` is opt-in (skipped without `SHIPROCKET_API_EMAIL`); no call to Shiprocket was made in the build, so G19 stays open and the sandbox probe in TC-012 of the testing guide is the first real check.
- **Mobile:** the tools to run `flutter pub get`, `flutter gen-l10n`, `dart analyze`, `dart format` and `flutter test` could not reach pub.dev from the build machine (TLS interception); the generated localization files were rebuilt with `flutter gen-l10n`, and the mobile checks must be run on a machine with working pub access before merge.

**Final tally against section 6 (2026-11-28):**

| Item | Result |
|---|---|
| AC1 packed size on Item Details from the database policy | Met: `categories.delivery_eligibility`, `deliveryEligible` in the schema, four required fields; backend and mobile tests |
| AC2 courier list only when a courier is returned; two reason texts | Met: `ERROR_DELIVERY_NOT_AVAILABLE`, `ERROR_PIN_NOT_SERVICEABLE` in English and Hindi; `ShiprocketDeliveryIntegrationTest` |
| Markup | Met: `ShippingMarkup`, rounded up to the rupee, read on every quote |
| AC3 shipment, booking, tracking | Met with the mock courier and dev endpoints; **not run against Shiprocket** |
| AC4 vehicles and Real Estate never eligible | Met: forced by the importer and the adapter |
| Edge cases and error scenarios | Met: each has a unit or integration test; `ERROR_COURIER_NOT_AVAILABLE` added |
| Security: no personal data in logs, constant-time webhook secret, dev code limited to dev and test | Met (tests in `LogisticsWebhookControllerTest`, `ShippingProviderConfigTest`) |
| Backend Checkstyle, build, JaCoCo, SonarQube | Met: 4,368 tests, 0 violations, gate OK |
| Mobile `dart format`, `dart analyze`, `flutter test`, coverage | **Open:** not runnable here (pub.dev TLS); tests are written but have not been run |

**Status:** Approved (version 2, by the product owner, 2026-11-28, with all recommendations of section 7.2 accepted). Implementation finished 2026-11-28; commit, push and PRs approved by the product owner on 2026-11-28. Rebased on `main` after US-026 (migrations renumbered V48 and V49; the listing adapter is `ListingPackageAdapter`).

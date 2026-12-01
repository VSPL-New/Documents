# US-023 Implementation Plan: Order Creation and Tracking

## 1. Header

| Field | Value |
|---|---|
| Story | US-023: Order Creation and Tracking |
| Sprint | Sprint 5, Cart, Checkout & Payments (goal: enable secure transactions and escrow; exit criterion "Order tracking working") |
| Story points | 5 |
| Repos | valuex-backend, valuex-mobile |
| Dependency | US-021 (built 2026-11-30). Builds on US-029 (tracking, `BuyerOrderStatus`, `order.updated`), US-030/US-031 (Confirm Delivery, completion), US-112 (seller incoming orders) |
| Blocks | US-070 (order history), US-092; closes hand-offs from US-026, US-029, US-030, US-031, US-112, US-022 |
| LLD | [Sprint 5 LLD Part H](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#part-h---us-023-order-creation-and-tracking) (H.1, H.2), Part I (I.1 list API, for G1), 0.5 codes and notifications; [Sprint 6 LLD](../LLD/Sprint-6-Shipping-Delivery-LLD.md) G.2/G.6/G.8 (tracking), D (seller proofs), I.7/J.7 (receipt), A.8 (seller details button) |
| Design | Figma Make "Order Details" (two screenshots, 2026-12-01) and "My Orders" (screenshot, 2026-12-01), [Make file](https://www.figma.com/make/tzrpUwfrR0SYeyKkv1p0co/Mobile-App-UI-Design) |
| Branches | `feature/US-023-order-details` in valuex-backend and valuex-mobile, from up-to-date `main`; new worktrees |

## 2. Story Recap

**As a** buyer **I want to** track my order status **so that** I know when to expect delivery.

**Acceptance criteria**
- AC1: Given I have placed an order, when I view "My Orders", I see the order with its status: Awaiting Pickup, Picked Up, In Transit, Out for Delivery, Delivered.
- AC2: When I tap an order, I see a detailed timeline with timestamps.
- AC3: I see the shipping partner's details (if applicable).
- AC4: When the order status changes, I receive a push notification.

**Edge cases:**
- EC1: tracking not updated by the logistics partner;
- EC2: order stuck in one status for days;
- EC3: several items bought together from the same seller are separate orders, shipped separately;
- EC4: the logistics partner returns the item to the seller.

**Validation rules:**
- VR1: status must progress sequentially;
- VR2: timestamps must be in the correct order;
- VR3: status updates within SLA (pickup within 48 hours);
- VR4: the buyer can contact support if the status is stale for more than 24 hours.

**Error scenarios:**
- `WARNING_TRACKING_DELAYED`: "Tracking information not yet available"
- `ERROR_SHIPMENT_EXCEPTION`: "Delivery delayed due to logistical issues"

## 3. Design Reference

**What already exists (do not rebuild):**
- `BuyerOrderStatus.of(state, paymentOption)` for every order state (US-029, G.8).
- `GET /orders/{id}/tracking` with checkpoints, ETA, courier, flags and actions (`OrderTrackingService`, `ShipmentTrackingPort`), and the app's `TrackingScreen` (US-029).
- Buyer `ORDER_STATUS_CHANGED` for picked up, in transit and out for delivery; `RECEIPT_PROOF_REQUESTED` for delivered (US-030); `SHIPMENT_DELAYED`, `SHIPMENT_LOST`; `ORDER_PLACED`, `PICKUP_SCHEDULED` (seller).
- `order.updated` realtime on every **shipment** change (`OrderRealtimeListener`).
- The stale job (`TrackingStaleJob`, `TRACKING_STALE_HOURS` 24) and the pickup SLA job (`PickupSlaJob`, 48 hours) (VR3).
- Confirm Delivery (`/orders/{id}/receipt`) and the completion flow (US-030/031).

**Key design decisions (Part H, adapted to the Make design):**

1. **`GET /api/v1/orders/{orderId}`** returns `OrderDetailResponse` for the buyer or the seller of the order (404 for anyone else). Fields:
   - `orderId`, `orderNumber`, `createdAt`, `viewer` (`BUYER` or `SELLER`);
   - `buyerStatus` (existing enum), `deliveryMode`, `paymentOption`, `escrowProtected` (true for Pay Now, false for Pay at Pickup);
   - `item { listingId, title, imageUrl, price, condition }`;
   - `seller { id, displayName }`, and `buyer { displayName }` for the seller's view;
   - `progress`: the Make four steps `ORDERED`, `SHIPPED`, `IN_TRANSIT`, `DELIVERED`, each with `state` (`DONE`, `CURRENT`, `TODO`), `at` and `location` (from the tracking checkpoints), built server-side from the history so the order is always sequential (VR1, VR2);
   - `eta` and `etaSource` (from `ShipmentTrackingPort`);
   - `timeline`: history rows `{ code, at }` oldest first (AC2), localized by the app;
   - `shipment { courierName, awb, trackingUrl, shipmentState }` or null (AC3);
   - `deliveryAddress` (name, lines, masked phone) or `pickupAddress` with the seller's contact for self-pickup, shown only to the two parties (H.1);
   - `payment { itemPrice, shipping, buyerFee, total, paidAt }`;
   - `sellerProofs` (submitted packing photos, signed links; US-026 D hand-off) for the buyer, and `buyerProofs` (frozen receipt photos) for the seller after completion (US-031 G9);
   - `flags { stale, warning, exception }` (reused from tracking; H.1 "stale" for any open order unchanged for 24 hours);
   - `actions[]`: `TRACK`, `CONFIRM_RECEIPT`, `RATE_SELLER`, `CONTACT_SELLER`, `CONTACT_SUPPORT` (stale or exception).
2. **Notifications (AC4):** the remaining buyer statuses get `ORDER_STATUS_CHANGED` (G4): awaiting pickup (`PICKUP_SCHEDULED`), completed, cancelled, returned to seller (EC4). Each opens `/orders/{id}`.
3. **Realtime:** `order.updated` is also sent on `OrderStatusChangedEvent`, so a details page open on either side refreshes on order moves that have no shipment change (self-pickup, completion).
4. **Mobile:** `OrderDetailsScreen` at `/orders/:orderId` following Make (below), and the Make **My Orders** list if G1 is agreed.

**Make "Order Details" → app:**

| Make block | Source |
|---|---|
| Hero: status chip, "Arriving tomorrow", "By 7:00 PM · 3 May 2026", four steps with dates and hub, **Track live shipment** | `buyerStatus`, `eta` (date only, G6), `progress`; opens `TrackingScreen` |
| Copy icon (top right) | Copies the order number |
| Item card: "PRE-OWNED · LIKE NEW", title, price, "Qty 1 · Shipping included" | `item` (condition from the listing, G7) |
| "Payment protected · IN ESCROW" | `escrowProtected`; Pay at Pickup shows "Not protected by escrow" (US-022 hand-off) |
| Sold by: name, verified tick, rating and sales, "Usually replies in 5 min", **Chat**, **Call** | `seller`; rating, sales and reply time have no data (G5); Chat and Call (G8) |
| Delivery address with name and masked phone | `deliveryAddress` / `pickupAddress` |
| Payment summary, "Paid via UPI · 1 May 2026", **Download invoice** | `payment`; method and invoice (G9) |
| **Report an issue**, **Get help** | Coming soon (Sprint 8 disputes, Sprint 11 support) |

## 4. Implementation Steps

### 4.0 Workflow (CLAUDE.md §5)
- [x] Create `feature/US-023-order-details` in valuex-backend and valuex-mobile from up-to-date `main` (new worktrees; do not touch the main checkouts, which hold US-022 work).
- [x] Follow `Documents/CODING_STANDARDS.md`.

### 4.1 Database
- [x] No migration expected. `order_items` has `title`, `image_url`, `price`; `order_status_history` has the timeline; addresses are snapshots on `orders`. Condition comes through a listing port (G7). If G9 records the payment method, a column is added then.

### 4.2 Backend: order details
- [x] `order.application.dto.OrderDetailResponse` (records for item, party, progress step, shipment, address, payment, flags).
- [x] `order.application.service.OrderDetailService.view(userId, orderId)`:
  - reads the order (buyer or seller; deleted or another user's → `ERROR_ORDER_NOT_FOUND`), the item, the history, and the shipment through the existing `ShipmentTrackingPort`;
  - builds `progress` with a package-private `OrderProgress` helper (unit-tested per state, delivery and self-pickup);
  - decides `actions` (one `OrderDetailActions` helper, reusing `ReceiptService.CONFIRM_RECEIPT`/`RATE_SELLER` and the tracking flags);
  - photos through `PackingService.sellerProofs` and `OrderEvidencePort.links` for the receipt photos;
  - names through `OrderPartyDirectoryPort.displayNames`.
- [x] `order.api.OrderDetailController`: `GET /api/v1/orders/{orderId}` (OpenAPI lists 404).
- [x] Metrics `orders.detail.view{viewer}`.

### 4.3 Backend: notifications and realtime
- [x] `TrackingNotificationCopy` / `TrackingNotificationListener`: `ORDER_STATUS_CHANGED` also for `PICKUP_SCHEDULED` ("Awaiting pickup"), `COMPLETED`, `CANCELLED`, `RETURN_TO_SELLER` (G4); buyer only, dedupe per order and state, deep link `/orders/{id}` for these (the shipping ones keep `/tracking`).
- [x] `OrderRealtimeListener`: also `order.updated` with `{orderId, orderState}` on `OrderStatusChangedEvent`, to buyer and seller.
- [x] `OrderNotificationCopy.orderLink`: `ORDER_PLACED` opens `/orders/{id}` (was `/tracking`).

### 4.4 Mobile: order details
- [x] `features/order/domain/entities/order_detail.dart`, `domain/repositories/order_detail_repository.dart`, `data/order_detail_repository_impl.dart`, `data/mock_order_detail_repository.dart` (`SELLER_ORDERS=mock`).
- [x] `presentation/providers/order_detail_providers.dart` (`OrderDetailController`, refresh on `order.updated` for this order, pull to refresh).
- [x] `presentation/details/order_details_screen.dart` and widgets: `OrderHeroCard` (gradient, chip, ETA, four-step progress, Track live shipment), `OrderItemCard`, `EscrowProtectionCard`, `SoldByCard` (or `BoughtByCard` for the seller), `OrderAddressCard`, `PaymentSummaryCard`, the photo rows, and the bottom **Report an issue** / **Get help** buttons ("coming soon").
- [x] Stale and exception banners reuse the tracking texts (`WARNING_TRACKING_DELAYED`, `ERROR_SHIPMENT_EXCEPTION`) and offer Contact support (coming soon, as on tracking).
- [x] Routes: `RouteNames.orderDetails(id)` / `/orders/:orderId`; deep links `/orders/{id}` in `notification_deep_links.dart`.
- [x] Entry points:
  - US-112 seller card details button (replaces "coming soon");
  - order confirmation screen (US-021) "View order";
  - `ORDER_PLACED` and the new `ORDER_STATUS_CHANGED` notifications;
  - the My Orders list (G1).
- [x] English and Hindi ARB strings; 48 dp targets, headings, 200 % text at 320 px.

### 4.5 Mobile: My Orders (only if G1 is agreed)
- [x] `GET /api/v1/orders?page&size` buyer list (LLD I.1 rows) and `OrdersScreen` at `/orders` from the Profile hub "My Orders" row: Make cards (order ID, status chip, image, title, price, seller, date) with **Track Order**, **Confirm Delivery** (`CONFIRM_RECEIPT`), **Rate Seller** (coming soon); tapping a card opens Order Details.

### 4.6 Final steps (CLAUDE.md §5)
- [x] Backend `mvn clean verify` (JaCoCo above 90 % on new and changed code), Checkstyle, SonarQube; fix every issue.
- [x] Mobile `flutter analyze --no-pub`, `dart format` (after `.dart_tool/package_config.json` is in place), `flutter test --coverage --dart-define=SKIP_PIXEL_CONTRAST=true`.
- [x] Tally against Section 6; testing guide `Documents/Manual Testing Guides/US-023-Testing-Guide.md`.
- [x] Docs: Sprint 5 LLD H.3 "As built", Sprint 6 hand-off rows (A.8, D, I.7, J.7), `Sprint-plan.md`, `user-stories.md`, the US-112/US-029 guides' "Not testable yet" rows.
- [ ] Ask the user before commit, push and pull requests.

## 5. Test Plan

### Backend unit (JUnit 5, Mockito)
| Test class | Cases | Covers |
|---|---|---|
| `OrderDetailServiceTest` | buyer and seller views; another user and deleted order → 404; delivery and self-pickup; Pay Now vs Pay at Pickup (`escrowProtected`); address masking; seller proofs only once submitted; buyer proofs only to the seller after completion; actions per state; stale flag after 24 hours; no shipment before booking | AC1–AC3, VR4, EC1, EC2 |
| `OrderProgressTest` | each order state → the four steps; self-pickup; cancelled and returned; times taken from history in order | VR1, VR2, EC4 |
| `OrderDetailControllerTest` | `GET` delegates with the current user | API |
| `TrackingNotificationListenerTest` (extended) | the new statuses send once with `/orders/{id}`; shipping statuses unchanged | AC4, EC4 |
| `OrderRealtimeListenerTest` (extended) | order moves publish `order.updated` to both parties | realtime |

### Backend integration (Testcontainers)
- `OrderDetailIntegrationTest`: a paid delivery order through booking, pickup and delivery shows the right progress, timeline, courier and actions to the buyer and the seller; 404 for a third user; a self-pickup Pay at Pickup order shows no escrow; two orders from one checkout and one seller are separate (EC3); notifications for awaiting pickup and completion.

### Mobile (flutter_test, mocktail)
- Repository parsing (all blocks, unknown codes skipped); controller load, error, realtime refresh.
- `OrderDetailsScreen`: hero per status (in transit, delivered, completed, cancelled), Track live shipment opens tracking, copy order number, escrow vs not protected, seller vs buyer view, photos, banners and Contact support, coming-soon buttons, 200 % Hindi at 320 px.
- Notifications: new texts in both languages and the `/orders/{id}` deep link.
- My Orders (if G1): list, card buttons by actions, empty and error states.

## 6. Validation Checklist

| Item | Where handled | Done |
|---|---|---|
| AC1: My Orders with status | G1 (list), `buyerStatus` chip | [x] |
| AC2: timeline with timestamps | `progress` + `timeline` on details; full timeline on Tracking | [x] |
| AC3: shipping partner details | `shipment` block; Track live shipment | [x] |
| AC4: push on status change | 4.3 (with US-029/030/031 messages) | [x] |
| EC1: tracking not updated | `flags.stale`/`warning` banner (US-029 job) | [x] |
| EC2: stuck for days | stale flag + `CONTACT_SUPPORT`; pickup SLA job | [x] |
| EC3: same-seller items are separate orders | one order per item (US-021); integration test | [x] |
| EC4: returned to seller | `RETURN` status, notification, progress | [x] |
| VR1/VR2: sequential, ordered timestamps | `OrderProgress` from history; state machine | [x] |
| VR3: SLA (pickup 48 hours) | existing `PickupSlaJob` | n/a |
| VR4: contact support when stale > 24 h | `CONTACT_SUPPORT` action (coming soon until Sprint 11) | [x] |
| `WARNING_TRACKING_DELAYED`, `ERROR_SHIPMENT_EXCEPTION` | flags and banners | [x] |
| Hand-offs: seller details button, seller proofs, buyer proofs to seller, not-protected block, `CONFIRM_RECEIPT` entry | 4.2, 4.4 | [x] |
| Coverage above 90 %, Checkstyle and Sonar clean, testing guide, docs | 4.6 | [x] |

## 7. Open Gaps / Questions

All ten proposals were agreed by the product owner on 2026-12-01 and are now decisions.

| # | Gap | Decision (agreed 2026-12-01) |
|---|---|---|
| G1 | **AC1 says "My Orders"**, and Make has a My Orders list, but the LLD gives the list to US-070 (Sprint 5 Part I). | Build the Make My Orders list here (4.5) with a simple buyer `GET /orders` (all orders, newest first, paged), so AC1 is met; US-070 then adds the filter chips (Make: All, In Transit, Delivered, Cancelled…), the 2-year window and the history texts. |
| G2 | **Seller view.** Make shows only the buyer's page; US-112's details button needs one for the seller. | Same screen with `viewer: SELLER`: "Bought by {buyer}" instead of "Sold by", the seller's payout block omitted (US-024/085), buyer's frozen photos after completion (US-031 G9). |
| G3 | **Progress steps.** Make has four steps (Ordered, Shipped, In transit, Delivery); the story lists five statuses. | Four steps as Make; "Shipped" done at pickup; awaiting pickup shows Ordered as current; the chip carries the exact status. Self-pickup: Ordered, Ready for pickup, Collected, Completed. |
| G4 | **Which status changes notify (AC4).** Already sent: picked up, in transit, out for delivery, delivered (receipt request), completed (US-031), delayed, lost. | Add awaiting pickup, cancelled and returned to seller as `ORDER_STATUS_CHANGED`; completed already has `ORDER_CONFIRMED`/`ORDER_AUTO_CONFIRMED`, so no second message. |
| G5 | **Seller rating, sales count, verified tick, "Usually replies in 5 min"** have no data (ratings Sprint 8; `SellerReputationPort` answers no data). | Show name and the verified tick only if the seller is Aadhaar-verified (existing flag); hide rating, sales and reply time until Sprint 8. |
| G6 | **"By 7:00 PM"**: the ETA is a date only (partner `etd` or quote). | Show the date ("Arriving 3 May" / "Arriving tomorrow"), no time. |
| G7 | **"PRE-OWNED · LIKE NEW"**: `order_items` has no condition. | Read the listing's condition through `OrderListingPort` (the listing is kept after sale); hide the line when missing. |
| G8 | **Chat and Call buttons.** Chat exists (US-013) per listing and buyer; calls are switched off (`valuex.calls.enabled=false`). | Chat opens the existing thread for the listing; Call shows only when calls are enabled, else hidden. |
| G9 | **"Paid via UPI" and Download invoice**: payment method is not stored; no invoice story in Sprint 5/6. | Show "Paid on {date}" without method; Download invoice says coming soon (Sprint 10 invoices, to confirm). |
| G10 | **Report an issue / Get help**: disputes Sprint 8, support Sprint 11. | Coming soon, as on tracking and receipt. |

## 8. As Built (2026-12-01)

Implemented on `feature/US-023-order-details` (valuex-backend, valuex-mobile; new worktrees from `origin/main`). Details in [Sprint 5 LLD H.3](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#h3-as-built-2026-12-01). Deviations from this plan, and why:

| Plan | As built | Why |
|---|---|---|
| Separate `seller` / `buyer` and `deliveryAddress` / `pickupAddress` | One `counterparty` and one `address` (name, masked phone, lines) | The page shows one of each; simpler for the app |
| `payment.buyerFee` | `payment.fees` = total − item − shipping (never negative) | The order stores only those three amounts |
| `OrderDetailActions` helper | Two small private methods in `OrderDetailService` | Too small to warrant a class |
| `OrderEvidencePort.links` for the buyer photos | `PackingService.submittedProofs(orderId, party)`, also behind `sellerProofs` | Same rule (submitted, with a link) for both parties |
| 4.3 `ORDER_STATUS_CHANGED` for `COMPLETED` | Not sent | G4 decision: `ORDER_CONFIRMED` / `ORDER_AUTO_CONFIRMED` already tell |
| `CANCELLED` message | Not sent for a Pay at Pickup no-show (`CANCEL_PICKUP_NO_SHOW`) | `ORDER_PICKUP_CANCELLED` already tells both parties (US-022) |
| Call shown when calls are enabled (G8) | Never shown on order details | The app has no global calls switch; call permission comes per listing from the listing page |
| Stale "any open order unchanged for 24 hours" (H.1) | Delivery orders from `SHIPPING_MODE_SELECTED` to `DELIVERY_FAILED`, plus the courier flags | Self-pickup and orders waiting for the buyer are not stuck on the platform side |
| Order confirmation "Track order" | Renamed **View order**, opens Order Details | Self-pickup orders have no tracking; the details link to it |
| (not in plan) | Courier line "{courier} · AWB {awb}" in the hero | AC3: the shipping partner's details on the details page |
| (not in plan) | `TrackingBanner` made public in `tracking_screen.dart` | Reused by Order Details instead of copying it |

**Results:** backend `mvn clean verify` 5,167 tests pass, Checkstyle 0, JaCoCo 100 % lines on every new and changed class, SonarQube 0 issues in changed files (US-029's `ShiprocketDeliveryIntegrationTest` now expects 4 buyer status messages, the new one being awaiting pickup). Mobile: `flutter analyze` clean, 2,889 tests pass (the 2 known local `google_accessibility_test` failures aside), new and changed files 98 to 100 % covered, 93.0 % overall.

---

**Status:** Approved

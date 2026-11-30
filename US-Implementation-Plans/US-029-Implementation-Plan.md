# US-029: Shipment Tracking — Implementation Plan

## 1. Header

| Field | Value |
|---|---|
| Story ID | US-029 |
| Title | Shipment Tracking |
| Sprint | Sprint 6 — Shipping & Delivery (exit criteria: "end-to-end shipping operational", "logistics partner integration complete (Shiprocket, US-122)") |
| Story Points | 5 |
| Repos | valuex-backend, valuex-mobile |
| Dependency | US-028 (`Sprint-plan.md`). **Merged** (backend PR #100, Documents PR #314, 2026-11-29). |
| Blocks | US-030, US-032 (both depend on US-029) |
| State of the dependencies (2026-11-29, `origin/main`) | **Built:** `ShipmentEventProcessor` applies every courier status of C.7.1. A "Reached at Destination Hub", "In Transit" or "Misrouted" scan calls `advanceTo(IN_TRANSIT)`, "Delayed" calls `DELAY`, and "Lost" calls `REPORT_LOST`, which also publishes `ShipmentRefundRequestedEvent` and moves on to `INVESTIGATION_OPENED`. Every move writes a `shipment_status_history` row (with note, location and the courier's time) and publishes `ShipmentStatusChangedEvent`. `Shipment.recordPartnerEvent` sets `last_event_at` and `eta` (from the partner's `etd`). The order follows through `ShipmentOrderMapping`, so `OrderStatusChangedEvent` fires for `PICKED_UP`, `IN_TRANSIT`, `OUT_FOR_DELIVERY` and `DELIVERED`. `shipment_events` keeps every raw scan with its label, location and time. Other pieces in place: `ShipmentTrackingPollJob` (C.8); `SupportEscalationPort`; the setting `TRACKING_POLL_MINUTES`; the WebSocket gateway (US-130, `RealtimePublisher`); `/api/v1/admin/**` limited to `ADMIN` and `SUPER_ADMIN`; and in the app, US-112's order card with a details button that shows "Coming soon". **Missing:** see the list below this table. |
| Branches | `feature/US-029-shipment-tracking` in `valuex-backend` and `valuex-mobile` from an up-to-date `origin/main`, in worktrees `wt/US-029-backend` and `wt/US-029-mobile`. Documents: `docs/US-029-plan` (worktree `wt/US-029-plan`). |

**Not in place yet on `origin/main`:**
- **US-023 is not built.** There is no `GET /orders/{id}`, no buyer order screen, no buyer `ORDER_STATUS_CHANGED` notification and no realtime `order.updated` message. "My orders" in Profile shows "Coming soon". The LLD's G.3 and G.6 assume all of these exist (G1, G2, G10).
- A scan that does not change the state (for example a hub scan while the shipment is already in transit) refreshes neither `last_event_at` nor `eta` (G4).
- `shipments.escalated_at` is already used by the pickup SLA (G5).
- The settings `TRACKING_STALE_HOURS` and `LOST_INVESTIGATION_DAYS` are missing.
- The app has no `url_launcher`.

## 2. Story Recap

> **Update (2026-10-25, Shiprocket):** Tracking comes from Shiprocket webhooks (raw events stored first) with polling as a fallback (US-122).

**As a** buyer **I want to** track my shipment in real-time **so that** I know where my item is.

**Acceptance Criteria** (`user-stories.md`):
- Given the item has been picked up, when I view the order details, then I see these tracking updates:
  - picked up from seller;
  - at logistics hub;
  - in transit to destination;
  - out for delivery;
  - delivered.
- When the tracking status changes, then I receive a push notification.
- When I tap on tracking, then I see the estimated delivery date and the logistics partner's contact info.

**Edge Cases:**
- Tracking is not updated for more than 24 hours.
- The item is stuck at a hub.
- Delivery was attempted but the buyer was unavailable.
- The delivery address is wrong.
- The item is lost in transit.

**Validation Rules:**
- Tracking is updated at each checkpoint.
- The ETA is calculated from distance and the logistics SLA.
- The buyer can contact the logistics partner via the platform.
- Stale tracking is escalated to support automatically.

**Error Scenarios:**

| Code | Message |
|---|---|
| `WARNING_TRACKING_DELAYED` | Tracking not updated. We're investigating |
| `ERROR_DELIVERY_FAILED` | Delivery attempt failed. Contact logistics partner |
| `ERROR_ITEM_LOST` | Item cannot be located. Dispute process initiated |

## 3. Design Reference

- **[Sprint 6 LLD Part G](../LLD/Sprint-6-Shipping-Delivery-LLD.md#part-g---us-029-shipment-tracking)** (G.1 to G.7) is the main design.
  - **API:** `GET /api/v1/orders/{orderId}/tracking` for the buyer or seller of the order; anyone else gets 404.
  - **Checkpoints** come from `shipment_status_history` plus the hub scan from `shipment_events`. Codes: `PICKED_UP`, `AT_HUB`, `IN_TRANSIT`, `DELAYED`, `OUT_FOR_DELIVERY`, `DELIVERY_FAILED`, `DELIVERED`, `RETURNING`, `LOST`. Inferred steps keep their time.
  - **ETA:** the partner's latest `etd`, else the quote date. ValueX does not compute its own estimate.
  - **Contact:** courier name, AWB, tracking page and `CONTACT_SUPPORT`; no courier phone number.
  - **Flags:**
    - `stale` and `WARNING_TRACKING_DELAYED` when the last scan is older than `TRACKING_STALE_HOURS`.
    - `ERROR_SHIPMENT_EXCEPTION` while the shipment is delayed or a delivery has failed.
- **G.5 `TrackingStaleJob`** runs hourly:
  1. Poll the partner once.
  2. If tracking is still stale, move `IN_TRANSIT` to `SHIPMENT_DELAYED` and raise `TRACKING_STALE` once.
  3. After `LOST_INVESTIGATION_DAYS` with no scan, raise `SUSPECTED_LOST`.
  4. Support then uses the admin endpoints `report-lost` and `found`.
- **G.3 notifications:**
  - The buyer's status pushes come from US-023 (see G2 for the gap).
  - Sprint 6 adds `SHIPMENT_LOST` (both parties) and one "delivery delayed" push per delay. A hub scan does not notify.
  - `DELIVERY_FAILED` belongs to Part H.
- **G.6 mobile:**
  - `TrackingScreen` (route `/orders/:id/tracking`) with a timeline, attempt indicator, courier tracking page, the two banners, realtime refresh and pull to refresh.
  - The seller reaches it from US-112's details button.
  - The tracking card on `OrderDetailScreen` belongs to US-023.
- **[Part B.3](../LLD/Sprint-6-Shipping-Delivery-LLD.md#b3-state-machine):** `DELAY` exists only from `IN_TRANSIT`; `REPORT_LOST` from every moving state (actor `LOGISTICS` or `ADMIN`); `FOUND` from `INVESTIGATION_OPENED`.
- **[Sprint 5 LLD H.1](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#part-h---us-023-order-creation-and-tracking):** the buyer-facing status `BuyerOrderStatus` (`AWAITING_PICKUP`, `PICKED_UP`, `IN_TRANSIT`, `OUT_FOR_DELIVERY`, `DELIVERED`, …).
- **0.3 settings:** `TRACKING_STALE_HOURS` 24 (6 to 96), `LOST_INVESTIGATION_DAYS` 7 (1 to 30). **0.4 codes:** the three story codes and `ERROR_SHIPMENT_EXCEPTION` ("Delivery delayed due to logistical issues").
- **[US-028 plan](US-028-Implementation-Plan.md) G2 hand-off:** the app's English and Hindi text for `PICKUP_FAILED` and `PICKED_UP` comes with US-029.
- Coding conventions: `Documents/CODING_STANDARDS.md`.
- Cross-module access goes through ports. Here that is `order.application.port.ShipmentTrackingPort`, implemented in `shipping.infrastructure.order`, the same way as `PickupBookingPort`.

## 4. Implementation Steps

### 0. Workflow (CLAUDE.md §5)

- [x] Create the worktrees and branches `feature/US-029-shipment-tracking` (backend and mobile) from an up-to-date `origin/main`.
- [x] Do not touch the main working directories.

### 1. Backend: database (`V52__shipment_tracking.sql`)

- [x] Add the settings rows `TRACKING_STALE_HOURS` ('24') and `LOST_INVESTIGATION_DAYS` ('7'), and the matching `FulfilmentSetting` entries with their ranges.
- [x] Add these `shipments` columns:
  - `tracking_escalated_at TIMESTAMPTZ`
  - `lost_escalated_at TIMESTAMPTZ`
  - `eta_source VARCHAR(10)`, with a CHECK for `PARTNER` or `QUOTE`. Existing rows with an `eta` get `QUOTE` unless a partner event already set the ETA. (G5, G15)

### 2. Backend: keep tracking fresh (`shipping`)

- [x] `Shipment.recordPartnerEvent` sets `eta_source = PARTNER` when the courier gives an `etd`. A newer scan clears `tracking_escalated_at`, so a later stall escalates again (G5).
- [x] `ShipmentCreationAdapter` sets `eta_source = QUOTE` when the quote date is stored.
- [x] `ShipmentEventProcessor`: a resolved scan that moves nothing (`NO_MOVE`, a repeated or older `ADVANCE`, a refused `MOVE`) still calls `recordPartnerEvent(occurredAt, etd)`. That method only moves `last_event_at` forward, so an old scan cannot make tracking look fresher (G4).

### 3. Backend: tracking read model (`order` API, `shipping` data)

- [x] `order.application.port.ShipmentTrackingPort` has `TrackingView track(UUID orderId)`. Its records carry: courier name, AWB, tracking link, ETA and its source, shipment state, attempt count and maximum, checkpoints (code, time, place), last event time, and the escalation marker.
- [x] `shipping.infrastructure.order.ShipmentTrackingAdapter` builds the view:
  - **Checkpoints:**
    - `shipment_status_history` rows from `PICKED_UP` onward map to codes: `PICKED_UP`, `IN_TRANSIT` (also after `RESUME`), `SHIPMENT_DELAYED`→`DELAYED`, `OUT_FOR_DELIVERY`, `DELIVERY_FAILED`, `DELIVERED`, `RETURN_TO_SELLER`→`RETURNING`, `SHIPMENT_LOST`→`LOST`.
    - `DELIVERY_RESCHEDULED` and `INVESTIGATION_OPENED` are not shown.
    - Hub scans come from the shipment's `shipment_events`: a label containing "hub" becomes `AT_HUB`, whatever the event's outcome. Each hub scan time is shown once.
    - Rows are ordered by time, then id.
  - **Tracking link:** from a configurable template `valuex.shipping.tracking-url-template` (`{awb}` placeholder). It is null when no template or no AWB is set (G8).
- [x] `order.domain.BuyerOrderStatus` and `BuyerOrderStatusMapper` cover the Sprint 5 H.1 mapping for every `OrderState` (G11). US-023 reuses them.
- [x] `order.application.service.OrderTrackingService`:
  - Loads the order and allows only its buyer or seller. Anyone else, and a missing order, gets `ERROR_ORDER_NOT_FOUND` 404.
  - A self-pickup order gets `ERROR_ORDER_ACTION_NOT_ALLOWED` 409 (G12).
  - Builds `OrderTrackingResponse` as in G.2.
  - **Flags:**
    - `stale` and `warning = WARNING_TRACKING_DELAYED` when the shipment is moving (G6) and `last_event_at` (else the pickup time) is older than `TRACKING_STALE_HOURS`.
    - `exception = ERROR_SHIPMENT_EXCEPTION` while the shipment is `SHIPMENT_DELAYED`, `DELIVERY_FAILED` or `DELIVERY_RESCHEDULED`.
    - `exception = ERROR_ITEM_LOST` while it is `SHIPMENT_LOST` or `INVESTIGATION_OPENED`.
  - **Actions:** `CONTACT_SUPPORT` for any shipment that is not finished. `RESCHEDULE_DELIVERY` is left to US-032 (G3).
  - Before pickup, it answers 200 with no checkpoints and buyer status `AWAITING_PICKUP` (G12).
- [x] `order.api.OrderTrackingController` serves `GET /api/v1/orders/{orderId}/tracking`, with OpenAPI annotations as in `PickupController`.

### 4. Backend: stale tracking and loss (`shipping.application.service`)

- [x] `TrackingStaleJob` runs hourly (`valuex.shipping.job.tracking-stale-*`, switched off in tests like the other jobs) and calls `TrackingStaleService`.
- [x] `TrackingStaleService` handles moving shipments whose `last_event_at` is older than `TRACKING_STALE_HOURS`, oldest first, in batches, using `SKIP LOCKED`:
  1. Poll the partner once (`track(awb)` into `shipment_events`, reusing the poll job's code), then process pending events.
  2. If the shipment is still stale:
     - when it is `IN_TRANSIT`, apply `DELAY` with the `SYSTEM` actor;
     - when `tracking_escalated_at` is null, call `SupportEscalationPort.raise("TRACKING_STALE")` and set `tracking_escalated_at`.
  3. When there has been no scan for `LOST_INVESTIGATION_DAYS` and `lost_escalated_at` is null, raise `SUSPECTED_LOST` and set it.
  4. Count `shipping.tracking.stale{outcome}`.
- [x] `shipping.api.AdminShipmentController`, under `/api/v1/admin/shipments/{id}` (role checked by `SecurityConfig`):
  - `POST /report-lost` applies `REPORT_LOST` with the `ADMIN` actor (the refund request and investigation follow from B.3.1).
  - `POST /found` applies `FOUND`.
  - An invalid state answers `INVALID_STATE_TRANSITION`.
  - Every call is logged with the admin's id (G7).

### 5. Backend: notifications and realtime (`notification`, `realtime`)

- [x] **Buyer `ORDER_STATUS_CHANGED` (G2):**
  - Add `OrderTrackingNotificationListener`, running after commit on `OrderStatusChangedEvent`, for the order states `PICKED_UP`, `IN_TRANSIT`, `OUT_FOR_DELIVERY` and `DELIVERED` only.
  - Dedupe key `orderId:ORDER_STATUS:<state>`, so there is one push per state.
  - Params `orderId`, `orderNumber`, `status`. Copy is in `TrackingNotificationCopy`.
- [x] **`SHIPMENT_DELAYED`** goes to the buyer on `ShipmentStatusChangedEvent` when the new state is `SHIPMENT_DELAYED`. Text: `ERROR_SHIPMENT_EXCEPTION`. Dedupe key `shipmentId:DELAYED:<changedAt>`, so there is one push per delay.
- [x] **`SHIPMENT_LOST`** goes to the buyer and the seller when the new state is `SHIPMENT_LOST`. Text: `ERROR_ITEM_LOST`. HIGH priority.
- [x] **Push setup:**
  - `PushPolicy` rows: `ORDER_STATUS_CHANGED` (ORDERS, normal), `SHIPMENT_DELAYED` (ORDERS, normal), `SHIPMENT_LOST` (ORDERS, high).
  - `PushCopy` in English and Hindi for each.
- [x] **Realtime `order.updated` (G10):**
  - Add `RealtimeEvents.ORDER_UPDATED`.
  - An after-commit listener on `ShipmentStatusChangedEvent` sends `{orderId, orderState, shipmentState}` to the buyer and the seller through `RealtimePublisher`. Ids and codes only.

### 6. Mobile (`features/order/presentation/tracking`)

- [x] **Data:**
  - `OrderTracking` entity (checkpoint, courier, ETA, flags, actions).
  - `TrackingRepository` interface, with `TrackingRepositoryImpl` (Dio, `GET /orders/{id}/tracking`) and a mock implementation.
  - Riverpod `trackingProvider(orderId)`.
- [x] **`TrackingScreen`** (go_router `/orders/:orderId/tracking`):
  - Header: order number and buyer status chip.
  - ETA card, showing "Estimated delivery {date}" for a partner ETA and "Expected by {date}" for a quote ETA.
  - Courier card: name and AWB with a copy button.
  - "Open courier tracking page" when there is a link (`url_launcher`, G8).
  - Stale banner `WARNING_TRACKING_DELAYED`, and exception banner `ERROR_SHIPMENT_EXCEPTION` or `ERROR_ITEM_LOST`.
  - Vertical checkpoint timeline with localized code, time in India time and place.
  - Attempt indicator ("Attempt {n} of {max}") after a failed delivery.
  - "Contact support" (G9).
  - Empty state before pickup: "Tracking starts once the courier collects your item".
- [x] **Refresh:** pull to refresh, and a reload on the realtime `order.updated` for this order.
- [x] **Entry points (G1):**
  - Tapping an `ORDER_STATUS_CHANGED`, `SHIPMENT_DELAYED`, `SHIPMENT_LOST` or `PICKED_UP` notification opens the screen (`notification_deep_links.dart`).
  - The details button on US-112's card opens it for an order in the Shipped bucket; other buckets keep "Coming soon".
- [x] **Notification list text** (`notification_text.dart`, `notification_presentation.dart`) for the three new types, plus `PICKUP_FAILED` and `PICKED_UP` (US-028 G2 hand-off, G13).
- [x] **Strings:** English and Hindi ARB entries for every new string. The layout must work at 320 px and with 200 % text.
- [ ] Add `url_launcher` to `pubspec.yaml`, with an Android `<queries>` entry for https. **Not done:** it could not be fetched here; the link is copied instead (§8, decided 2026-11-30).
- [x] Run `dart format lib test` and `flutter analyze`; both must be clean.

### 7. Documentation (CLAUDE.md §5.10)

- [x] Sprint 6 LLD: version row; new section G.8 "As built"; correct G.3 and G.6 where US-023 was assumed; 0.3, 0.5 and B.2 rows for the new columns, types and realtime message; close hand-offs.
- [x] Sprint 5 LLD H.1: note that `BuyerOrderStatus` and the buyer `ORDER_STATUS_CHANGED` for shipping states are built by US-029.
- [x] `user-stories.md`: US-029 "Built" note. `Sprint-plan.md`: US-029 row with the plan link.
- [x] Testing guide `Manual Testing Guides/US-029-Testing-Guide.md`.

### 8. Quality gates (CLAUDE.md §5.7, §5.8)

- [x] Backend: `mvn clean verify` (JaCoCo gate), Checkstyle at 0, SonarQube scan with no new issues.
- [x] Mobile: `flutter test --coverage` with at least 90 % on new and changed files; analyze and format clean.

## 5. Test Plan

| Area | Tests | Covers |
|---|---|---|
| `ShipmentTrackingAdapter` | Checkpoint per history state. Inferred rows keep their times. Hub label gives `AT_HUB`, also when the event was `IGNORED`. Hub scans are not duplicated. Ordering is by time then id. `DELIVERY_RESCHEDULED` and investigation rows are hidden. Tracking link from the template, null without a template or AWB. | AC checkpoints, "at logistics hub" |
| `OrderTrackingService` | Buyer and seller allowed; a stranger and a missing order get 404; self-pickup gets 409. Stale flag: exactly at and past the threshold, only in moving states, the setting respected. Exception flag per state; lost flag. Actions per state. ETA source `PARTNER` and `QUOTE`. Before pickup: empty checkpoints and `AWAITING_PICKUP`. | AC ETA and contact, edge cases 24 h and lost, `WARNING_TRACKING_DELAYED` |
| `BuyerOrderStatusMapper` | One case per `OrderState` (parameterized). | H.1 mapping |
| `OrderTrackingController` | WebMvc: 200 shape, 404, 409, 401 without a token. | API contract |
| `Shipment` / `ShipmentEventProcessor` | A non-moving scan refreshes `last_event_at` and `eta`, but an older one does not. `eta_source` set. A new scan clears `tracking_escalated_at`. | G4, G5 |
| `TrackingStaleService` | Polls first and stops when the poll brings a scan. `IN_TRANSIT` stale moves to `SHIPMENT_DELAYED` and escalates once. `PICKED_UP` and `OUT_FOR_DELIVERY` stale escalate without moving. A second run does not escalate again. Escalates again after a new scan and a new stall. Suspected lost raised once after `LOST_INVESTIGATION_DAYS`. Metric counted. | "Stale tracking auto-escalated", "item stuck at hub" |
| `AdminShipmentController` | `report-lost` moves the shipment to `INVESTIGATION_OPENED` and publishes the refund request. `found` moves it to `RETURN_TO_SELLER`. Wrong state gets `INVALID_STATE_TRANSITION`. A non-admin gets 403. | "Item lost in transit", G.5 |
| Notification listeners and copy | `ORDER_STATUS_CHANGED` for the four states only, one per state. `SHIPMENT_DELAYED` once per delay. `SHIPMENT_LOST` to both parties. Copy and params; `PushPolicy` and `PushCopy` rows. | AC push on change, G.3 |
| Realtime listener | `order.updated` to the buyer and the seller with ids and codes only. | G.6 refresh |
| Integration (`ShiprocketDeliveryIntegrationTest`) | Courier events picked up → hub → in transit → out for delivery → delivered through the dev endpoint, then the tracking API timeline and the buyer's four notifications. Stale job on a real database. Lost via admin endpoint. | End to end |
| Mobile | Repository JSON mapping. `TrackingScreen`: timeline order and texts, ETA labels, copy AWB, tracking page button shown or hidden, banners, attempt indicator, empty state, error and retry, pull to refresh, realtime reload. Deep links for the new types. Shipped-bucket details button navigates. Notification texts in English and Hindi, including `PICKUP_FAILED` and `PICKED_UP`. Layout at 320 px and 200 % text. | AC, G.6, G13 |

## 6. Validation Checklist

- [x] After pickup, the buyer sees checkpoints for picked up, at logistics hub, in transit, out for delivery and delivered, with time and place.
- [x] The buyer gets a push for each of picked up, in transit, out for delivery and delivered, once each. A hub scan does not notify.
- [x] Tracking shows the estimated delivery date (partner's estimate, else the quote date) and the courier's name, AWB, tracking page and "Contact support".
- [x] No scan for `TRACKING_STALE_HOURS`: one poll first; if still stale, the stale banner shows, support is alerted once, and an in-transit shipment becomes delayed with one "delivery delayed" push.
- [x] Item stuck at a hub is handled as stale; after `LOST_INVESTIGATION_DAYS`, support is asked to confirm with the courier.
- [x] Delivery attempt failed or wrong address: the timeline shows the failed attempt and the attempt count, and the exception banner shows. The notification and reschedule are US-032 (G3).
- [x] Item lost (courier "Lost" or admin report): `ERROR_ITEM_LOST` to both parties, investigation opened, refund requested (event published; the refund itself is H.5).
- [x] `WARNING_TRACKING_DELAYED`, `ERROR_ITEM_LOST` and `ERROR_SHIPMENT_EXCEPTION` texts match 0.4; `ERROR_DELIVERY_FAILED` is left to US-032 (G3).
- [x] Only the buyer and seller can read tracking; anyone else gets 404. Admin endpoints need an admin role.
- [x] Hindi text for every new string and for `PICKUP_FAILED` and `PICKED_UP`.
- [x] Coverage ≥ 90 %, Checkstyle and Sonar clean, analyze and format clean.

## 7. Open Gaps / Questions

**Decided (2026-11-30):** the owner agreed to every proposal G1 to G15 as written.

| # | Gap | Proposal |
|---|---|---|
| G1 | **US-023 (buyer order details) and US-070 (order list) are not built**, so the buyer has no screen to open tracking from; "My orders" shows "Coming soon". LLD G.6 puts the tracking card on `OrderDetailScreen`. | Build `TrackingScreen` as its own route. The buyer reaches it from the push and notification list; the seller from the Shipped bucket's details button. The tracking card on `OrderDetailScreen` and the "Track" action are left to US-023, which can reuse the same provider. |
| G2 | **The acceptance criterion "push on tracking change" relies on US-023's buyer `ORDER_STATUS_CHANGED`, which does not exist.** The LLD gives no text for it. | Build the buyer `ORDER_STATUS_CHANGED` here, only for the four shipping states, one per state. Proposed texts: title "Order update"; bodies "Your item has been picked up", "Your item is on its way", "Your item is out for delivery", "Your item has been delivered" (Hindi alongside). US-023 extends the same listener to the other statuses. |
| G3 | "Delivery attempted but buyer unavailable", "wrong address" and `ERROR_DELIVERY_FAILED` are listed under US-029, but the LLD (G.3, G.4) gives the notification, the NDR window and `RESCHEDULE_DELIVERY` to US-032, Part H. | Keep them in US-032. US-029 shows the failed attempt on the timeline, the attempt count and the exception banner only. |
| G4 | A scan that moves nothing (a hub scan while already in transit, a repeated "in transit") updates neither `last_event_at` nor `eta`. A shipment moving between hubs would look stale, and a newer estimate would be lost. | The processor records the scan time and `etd` for every resolved scan, moving only forward in time. |
| G5 | "Escalate once" needs a marker. `escalated_at` is already set by the pickup SLA, so it would block the stale alert for a shipment escalated before pickup. | New columns `tracking_escalated_at` (cleared by a newer scan, so each new stall escalates once) and `lost_escalated_at` (once per shipment). |
| G6 | Which states count as "moving" for staleness. The state machine allows `DELAY` only from `IN_TRANSIT`. | Moving means `PICKED_UP`, `IN_TRANSIT`, `SHIPMENT_DELAYED` and `OUT_FOR_DELIVERY`. Before pickup, the pickup SLA (US-027) applies; failed-delivery states belong to US-032. Only `IN_TRANSIT` moves to delayed; the others get the flag and the alert only. |
| G7 | The admin `report-lost` and `found` endpoints have no screen until the Admin console (Sprint 10). The buyer's refund after a loss needs `EscrowRefundService` (H.5), which needs US-091 escrow (not built). | Build the two endpoints (Postman or curl only) as in G.5. The refund stays a published `ShipmentRefundRequestedEvent` with no listener; the text "Dispute process initiated" is used as written. |
| G8 | Tracking page address format is unverified (LLD G19), and the app cannot open links (no `url_launcher`; US-027 copied the label link instead). | Make it a configurable template `valuex.shipping.tracking-url-template`, defaulting to `https://shiprocket.co/tracking/{awb}` for the `shiprocket` provider and empty for `mock` and `stub`; check it once the account is live. Add `url_launcher` to the app. |
| G9 | `CONTACT_SUPPORT` has nowhere to go: the support module is Sprint 11, and the app has no support screen or address. | The button shows the existing "Coming soon" message until Sprint 11. Contact with the courier is through the tracking page and the AWB, as G.2 states. |
| G10 | The realtime `order.updated` message (LLD 0.5, US-023) does not exist on the server or in the app. | Add it here (ids and codes only, to buyer and seller, on every shipment change). The tracking screen reloads on it. US-023 reuses it. |
| G11 | The response's `buyerStatus` needs the Sprint 5 H.1 `BuyerOrderStatus` mapping (US-023, not built). | Build the enum and mapper in `order.domain` with a test per order state; US-023 reuses them. |
| G12 | Not in the LLD: what tracking returns before pickup and for a self-pickup order. | Before pickup: 200 with no checkpoints, the booked courier if any, and `AWAITING_PICKUP`. Self-pickup: 409 `ERROR_ORDER_ACTION_NOT_ALLOWED`. |
| G13 | US-028 hand-off: the app shows `PICKUP_FAILED` and `PICKED_UP` in English from the backend until their ARB entries exist. | Add the English and Hindi entries here. |
| G14 | The order detail `shipment` block (Sprint 5 H.1) cannot be filled because `GET /orders/{id}` does not exist. | Left to US-023; it calls the same `ShipmentTrackingPort`. |
| G15 | `etaSource` (`PARTNER` or `QUOTE`) cannot be told from `shipments.eta` alone. | New column `eta_source`, set to `QUOTE` at creation and to `PARTNER` by the first courier estimate. |

## 8. Implementation Notes (as built, 2026-11-30)

Built on `feature/US-029-shipment-tracking` (valuex-backend and valuex-mobile). LLD Part G.8 records the as-built design. Deviations from this plan, and why:

| Plan | As built | Why |
|---|---|---|
| §4 step 6 and G8: add `url_launcher`; "Open courier tracking page" | The button copies the courier's tracking link, with "Link copied. Open it in your browser". No new dependency. | `url_launcher` could not be fetched in the build environment (pub.dev TLS error through the proxy; not in the local mirror). Decided by the owner, 2026-11-30. Opening it in a browser is a follow-up. |
| §4 step 3 / G8: `valuex.shipping.tracking-url-template` | `valuex.shipping.shiprocket.tracking-url-template`, used only for `shiprocket` shipments | The template belongs to the partner; mock and stub shipments have no public page. |
| §4 step 2: `ShipmentCreationAdapter` sets `eta_source = QUOTE` | `Shipment.forDelivery` sets it whenever a quote date is given | One place for both factories; no adapter change needed. |
| §4 step 5 / G10: `order.updated` carries `{orderId, orderState, shipmentState}` | `{orderId, shipmentState}` | The shipment event does not carry the order state, and the app re-reads the tracking API on the message anyway. |
| §4 step 3: G.2 `flags.warning` only | Also `exception = ERROR_ITEM_LOST` while lost or under investigation | Needed for the lost banner (US-029 error scenario). |
| §4 step 6: the seller's `PICKED_UP` tap opens tracking | `PICKED_UP` still opens `/seller/orders`, the backend's deep link from US-028 | The seller reaches tracking from the Shipped order's details button. Changing the deep link would change a US-028 message. |
| — | `BuyerOrderStatus` maps the order states the Sprint 5 LLD does not list: payment failed → cancelled, delivery failed → out for delivery, return to seller → return, shipment lost → dispute | Every state needs a status (one test per state). |
| — | `PICKED_` added to the app's Orders tab prefixes | `PICKED_UP` (US-028) was falling into "Others". |
| — | `ShipmentTrackingPollJob.poll(list)` extracted, so the stale job polls the same way; it asks no partner when none is configured | Reuse, as G.5 "poll once first" asks. |
| — | Integration tests date the booking before scans sent in the past (`bookedBefore`) | US-092 places a scan older than the shipment's last change right after it. |
| §4 step 1: `V51__shipment_tracking.sql` | `V52__shipment_tracking.sql` | US-091 (backend PR #105, still open) takes `V51__escrow.sql`. Merge US-091 first: Flyway rejects two V51 migrations, and a dev database that ran V52 before V51 fails validation. |

**Results.**
- **Backend:** `mvn clean verify` passes: 4,694 tests, 0 failures, 13 skipped (opt-in live smoke tests and vips). Checkstyle 0. JaCoCo gate met. SonarQube shows no issues in changed files: the one it raised, in `OrderTrackingServiceTest`, is fixed; the existing `JwtTokenProvider` issue remains.
- **Mobile:** `flutter analyze` clean, `dart format` clean, full suite run (see the PR).

**Hand-offs closed:** the app's English and Hindi text for `PICKUP_FAILED` and `PICKED_UP` (US-028 G2).

**Left open:**
- US-023: order details card and `TRACK` action, and buyer statuses beyond the four shipping ones.
- US-032: failed delivery notification and reschedule.
- H.5 / US-091: refund after a loss.
- Opening the courier page in a browser (needs `url_launcher`).
- G19: confirm the Shiprocket tracking page address.

---

**Status:** Approved (2026-11-30)

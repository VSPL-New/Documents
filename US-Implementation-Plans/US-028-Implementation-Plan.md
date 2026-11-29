# US-028: Item Pickup by Logistics Partner — Implementation Plan

## 1. Header

| Field | Value |
|---|---|
| Story ID | US-028 |
| Title | Item Pickup by Logistics Partner |
| Sprint | Sprint 6 — Shipping & Delivery (exit criteria: "end-to-end shipping operational", "logistics partner integration complete (Shiprocket, US-122)") |
| Story Points | 5 |
| Repos | valuex-backend (the mobile Hindi copy for the new messages is G2) |
| Dependency | US-027 (`Sprint-plan.md`). **Merged** (backend PR #99, Documents PR #313, 2026-11-29). |
| Blocks | US-029 (tracking starts at "picked up"), US-060 (re-scoped away, G13 of the LLD) |
| State of the dependencies (2026-11-29, `origin/main`) | **Built:** `ShipmentEventProcessor` applies "Pickup Exception" and "Pickup Error" as `FAIL_PICKUP` and "Picked Up" as `advanceTo(PICKED_UP)`, but does nothing more (its Javadoc leaves the rest to US-028). `ShipmentPickupScheduler.reschedule(shipmentId, date, slot, actor)` is the entry point for automatic reschedules: it shares the `pickup_reschedules` counter and sets `booking_step = PICKUP`, and `ShipmentBookingTrigger` books on `RESCHEDULE_PICKUP`. `SupportEscalationPort` (log line and `support.escalation{reason}` metric). `PickupNotificationListener` / `PickupNotificationCopy` (seller messages `PICKUP_SCHEDULED`, `PICKUP_SCHEDULE_REMINDER`, `PICKUP_ESCALATED`). `ShipmentBookingService.nextWorkingDay` (skips Sunday). The order moves `PICKUP_SCHEDULED → PICKED_UP` on the shipment's `PICKED_UP` (`ShipmentOrderMapping`, US-092), which already sends the buyer `ORDER_STATUS_CHANGED` (US-023). US-112's queue shows a shipment in `PICKUP_FAILED` with the tag "Pickup failed" and `RESCHEDULE_PICKUP` while reschedules remain. Dev endpoint `POST /api/v1/dev/logistics/{awb}/events` pushes a courier event through the real processor. **Missing (built here):** the courier's reason on stored events, reason classes, the automatic reschedule, the final escalation, the seller's "pickup failed" and "picked up" messages. |
| Branches | `feature/US-028-pickup-events` in `valuex-backend` from an up-to-date `origin/main`, in worktree `wt/US-028-backend`. Documents: `docs/US-028-plan` (worktree `wt/US-028-plan`). |

## 2. Story Recap

> **Update (2026-10-25, Shiprocket):** the logistics partner is Shiprocket (US-122). Re-scoped in LLD Part F.1.

**As a** logistics partner **I want to** collect the item from the seller **so that** I can ship it to the buyer.

**Acceptance Criteria** (`user-stories.md`):
- Given I have a pickup assignment, when I arrive at the seller's location, then I verify the item against the order details.
- When I collect the item, then I mark "Picked Up" in the system, update the tracking status, and provide a receipt to the seller.
- When the pickup fails (seller unavailable), then I mark "Pickup Failed" and a reschedule is initiated.

**Edge Cases:** seller not available at the scheduled time; item doesn't match the description; item too large or heavy for the vehicle; multiple pickups from the same seller; seller refuses to hand over the item.

**Validation Rules:** photo proof of pickup required; pickup within the scheduled slot (±30 min grace); seller signature or confirmation captured; a failed pickup triggers an automatic reschedule.

**Error Scenarios:**

| Code | Message |
|---|---|
| `ERROR_SELLER_UNAVAILABLE` | Seller not available. Rescheduling pickup |
| `ERROR_ITEM_MISMATCH` | Item doesn't match order. Escalating to support |

## 3. Design Reference

| Source | Used for |
|---|---|
| [Sprint 6 LLD](../LLD/Sprint-6-Shipping-Delivery-LLD.md) **Part F (US-028)** | Re-scope (F.1), failure handling and reason classes (F.2), sequence (F.3), tests (F.4) |
| LLD 0.3, 0.4, 0.5 | `PICKUP_MAX_RESCHEDULES` 2 (shared by seller and automatic reschedules); `ERROR_SELLER_UNAVAILABLE`, `ERROR_ITEM_MISMATCH`, `ERROR_MAX_PICKUP_RESCHEDULES`; seller notification `PICKUP_FAILED` (`orders`, high) |
| LLD B.3, B.3.1, B.4 | `FAIL_PICKUP` from `PICKUP_SCHEDULED` / `PICKUP_ASSIGNED`; `RESCHEDULE_PICKUP` from `PICKUP_FAILED` (actor `SYSTEM`) refused at the limit; `CONFIRM_PICKUP` from `PICKUP_SCHEDULED` / `PICKUP_ASSIGNED`; the order's `CONFIRM_PICKUP` on `→ PICKED_UP`; no order move on a failure or reschedule |
| LLD C.7, C.7.1, C.14 | Event store, processor, label mapping ("Pickup Exception", "Pickup Error" → `FAIL_PICKUP`; "Picked Up", "Shipped" → `PICKED_UP`); the dev event endpoint |
| LLD E.8 (US-027 as built) | `ShipmentPickupScheduler.reschedule` is US-028's entry point with the `SYSTEM` actor; the reschedule booking path (`booking_step = PICKUP`, `reschedule_date` / `reschedule_slot`; a refused reschedule returns to `PICKUP_SCHEDULED` keeping the old date and `booking_error`); `SupportEscalationPort` (G14 decided) |
| LLD M.4 G10, G12, G13, G19 | Photo, signature and grace are not available from the partner; no shipment cancellation until Sprint 7; no courier app; Shiprocket field names and status ids still to verify |

**Key design decisions for implementation:**

- **No new API, no new table.** This story reacts to the courier's events that US-122 already stores. Everything runs inside the processor's per-event transaction.
- **One handler, called by the processor.** `ShipmentEventProcessor` calls `PickupExceptionHandler.onPickupFailed(...)` right after a `FAIL_PICKUP` it applied (LLD F.2 title). When the move was not applied (an old or repeated scan), the handler is not called, so a failure is handled, and escalated, once.
- **The courier's reason travels with the event.** The parser adds the courier's reason text to `PartnerEvent`, it is kept in the stored payload, and `PendingEvent` reads it back. It is written into the `FAIL_PICKUP` history note, as the LLD asks.
- **Reason classes in one table.** `PickupFailureReason.classify(text)`: `SELLER_UNAVAILABLE`, `ITEM_NOT_READY`, `ITEM_MISMATCH`, `PACKAGE_TOO_LARGE`, `OTHER` (default, including no text). Keywords are matched without case. The table is a first version until Shiprocket's reasons are verified (G19).
- **Automatic reschedule = the seller's reschedule with the `SYSTEM` actor.** Next working day after today in India time (`nextWorkingDay`, Sunday skipped, moved to a shared helper), the same slot. The limit is checked first, the same as the processor's `tryMove` does, so the transaction is never marked for rollback.
- **The receipt is a seller notification.** On the shipment's `PICKED_UP` the seller gets `PICKED_UP` ("Picked up by {courier}, AWB {awb}", order number, time); the buyer's update already exists (US-023).

## 4. Implementation Steps

### 0. Workflow (CLAUDE.md §5)

- [x] Worktree `wt/US-028-backend`, branch `feature/US-028-pickup-events` from an up-to-date `origin/main`; the main checkout is not touched.
- [x] Follow `Documents/CODING_STANDARDS.md` (ports and adapters, constructor injection, Javadoc on public types, Given/When/Then tests).

### 1. Backend: database

- [x] None expected. The reason goes in the existing `shipment_events.payload` (JSON) and in `shipment_status_history.note`. If implementation shows a need, the next migration is `V51` (`main` ends at `V50`).

### 2. Backend: carrying the courier's reason (`shipping`)

- [x] `LogisticsPartnerPort.PartnerEvent`: add `String reason` (nullable).
- [x] `ShiprocketWebhookParser`: read the reason from the latest scan's activity text, falling back to the payload's status reason fields. The field names are to be verified (G19) and are kept in `ShiprocketApi` with the other field names. The reason is cut to 200 characters and control characters are removed, as the event is stored. `MockLogisticsAdapter.parseWebhook` passes it through.
- [x] `ShipmentEventStore`: write `reason` into `payload` with `orderRef`, `location` and `etd`; `PendingEvent` gets `reason` from it.
- [x] Dev simulation: `CourierEventRequest` gets an optional `reason` (`@Size(max = 200)`) passed to `DevShipmentSimulationService.pushEvent`, so testers can send "Pickup Exception" with "Seller not available", "Item mismatch" and others.

### 3. Backend: reason classes (`shipping.domain`)

- [x] `PickupFailureReason` enum: `SELLER_UNAVAILABLE`, `ITEM_NOT_READY`, `ITEM_MISMATCH`, `PACKAGE_TOO_LARGE`, `OTHER`, with `autoReschedules()` (true for the first two and `OTHER`) and `static classify(String text)`. One ordered keyword table, for example "seller not available", "shipper not available", "door locked", "not contactable" → `SELLER_UNAVAILABLE`; "not ready", "not packed" → `ITEM_NOT_READY`; "mismatch", "wrong item", "different product" → `ITEM_MISMATCH`; "oversize", "overweight", "too large", "too heavy", "weight discrepancy" → `PACKAGE_TOO_LARGE`; anything else or empty → `OTHER`.

### 4. Backend: pickup failure handling (`shipping.application.service.PickupExceptionHandler`)

- [x] `onPickupFailed(UUID shipmentId, String reasonText)`, called by `ShipmentEventProcessor` in the event's transaction only after `FAIL_PICKUP` was applied (the processor's `MOVE` case for that trigger). The history note of the `FAIL_PICKUP` move is the label plus the reason ("Pickup Exception: Seller not available").
- [x] `SELLER_UNAVAILABLE`, `ITEM_NOT_READY`, `OTHER`:
  - reschedules left (`pickup_reschedules < PICKUP_MAX_RESCHEDULES`): `ShipmentPickupScheduler.reschedule(shipmentId, nextWorkingDay(today in Asia/Kolkata), shipment.pickupSlot, ShipmentActor.system())`; after commit `ShipmentBookingTrigger` books it. Publish `PickupFailedEvent` with outcome `RESCHEDULED`, the new date and slot, and the reschedules left.
  - none left: no reschedule; `SupportEscalationPort.raise("PICKUP_FAILED_FINAL", shipmentId, orderId)`; `PickupFailedEvent` with outcome `ESCALATED`.
- [x] `ITEM_MISMATCH`, `PACKAGE_TOO_LARGE`: no reschedule; `SupportEscalationPort.raise("PICKUP_ITEM_MISMATCH" or "PICKUP_PACKAGE_TOO_LARGE", ...)`; `PickupFailedEvent` with outcome `MISMATCH`.
- [x] Metric `shipping.pickup.failed{reason, outcome}`.
- [x] `PickupFailedEvent` (`shipping.domain`, a `DomainEvent`): shipment id, order id, seller id, reason class, outcome, new date, new slot, reschedules left. The seller id comes from `BookingOrderPort.bookingOrder(orderId)`, as `PickupBookedEvent`'s does.
- [x] Move `nextWorkingDay` from `ShipmentBookingService` to a small shared helper (for example `PickupDays.nextWorkingDay`) used by both. No behaviour change.
- [x] G4: `ShipmentStateMachine` adds `CONFIRM_PICKUP` from `PICKUP_FAILED` and `PICKUP_RESCHEDULED`, so `advanceTo(PICKED_UP)` reaches it from those states (a "Picked Up" scan is the truth). A waiting reschedule is cleared (`reschedule_date`, `reschedule_slot`, booking step) so `ShipmentBookingService` skips it; the order still moves `PICKUP_SCHEDULED → PICKED_UP`. LLD B.3 rows added.

### 5. Backend: notifications (`notification.application.listener`)

- [x] `PickupNotificationCopy.failed(...)`, type `PICKUP_FAILED`, priority HIGH, deep link `/seller/orders`, params `orderId`, `code`, `date`, `slot`, `reschedulesLeft`:
  - `RESCHEDULED`: title "Pickup failed", body "Seller not available. Rescheduling pickup. New pickup on {Tue, 2 Dec}. Tap Reschedule to choose another date" (`code` `ERROR_SELLER_UNAVAILABLE`; the "Reschedule" sentence only while reschedules remain after this one).
  - `ESCALATED`: body "Pickup failed again. Pickup can be rescheduled only twice. Contact support" (`code` `ERROR_MAX_PICKUP_RESCHEDULES`).
  - `MISMATCH`: body "Item doesn't match order. Escalating to support" (`code` `ERROR_ITEM_MISMATCH`).
- [x] `PickupNotificationCopy.pickedUp(...)`, type `PICKED_UP` (new, G1), priority MEDIUM: "Item picked up" / "Picked up by {courier}, AWB {awb}. Order {orderNumber}, {d MMM, h:mm a}". Params `orderId`, `orderNumber`, `courier`, `awb`, `pickedUpAt`.
- [x] `PickupNotificationListener`: `onPickupFailed(PickupFailedEvent)`; `onShipmentStatusChanged(ShipmentStatusChangedEvent)` for a new state `PICKED_UP` (seller from the event's `OrderParties`; the order number, courier and AWB from the shipment, time from the event context or now). Both run `AFTER_COMMIT`, in-app and push, idempotent as today.
- [x] `PushCopy` (English and Hindi) and `PushPolicy` (`orders`): rows for `PICKUP_FAILED` (high) and `PICKED_UP`.

### 6. Documentation (CLAUDE.md §5.10)

- [x] LLD Part F: "As built" section (F.5); version row 1.0; 0.5 table gets `PICKED_UP`; G10 and the open gaps below closed with the owner's answers.
- [x] `user-stories.md` US-028 built note; `Sprint-plan.md` row (plan link, built date, summary).
- [x] `Manual Testing Guides/US-028-Testing-Guide.md` (using the dev event endpoint with `reason`).

### 7. Quality gates (CLAUDE.md §5.7, §5.8)

- [x] `mvn clean verify` green, coverage of new and changed classes ≥ 90%, Checkstyle clean, SonarQube scan with no new issues.

## 5. Test Plan

| Test | Covers |
|---|---|
| `PickupFailureReasonTest` (parameterized) | Every class from typical texts; mixed case and extra spaces; empty and unknown text → `OTHER`; `autoReschedules()` per class |
| `PickupExceptionHandlerTest` | Seller unavailable with 0 and 1 reschedules used → reschedule to the next working day in India time with the same slot, `SYSTEM` actor, event `RESCHEDULED`; Saturday failure → Monday; at the limit → no reschedule, `PICKUP_FAILED_FINAL` raised once, event `ESCALATED`; `ITEM_NOT_READY` and `OTHER` reschedule; `ITEM_MISMATCH` and `PACKAGE_TOO_LARGE` never reschedule even with reschedules left, escalation raised; metric tags |
| `ShipmentEventProcessorTest` (extended) | Handler called once after an applied `FAIL_PICKUP` with the reason; not called for an ignored repeat scan or for a "Pickup Exception" on a shipment already `PICKUP_FAILED`; history note holds the reason |
| `ShiprocketWebhookParserTest`, `ShipmentEventStoreTest` (extended) | Reason read from the sample payload, cut to 200 characters; stored and read back in `PendingEvent`; missing reason → null |
| `PickupNotificationCopyTest`, `PickupNotificationListenerTest` (extended) | Three `PICKUP_FAILED` texts and params; "Reschedule" sentence only while reschedules remain; `PICKED_UP` text and params; listener ignores other states; push copy and policy rows |
| `PickupEventsIntegrationTest` (Testcontainers, through the dev event endpoint and the real processor, `mock` partner) | F.4: exception → reschedule → booked again (order stays `PICKUP_SCHEDULED`) → "Picked Up" → shipment and order `PICKED_UP`, seller receipt; second and third failures → escalation at the limit; mismatch → stays `PICKUP_FAILED`, escalated; "Picked Up" straight from `PICKUP_SCHEDULED` without "Out for pickup"; repeated webhook delivery of one scan handled once |
| `ShipmentStateMachineTest`, `ShipmentTransitionServiceTest` (extended, G4) | `CONFIRM_PICKUP` from `PICKUP_FAILED` and `PICKUP_RESCHEDULED`; the waiting reschedule cleared and its booking skipped; the order moves to `PICKED_UP`; integration: "Picked Up" after a mismatch escalation and while a reschedule is waiting |
| `DevShipmentSimulationControllerTest` (extended) | Optional `reason`, `@Size` validation |

## 6. Validation Checklist

| Item | How it is met |
|---|---|
| AC: verify item, mark "Picked Up", update tracking | The courier's "Picked Up" scan → shipment and order `PICKED_UP` (built in US-122/US-092; covered end to end here) |
| AC: provide receipt to seller | `PICKED_UP` seller notification with courier, AWB, order number and time |
| AC: pickup fails → "Pickup Failed", reschedule initiated | "Pickup Exception" → `PICKUP_FAILED` → automatic `RESCHEDULE_PICKUP` and a new pickup request |
| Edge: seller not available | `SELLER_UNAVAILABLE` → reschedule, `ERROR_SELLER_UNAVAILABLE` message |
| Edge: item doesn't match description | `ITEM_MISMATCH` → escalation, `ERROR_ITEM_MISMATCH` message |
| Edge: item too large or heavy | `PACKAGE_TOO_LARGE` → escalation |
| Edge: multiple pickups from the same seller | Each order has its own shipment and AWB; nothing to merge (LLD F.2) |
| Edge: seller refuses to hand over | `OTHER` / `ITEM_NOT_READY` → reschedule, then escalation at the limit; cancellation is Sprint 7 (LLD G12) |
| Rule: photo proof, signature, ±30 min grace | Not available from the partner (LLD G10, G3 below); the seller's packing photos and the scan time are the evidence |
| Rule: failed pickup triggers auto-reschedule | Handler step 4; shares the limit with the seller's reschedules |
| Errors `ERROR_SELLER_UNAVAILABLE`, `ERROR_ITEM_MISMATCH` | Sent as `code` in `PICKUP_FAILED` with the exact LLD 0.4 text |
| Escalations raised once | Handler runs only when `FAIL_PICKUP` was applied; repeat scans are ignored |

## 7. Open Gaps / Questions

| # | Gap | Decision (owner, 2026-11-29) |
|---|---|---|
| G1 | The LLD describes the seller's receipt (F.1) but the 0.5 table has no notification type for it. | **Agreed:** New type `PICKED_UP` to the seller, channel `orders`, MEDIUM; added to the 0.5 table. |
| G2 | The app localizes notifications by type; `PICKUP_FAILED` and `PICKED_UP` are new to it, so the app would show the backend's English text (Hindi only in push). The story lists backend only. | **Agreed:** Backend only in this story: the app's existing fallback shows the English text. Add the two ARB entries (English and Hindi) when US-029 touches the app. |
| G3 | Photo proof, seller signature and ±30 minute grace (story validation rules); courier agent phone. LLD G10 asks for confirmation of the re-scope. | **Agreed:** Confirm the re-scope: none of these are built; the evidence is the seller's packing photos (US-026) and the courier's scan time in the shipment history. |
| G4 | "Picked Up" arriving while the shipment is `PICKUP_FAILED` or `PICKUP_RESCHEDULED` (the courier came back on its own, or collected after reporting a failure). The state machine allows `CONFIRM_PICKUP` only from `PICKUP_SCHEDULED` / `PICKUP_ASSIGNED`, so the scan would be ignored and the shipment would stay stuck, while the item is in the courier's hands. | **Agreed:** Add `CONFIRM_PICKUP` from `PICKUP_FAILED` and `PICKUP_RESCHEDULED` (the scan is the truth; a waiting reschedule is cleared and its booking skipped). LLD B.3 row added. |
| G5 | After `ITEM_MISMATCH` / `PACKAGE_TOO_LARGE` the shipment sits in `PICKUP_FAILED`, where US-027 still lets the seller reschedule while reschedules remain. | **Agreed (keep it):** support may ask the seller to re-pack and reschedule (LLD F.2 step 4), and the seller's reschedule is the simplest path. |
| G6 | Shiprocket's failure reason field and texts are unverified (LLD G19). | **Agreed:** Build the keyword table and the parser field names as a first version; the opt-in live smoke test or the first real events correct them; unknown texts fall to `OTHER` (reschedule), which is the safe default. |
| G7 | Escalation reason names. | **Agreed:** `PICKUP_FAILED_FINAL` (LLD F.2), `PICKUP_ITEM_MISMATCH`, `PICKUP_PACKAGE_TOO_LARGE`. |
| G8 | Next working day is counted from today, not from the failed pickup date (a late scan could otherwise pick a past date). | **Agreed:** From today in India time; Sunday skipped, no holiday calendar (as US-027 and LLD G17). |

---

## 8. Implementation Notes (as built, 2026-11-29)

Built on `feature/US-028-pickup-events` (valuex-backend). LLD Part F.5 records the as-built design. Deviations from this plan, and why:

| Plan | As built | Why |
|---|---|---|
| §4 step 5: listener on `ShipmentStatusChangedEvent` for the receipt, data from the shipment | `PickupReceiptPublisher` (shipping, in the move's transaction) publishes `ItemPickedUpEvent`; `PickupNotificationListener.onItemPickedUp` sends it after commit | The status event has no order number, courier or AWB, and the notification module must not read shipping or order tables |
| §4 step 4: seller id from `BookingOrderPort.bookingOrder` | From `OrderFulfilmentPort.parties`; the receipt's order number from the new `OrderFulfilmentPort.orderNumberOf` | The first full build failed `ShipmentLifecycleIntegrationTest`: the booking query joins order items and both users, so an order without them threw inside the courier's move and rolled it back. A one-row read of the order the step just moved cannot fail, and loads no personal data |
| §4 G4 step: clear the waiting reschedule | Also `Shipment.awaitsBooking()`, checked by `ShipmentBookingService` before finishing, retrying or giving up, and `recordRescheduledPickup` ignored once the shipment is no longer rescheduling | A "Picked Up" scan can land while the booking run is talking to the courier; without the check the run's `BOOKED` would fail and fall into the failure path |
| §5 `PickupEventsIntegrationTest` | Four scenarios added to `ShiprocketDeliveryIntegrationTest` (reschedule then pickup with receipt; escalation on the third failure; mismatch kept and a later pickup accepted; pickup while a reschedule waits) | Reuses its order, packing and booking helpers |
| §4 step 2 Shiprocket reason field | `activity` of the latest webhook scan and of each polled scan, in `ShiprocketApi.SCAN_REASON` | To verify with real events (G6, LLD G19) |
| Validation: buyer's update on pickup "already exists (US-023)" | The order moves to `PICKED_UP`, but no listener sends the buyer `ORDER_STATUS_CHANGED`: US-023 is not built | Left to US-023; not added here (scope) |
| — | `ShipmentStateMachineTest`: 34 transitions (was 32); "no forward path from `PICKUP_FAILED` to `PICKED_UP`" replaced by the G4 test. `ShipmentBookingService.nextWorkingDay` moved to `PickupDays` with its test | Earlier tests asserted the behaviour G4 changes |

**Results:** `mvn clean verify` green: 4,569 tests, 0 failures (13 skipped: the opt-in live smoke tests and the image library tests); Checkstyle 0 violations; JaCoCo gate met. Coverage of the new and changed classes 98.8% lines (every new class 100%). SonarQube: no issue in the changed files; the only open project issue is the existing `JwtTokenProvider` one.

**Hand-offs closed:** LLD E.8 "US-028 calls `ShipmentPickupScheduler.reschedule` with the `SYSTEM` actor"; US-122 plan "pickup exception handling beyond the plain shipment move"; US-027 testing guide "Not Testable Yet" row for the automatic reschedule.

**Left open:** the app's English and Hindi text for `PICKUP_FAILED` and `PICKED_UP` (G2, with US-029); the buyer's status notifications (US-023).

**Status:** Approved (2026-11-29; G1 to G8 agreed)

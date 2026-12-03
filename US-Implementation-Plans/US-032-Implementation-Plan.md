# US-032 Implementation Plan: Failed Delivery and Rescheduling

## 1. Header

| Field | Value |
|---|---|
| Story | US-032: Failed Delivery and Rescheduling |
| Sprint | Sprint 6, Shipping & Delivery (goal: enable the fulfilment workflow) |
| Story points | 5 |
| Repos | valuex-backend, valuex-mobile (mobile added by owner decision 2026-12-01, closes LLD G18) |
| Dependency | US-029 (built 2026-11-30, merged to `main`). Also uses US-091 (escrow) and US-117 (`PaymentRefundService`), both built |
| Blocks | Nothing directly. US-024 and US-085 depend on US-031, not this story |
| LLD | [Sprint-6-Shipping-Delivery-LLD.md, Part H](../LLD/Sprint-6-Shipping-Delivery-LLD.md#part-h---us-032-failed-delivery-and-rescheduling), plus 0.3 to 0.5, B.3, B.4, B.7, C.3, C.7.1, C.14, F.5, G.2, G.8 and M.4 |

| Repo | Worktree | Branch (from `origin/main`) |
|---|---|---|
| Documents | `C:\ValueX-Code\worktrees\US-032\Documents` | `docs/US-032-failed-delivery-rescheduling` |
| valuex-backend | `C:\ValueX-Code\worktrees\US-032\valuex-backend` | `feature/US-032-failed-delivery-rescheduling` |
| valuex-mobile | `C:\ValueX-Code\worktrees\US-032\valuex-mobile` | `feature/US-032-failed-delivery-rescheduling` |

## 2. Story Recap

**As a** buyer **I want to** reschedule delivery if I'm unavailable **so that** I don't miss my delivery.

**Acceptance criteria**
- AC1: Given a delivery attempt fails (buyer unavailable), when the logistics partner marks "Delivery Failed", then I receive a notification with reschedule options.
- AC2: When I select a new delivery date and time, then the delivery is rescheduled.
- AC3: And I receive an updated ETA.
- AC4: When the maximum number of attempts (3) is reached, then the item is returned to the seller.
- AC5: And a refund is initiated.

**Edge cases:** EC1 buyer repeatedly unavailable; EC2 buyer doesn't respond to the reschedule notification; EC3 buyer wants to change the delivery address; EC4 the partner can't deliver because of an address issue.

**Validation rules:** VR1 at most 3 delivery attempts; VR2 the buyer must reschedule within 24 hours of the failed attempt; VR3 after 3 failures, automatic return to the seller; VR4 refund processed within 5 business days.

**Error scenarios:** `ERROR_MAX_ATTEMPTS_REACHED` "Item returned to seller. Refund initiated"; `ERROR_INVALID_RESCHEDULE_TIME` "Selected time unavailable"; `WARNING_FINAL_ATTEMPT` "This is your last delivery attempt".

**Flutter notes:** the failed-delivery push opens the reschedule screen through a deep link; the date and slot picker covers the next 7 days; the attempt count is shown as a progress indicator ("Attempt 2 of 3").

## 3. Design Reference

| LLD section | What it gives this story |
|---|---|
| H.2 | `DeliveryFailureHandler`: `FAIL_DELIVERY`, attempt count, reason class, `ndr_respond_by`, `DELIVERY_FAILED` push with `WARNING_FINAL_ATTEMPT` |
| H.3 | `GET` and `POST /api/v1/orders/{orderId}/delivery-reschedule`, rules and codes, `DeliveryRescheduleService`, `NdrTimeoutJob` |
| H.4 | Return to seller after the last attempt, the partner `RETURN` action, `DELIVERY_RETURNING` to both parties, `ShipmentRefundRequestedEvent(RTO)` |
| H.5 | `EscrowRefundService`: escrow `ESCROW_HELD → REFUND_APPROVED → REFUND_PROCESSED`, refund through `PaymentRefundService`, amount rules (G11) |
| H.6, H.7, H.8 | Edge cases, the mobile `RescheduleDeliveryScreen`, tests |
| B.3, B.4 | Triggers `FAIL_DELIVERY`, `RESCHEDULE_DELIVERY`, `RETRY_DELIVERY`, `RETURN`; order mapping (`FAIL_DELIVERY`, `REDELIVER`, `RETURN_TO_SELLER`; `DELIVERY_RESCHEDULED` does not move the order) |
| C.3, C.7.1 | `LogisticsPartnerPort.deliveryAction(awb, RE_ATTEMPT | RETURN)`; "Undelivered" → `DELIVERY_FAILED`; "RTO Initiated/In Transit/Acknowledged" → `RETURN_TO_SELLER`; "RTO Delivered" sets `rto_delivered_at` |
| G.2, G.8 | Tracking view returned by the reschedule `POST`; the `RESCHEDULE_DELIVERY` action is left to this story (US-029 plan G3) |

**Key design points**
- **Much of the state work already exists** (US-092 B.7, US-122 C.14). `Shipment.applyTrigger` increments `delivery_attempts` on entering `DELIVERY_FAILED`. `ShipmentTransitionService.move` already applies `RETURN` in the same transaction when `FAIL_DELIVERY` reaches `DELIVERY_MAX_ATTEMPTS`. `ShipmentStatusMapper` maps "undelivered" and the RTO labels, and `ShipmentEventProcessor` handles them. The column `shipments.ndr_respond_by` exists (V46) but is not mapped on the entity.
- **Still missing:**
  - `LogisticsPartnerPort.deliveryAction` (C.14: "Not built; it belongs to US-032")
  - the `NDR_RESPONSE_HOURS` setting
  - `RefundReason.RTO`
  - a listener for `ShipmentRefundRequestedEvent` (LOST is published today, but nothing consumes it)
  - the escrow trigger `AUTO_REFUND` (`ESCROW_HELD → REFUND_APPROVED`)
  - the `DELIVERY_FAILED` and `DELIVERY_RETURNING` notifications
  - the reschedule API, the timeout job and the mobile screen
- **The partner call comes before the transaction** (H.3). A partner refusal answers `ERROR_INVALID_RESCHEDULE_TIME` and changes nothing.
- **The escrow holds item plus shipping** (`CreateEscrowCommand.amount`), and refunds go to the checkout payment (`EscrowAccount.paymentId`) through `PaymentRefundService.requestRefund` and then `approveAndExecute`, the same pattern as `CheckoutRefundService.refundLine`.
- **The H.5 refund also closes the LOST refund** that US-092 and US-029 left without a listener.

## 4. Implementation Steps

Follow `Documents/CODING_STANDARDS.md` and CLAUDE.md §5 (feature branch per repo, >90% coverage, checkstyle and SonarQube clean before push, testing guide, doc updates).

### 4.1 DB migration (valuex-backend)

- [ ] `V57__failed_delivery.sql` (next free number after `V56__pay_at_pickup.sql`; re-check `main` before merging):
  - add the setting `NDR_RESPONSE_HOURS` (default 24, range 6 to 72) to the platform settings, the same way as the `V52`/`V53` settings
  - add columns to `shipments`:
    - `delivery_failure_reason VARCHAR(20)` with a CHECK for `BUYER_UNAVAILABLE`, `ADDRESS_ISSUE`, `REFUSED`, `OTHER`
    - `buyer_fault_attempts SMALLINT NOT NULL DEFAULT 0`
    - `rto_action_pending BOOLEAN NOT NULL DEFAULT FALSE`
  - These columns are needed by H.2 (reason shown on the screen), H.5 (shipping refund rule) and H.4 (retry of the partner `RETURN`). Each is proposed in Open Gaps G2, G5 and G6.
  - add a partial index `idx_shipments_ndr_due ON shipments (ndr_respond_by) WHERE status = 'DELIVERY_FAILED'` for `NdrTimeoutJob`
- [ ] `FulfilmentSetting.NDR_RESPONSE_HOURS("24", "6", "72")` in `plans.domain.FulfilmentSetting`

### 4.2 Backend: shipping module

**Domain**
- [ ] `shipping.domain.DeliveryFailureReason`: enum `BUYER_UNAVAILABLE`, `ADDRESS_ISSUE`, `REFUSED`, `OTHER`, with `classify(text)` using an ordered keyword table, like `PickupFailureReason`. Unknown or empty text is `OTHER`. `isBuyerFault()` is true for `BUYER_UNAVAILABLE` and `REFUSED`.
- [ ] `RefundReason`: add `RTO`.
- [ ] `Shipment` changes:
  - map `ndr_respond_by`, `delivery_failure_reason`, `buyer_fault_attempts` and `rto_action_pending`
  - domain methods `recordDeliveryFailure(reason, respondBy)`, `clearNdrWindow()`, `markRtoActionPending()` and `rtoActionSent()`
  - `isRescheduleOpen(now)`: true while `DELIVERY_FAILED` and before `ndr_respond_by`
- [ ] Events:
  - `DeliveryFailedEvent(orderId, buyerId, attempt, max, finalAttempt, reason, respondBy)`
  - `DeliveryReturningEvent(orderId, buyerId, sellerId)`
  - `ReturnDeliveredEvent(orderId, sellerId)`
- [ ] `ShipmentErrors`: add `ERROR_MAX_ATTEMPTS_REACHED`, `ERROR_INVALID_RESCHEDULE_TIME` and `WARNING_FINAL_ATTEMPT`.

**Port and adapters**
- [ ] `LogisticsPartnerPort.deliveryAction(String awb, DeliveryAction action)`, with the sealed type `DeliveryAction` = `ReAttempt(LocalDate date, String phone, String addressLine, String comment)` | `Return`. The partner refusing an action throws `LogisticsPartnerException`.
- [ ] `ShiprocketLogisticsAdapter` and `ShiprocketApi`:
  - `POST /ndr/{awb}/action` with `action` `re-attempt` or `return`, `comments`, `deferred_date`, phone and address
  - path and fields kept in `ShiprocketApi` because they are still to verify (LLD G19)
  - POST is not retried blindly
  - metric `shipping.partner.call{op=ndr_action}`
- [ ] `MockLogisticsAdapter`: accepts by default and can be told to refuse, for tests and the manual guide.
- [ ] `UnconfiguredLogisticsPartner`: refuses.

**Services**
- [ ] `DeliveryFailureHandler.onDeliveryFailed(shipmentId, reasonText)` (H.2). `ShipmentEventProcessor` calls it in the `DELIVERY_FAILED` branch only when `FAIL_DELIVERY` was applied, so a repeated "Undelivered" is ignored, as with `PickupExceptionHandler` (F.5). It:
  1. classifies the reason and stores it, and increments `buyer_fault_attempts` when the reason is the buyer's fault
  2. stops if the shipment is already `RETURN_TO_SELLER`, because `ShipmentTransitionService` returned it at the limit; H.4 runs from the return path below
  3. otherwise sets `ndr_respond_by = now + NDR_RESPONSE_HOURS`, publishes `DeliveryFailedEvent` (`finalAttempt` = `attempts == max - 1`) and records the metric `shipping.delivery.failed{reason}`
- [ ] Return to seller (H.4), in `ShipmentTransitionService`. On every move into `RETURN_TO_SELLER` from `DELIVERY_FAILED` or `DELIVERY_RESCHEDULED`, whether from our attempt limit or from the partner's RTO event, but not from `FOUND`:
  - publish `ShipmentRefundRequestedEvent(RTO)` and `DeliveryReturningEvent`
  - when our side caused it (actor `SYSTEM`), set `rto_action_pending`
  - metric `shipping.rto`
- [ ] `RtoActionSender` (after commit, own transaction):
  - calls `deliveryAction(awb, RETURN)` and clears `rto_action_pending` on success
  - a failure leaves the flag set; `NdrTimeoutJob` retries flagged rows on each run (G6)
  - the partner's own "RTO Initiated" clears the flag without a call
- [ ] `ShipmentEventProcessor.recordReturnDelivered`: also publishes `ReturnDeliveredEvent` ("tells the seller", H.4).
- [ ] `NdrTimeoutJob` (every 15 minutes, `SKIP LOCKED` on `idx_shipments_ndr_due`, batch 100; interval under `valuex.shipping.job.ndr-timeout-interval-ms`). For each overdue `DELIVERY_FAILED` shipment:
  - `deliveryAction(RE_ATTEMPT(next working day via PickupDays.nextWorkingDay, no changes))`
  - then `RESCHEDULE_DELIVERY` with actor `SYSTEM`, `eta` = that date and the window cleared
  - a partner failure leaves the row for the next run and records `shipping.ndr.timeout{outcome}`
  - LLD G22 is still Proposed; see G9

### 4.3 Backend: order module (API)

Follow the US-029 pattern: `order.api` → `order.application.service` → an `order.application.port` interface implemented in `shipping.infrastructure.order`.
- [ ] `order.application.port.DeliveryReschedulePort`, implemented by `shipping.infrastructure.order.DeliveryRescheduleAdapter`. It reads the reschedule view and runs the reschedule against the shipment.
- [ ] `order.api.DeliveryRescheduleController`:
  - `GET /api/v1/orders/{orderId}/delivery-reschedule` returns `attempt {count, max}`, `finalAttempt`, `respondBy`, `reason`, `dates` (tomorrow to +7 days in India time), `slots`, `address {line1, line2, landmark, city, pincode}` and the masked `phone`
  - `POST` with `{date, slot, phone?, addressLine2?, landmark?}` returns 200 with the tracking view (G.2) and the new `eta`
  - an `@Valid` request record uses Bean Validation for formats; a body containing `city`, `state` or `pincode` answers `ERROR_VALIDATION` 400
- [ ] `order.application.service.DeliveryRescheduleService` (H.3). Rules, in this order:
  1. The caller must be the buyer of the order. Anyone else, or a missing or deleted order, gets `ERROR_ORDER_NOT_FOUND` 404 (as in US-029). A self-pickup order gets `ERROR_ORDER_ACTION_NOT_ALLOWED` 409.
  2. If the shipment is `RETURN_TO_SELLER` after the attempt limit, answer `ERROR_MAX_ATTEMPTS_REACHED` 409.
  3. If the shipment is not `DELIVERY_FAILED`, or the time is past `respondBy`, answer `ERROR_ORDER_ACTION_NOT_ALLOWED` 409. This also covers a repeated POST after a successful reschedule.
  4. The date must be from tomorrow to +7 days and the slot must be known, else `ERROR_INVALID_RESCHEDULE_TIME` 422.
  5. Call the partner with `RE_ATTEMPT(date, phone, line2 + landmark, comment = slot)` **outside** the transaction. A refusal answers `ERROR_INVALID_RESCHEDULE_TIME` 422.
  6. In one transaction: lock the shipment, re-check the state, apply `RESCHEDULE_DELIVERY` (actor `BUYER`), set `eta = date` (a later partner `etd` replaces it, as in G.2), clear the window and save the corrected address lines (G7).
- [ ] `ShipmentTrackingAdapter` / `OrderTrackingService`: add the `RESCHEDULE_DELIVERY` action while `DELIVERY_FAILED` and before `respondBy`, and expose the attempt `max` (already `attempt {count, max}` in G.2).
- [ ] `SecurityConfig`: the new paths are authenticated, with the `ACTIVE` buyer rule used by the other order endpoints.

### 4.4 Backend: escrow module (H.5)

- [ ] `EscrowStateMachine`: new trigger `AUTO_REFUND` for `ESCROW_HELD → REFUND_APPROVED`. `PROCESS_REFUND` already moves to `REFUND_PROCESSED`.
- [ ] `escrow.application.service.EscrowRefundService`: `@TransactionalEventListener(AFTER_COMMIT)` on `ShipmentRefundRequestedEvent`, running in its own transaction (`REQUIRES_NEW`) and idempotent per (order, reason). The cross-module listener sits on a published domain event, the same as other listeners. Steps:
  1. Lock the escrow account by `orderId`. If it is not `ESCROW_HELD`, log an error, record the metric `escrow.auto_refund.skipped{state}` and stop (a support case).
  2. Compute the amount (G4): for `LOST`, the full escrow amount; for `RTO`, the item amount, plus shipping when `buyer_fault_attempts == 0`. The amounts are read from the order through a port.
  3. Apply `AUTO_REFUND` (actor `SYSTEM`). No ledger entry is written yet, because the reconciliation expects the full balance while the escrow is `REFUND_APPROVED`. This differs from H.5 step 2 and is recorded in the as-built section.
  4. `PaymentRefundService.requestRefund(paymentId, amount, "SHIPMENT_" + reason, null)`, then `approveAndExecute`.
  5. When the gateway confirms, apply `PROCESS_REFUND` (`REFUND_PROCESSED`) and write the ledger entries in the same transaction: `REFUND` for the refunded amount, plus `FEE` with reference `SHIPPING_KEPT:{orderNumber}` for any shipping that was not refunded (G4), so the balance is 0. A synchronous `PROCESSED` result does this at once. For an asynchronous result, `PaymentRefundService.applyRefundResult` publishes a `PaymentRefundSettledEvent`, added if it does not exist (G10), and `EscrowRefundService` handles it. A gateway failure leaves the escrow at `REFUND_APPROVED` with no ledger change (H.8).
  6. Publish `ShippingRefundInitiatedEvent(orderId, buyerId, amount)`.
- [ ] Ledger sum rule (M.2): `EscrowLedgerReconciliationService` must report no mismatch at `REFUND_APPROVED` (balance = amount) or at `REFUND_PROCESSED` (balance 0), for a full refund and for a partial RTO refund.

### 4.5 Backend: notifications

- [ ] `DeliveryNotificationListener` (after commit), with English and Hindi rows in `PushPolicy` and `PushCopy`, channel `orders`:
  - `DELIVERY_FAILED` to the buyer, HIGH, with `ERROR_DELIVERY_FAILED` text and "Reschedule by {time}". When `finalAttempt` is true it adds the `WARNING_FINAL_ATTEMPT` text. Deep link `/orders/{id}/reschedule-delivery`. Dedupe per order and attempt.
  - `DELIVERY_RETURNING` to the buyer, with the `ERROR_MAX_ATTEMPTS_REACHED` text.
  - `DELIVERY_RETURNING` to the seller, with "Your item is coming back". Deep link `/seller/orders`.
  - `RETURN_DELIVERED` to the seller (type name proposed, G3).
  - `REFUND_INITIATED` to the buyer: "Refund initiated, expect it in 5 to 7 business days" (type name proposed, G3).
- [ ] `order.updated` realtime already fires on every shipment move (G.8). Nothing to add.

### 4.6 Backend: dev support

- [ ] `DevShipmentSimulationController` already accepts `POST /api/v1/dev/logistics/{awb}/events` with `reason`, so "Undelivered" and "RTO Delivered" can be simulated. Add a dev-only `POST /api/v1/dev/shipments/{id}/ndr-expire`, which sets `ndr_respond_by` to the past for manual testing of the timeout job (dev and test profiles only).

### 4.7 Mobile (valuex-mobile, `features/order`)

- [ ] `domain/entities/delivery_reschedule.dart`: `DeliveryRescheduleOptions` (attempt, max, finalAttempt, respondBy, reason, dates, slots, address, maskedPhone) and `DeliveryRescheduleRequest`.
- [ ] `domain/repositories/delivery_reschedule_repository.dart`, `data/delivery_reschedule_repository_impl.dart` (Dio), and `data/mock_delivery_reschedule_repository.dart` for sample-data mode, as in US-029 and US-030.
- [ ] Riverpod providers in `presentation/providers`: the options loader and the submit controller with loading, error and done states.
- [ ] `presentation/reschedule/reschedule_delivery_screen.dart`, `RescheduleDeliveryScreen`, at `RouteNames.orderRescheduleDeliveryPattern = '/orders/:orderId/reschedule-delivery'` in `route_names.dart` and `app_router.dart`. The screen shows, in order:
  - the reason
  - "Attempt {n} of {max}" as a `LinearProgressIndicator` with a label
  - the final-attempt warning banner
  - a date picker limited to the server's `dates` (7 days)
  - slot chips
  - phone, address line 2 and landmark fields; these come first when the reason is `ADDRESS_ISSUE` (EC4)
  - Confirm, then a success state with the new ETA
  - After `respondBy`, or on a 409, the screen shows "The courier will try again automatically" (H.7). `ERROR_MAX_ATTEMPTS_REACHED` shows its text.
  - Layout from the design-system components used by `SchedulePickupScreen`; there is no Make or Figma design (G1).
  - The slot chips carry the hint "Your preferred time. The courier will try to come then" (G8).
- [ ] `TrackingScreen`: a "Reschedule delivery" button when `actions` contains `RESCHEDULE_DELIVERY`, and the `RETURNING` checkpoint text.
- [ ] Push deep links: map `DELIVERY_FAILED` to the reschedule route, and `DELIVERY_RETURNING`, `RETURN_DELIVERED` and `REFUND_INITIATED` to tracking or the seller orders page, in the notification routing used for `PICKUP_FAILED` and `SHIPMENT_LOST`.
- [ ] ARB strings in English and Hindi: the screen, the three error and warning codes, the reason labels and the notification texts.
- [ ] Accessibility: 48 dp targets, semantics on the progress indicator and chips, 320 px width and 200 % text (M.2).

### 4.8 Docs (Documents worktree)

- [ ] LLD Part H: new "H.9 As built" section, the revision-table row, and B.7 and C.14 hand-offs marked closed (`deliveryAction`, refund listener). M.4: G11, G18 and G22 recorded as decided. 0.3, 0.4 and 0.5: new types and settings.
- [ ] `user-stories.md`: a built note on US-032.
- [ ] `Sprint-plan.md`: the US-032 row with the plan link, the built summary and the repos updated to backend and mobile.
- [ ] `Manual Testing Guides/US-032-Testing-Guide.md` (mock provider, dev event endpoint, ndr-expire).
- [ ] HLD 07 endpoint list (two new endpoints).

## 5. Test Plan

Target above 90 % line and branch coverage on new and changed code (JaCoCo, `flutter test --coverage`).

### 5.1 Backend unit

| Test class | Cases | Covers |
|---|---|---|
| `DeliveryFailureReasonTest` | each keyword class; empty or unknown text → `OTHER`; `isBuyerFault` | EC4, H.5 rule |
| `DeliveryFailureHandlerTest` | 1st failure: window = now + 24 h and event with `finalAttempt=false`; 2nd failure: `finalAttempt=true`; 3rd: already returned, no NDR event; repeated "Undelivered" ignored; setting value respected (e.g. 48 h); buyer-fault counter | AC1, VR1, VR2, `WARNING_FINAL_ATTEMPT` |
| `ShipmentTransitionServiceTest` (extended) | `RETURN` from the limit publishes `RTO` refund and returning events and sets `rto_action_pending`; partner RTO event publishes the same but does not set the flag; `FOUND` publishes neither | AC4, AC5, VR3 |
| `RtoActionSenderTest` | success clears flag; failure keeps it; partner already RTO → no call | H.4 |
| `DeliveryRescheduleServiceTest` | happy path (eta, history row actor BUYER, window cleared); not buyer → 404; self-pickup → 409; wrong state → 409; past `respondBy` → 409; returned → `ERROR_MAX_ATTEMPTS_REACHED` 409; date today, +8 days, past, unknown slot → 422; partner refusal → 422 and nothing written; state changed between partner call and lock → 409; phone and address passed to partner | AC2, AC3, VR2, EC3, error scenarios |
| `DeliveryRescheduleControllerTest` (`@WebMvcTest`) | validation (phone format, field lengths, `pincode`/`city` in body → 400), error mapping, auth required | EC3 |
| `NdrTimeoutJobTest` | overdue rows re-attempted for the next working day (Saturday → Monday), `SYSTEM` actor; partner failure leaves row; not-yet-due rows untouched | EC2 |
| `EscrowRefundServiceTest` | LOST full amount; RTO with and without buyer-fault attempts; escrow not held → skipped and metric; repeated event idempotent; gateway processed → `REFUND_PROCESSED` with `REFUND` (and `FEE` `SHIPPING_KEPT`) entries, balance 0; gateway failure leaves `REFUND_APPROVED` with no ledger entry; asynchronous `PaymentRefundSettledEvent` completes it | AC5, VR4, G4 |
| `EscrowLedgerReconciliationServiceTest` (extended) | no mismatch at `REFUND_APPROVED` or after a full or partial `REFUND_PROCESSED` | M.2 |
| `EscrowStateMachineTest` (extended) | `AUTO_REFUND` allowed only from `ESCROW_HELD` | H.5 |
| `DeliveryNotificationListenerTest` | each type, recipient, priority, deep link, final-attempt text, dedupe key | AC1, AC4 |
| `ShiprocketLogisticsAdapterTest` (WireMock) | re-attempt body and return body; 4xx refusal → exception; no retry on POST | C.3 |
| `MockLogisticsAdapterTest` (extended) | accept and refuse modes | dev |
| `ShipmentTrackingAdapterTest` (extended) | `RESCHEDULE_DELIVERY` action only while window open | H.7 entry |

### 5.2 Backend integration (Testcontainers, mock provider)

- `FailedDeliveryIntegrationTest`:
  - (a) "Undelivered" via the dev event, then GET options, then POST reschedule, then "Out For Delivery" moves the order with `REDELIVER`, then "Delivered"
  - (b) three "Undelivered" events end in `RETURN_TO_SELLER` for the shipment and order, the escrow ends `REFUND_PROCESSED` with the refund recorded on the payment, and both notifications are stored
  - (c) the timeout job re-attempts after the window
  - (d) the partner's "RTO Initiated" after the second failure gives a refund without our `RETURN` call
  - (e) "RTO Delivered" sets `rto_delivered_at` and notifies the seller
  - (f) a lost shipment now refunds (the H.5 listener closes the US-092 hand-off)
  - (g) the migration's CHECK and default values
- `ArchitectureTest` (if present): order does not import shipping internals.

### 5.3 Mobile

- Repository (JSON mapping, error codes), providers (load, submit, error states).
- `RescheduleDeliveryScreen` widget tests:
  - attempt indicator and its label
  - final-attempt banner shown only when flagged
  - only the 7 server dates can be picked
  - slot required
  - address fields first for `ADDRESS_ISSUE`
  - success shows the new ETA
  - 409 shows the automatic re-attempt message; `ERROR_MAX_ATTEMPTS_REACHED` text; 422 text
  - Hindi locale; 320 px and 200 % text
- `TrackingScreen`: the reschedule button appears only with the action.
- Notification routing: `DELIVERY_FAILED` opens the reschedule route.

### 5.4 Quality gates

`mvn verify` (tests and JaCoCo), checkstyle, SonarQube scan with no new issues. `flutter analyze`, `dart format`, `flutter test --coverage`. See the memory note on local-environment workarounds for Testcontainers and the Flutter CI flag.

## 6. Validation Checklist

- [ ] AC1: an "Undelivered" event → `DELIVERY_FAILED` push with a deep link to the reschedule screen
- [ ] AC2: choosing a date and slot → partner re-attempt requested, shipment `DELIVERY_RESCHEDULED`
- [ ] AC3: the response and tracking show the new ETA
- [ ] AC4: the third failure → `RETURN_TO_SELLER` (shipment and order), partner RTO requested
- [ ] AC5: refund initiated through escrow and `PaymentRefundService`; buyer told
- [ ] EC1: each failure counts, and the third ends in RTO
- [ ] EC2: no answer in `NDR_RESPONSE_HOURS` → automatic re-attempt the next working day
- [ ] EC3: line 2, landmark and phone editable; city, state and pincode refused (400); a different pincode is directed to support
- [ ] EC4: reason `ADDRESS_ISSUE` stored and shown, with the address fields first
- [ ] VR1: `DELIVERY_MAX_ATTEMPTS` (3) read from settings
- [ ] VR2: reschedule refused after `respondBy`
- [ ] VR3: the return happens automatically, with no buyer action
- [ ] VR4: refund requested at once; the notification says 5 to 7 business days (H.5)
- [ ] `ERROR_MAX_ATTEMPTS_REACHED`, `ERROR_INVALID_RESCHEDULE_TIME` and `WARNING_FINAL_ATTEMPT` texts match LLD 0.4, in English and Hindi
- [ ] Flutter notes: push deep link, 7-day picker, "Attempt n of 3" indicator
- [ ] LOST refund now consumed (US-092 hand-off closed)
- [ ] Coverage above 90 %, checkstyle and Sonar clean, testing guide written, LLD and other docs updated

## 7. Open Gaps / Questions

All decided by the owner on 2026-12-01: the proposals below are accepted as written.

| # | Gap | Decision (2026-12-01) |
|---|---|---|
| G1 | No Make or Figma design for the reschedule screen was found among the US-026 to US-030 references. | Build it from the design-system components of `SchedulePickupScreen`. |
| G2 | H.2 maps a failure reason, but the LLD gives no column to keep it for the GET response and the screen (only the history note). | Add `shipments.delivery_failure_reason` (latest failure) in V57. |
| G3 | H.4 and H.5 give texts but no notification type names for "RTO delivered" (to the seller) and "Refund initiated" (to the buyer). | `RETURN_DELIVERED` and `REFUND_INITIATED`, channel `orders`, MEDIUM. |
| G4 | Refund amounts (closes LLD G11). For a partial RTO refund, the shipping part stays in escrow; the LLD does not say how it leaves escrow or how the ledger balances. | LOST: the full escrow amount (item and shipping). RTO: the item amount, plus shipping unless an attempt failed through the buyer's fault. A ledger `FEE` entry already exists (`EscrowEntryType.FEE`, with `reference`), so the kept shipping is booked as `FEE` with reference `SHIPPING_KEPT:{orderNumber}` at `REFUND_PROCESSED`, and the balance reaches 0. The fallback (refund the full amount) is not needed. |
| G5 | Counting buyer-fault attempts for G4 needs data beyond the history note. | `shipments.buyer_fault_attempts` counter in V57. |
| G6 | H.4 says a failed partner `RETURN` is "retried by the booking job", but no column marks it. | `shipments.rto_action_pending` flag, retried by `NdrTimeoutJob` on the same cadence. The booking job is not used, so it keeps one job. |
| G7 | H.3 "stores the corrected address lines on the order's delivery snapshot as a new version in the history note" is unclear: is the order's address snapshot changed, or only a history note written? | `orders` is not changed (its snapshot is the checkout record). The new line 2, landmark and masked phone go in the shipment history note and are sent to the partner. |
| G8 | Delivery slots (LLD G8 for delivery). Shiprocket's NDR re-attempt seems to take a date only. | The three pickup slots (10–13, 13–16, 16–19), sent to the courier as a comment only, with no capacity check. The buyer is told the slot is a preference. The ETA is the chosen date. |
| G9 | Automatic re-attempt when the buyer does not answer within 24 hours (closes LLD G22). | Re-attempt on the next working day, as the courier does by default. |
| G10 | Moving the escrow to `REFUND_PROCESSED` needs a signal when an asynchronous gateway refund completes; `PaymentRefundService.applyRefundResult` may not publish one. | Check during the build. If missing, publish `PaymentRefundSettledEvent` from it, and `EscrowRefundService` applies `PROCESS_REFUND` and writes the ledger entries. |
| G11 | LLD G15: the listing after RTO. | It stays `SOLD`. Relisting is US-125 or Sprint 7. |
| G12 | LLD G19: the Shiprocket NDR path and fields are not verified. | Build behind `ShiprocketApi` with a WireMock contract test, and verify with the live smoke test once credentials are available. This does not block the build (mock provider). |
| G13 | Phone validation for the reschedule (format, and whose number it is). | Indian mobile number: 10 digits starting 6 to 9 (the US-020 address phone rule). Never stored unmasked outside the partner call; logs carry the order id only. |

**Found while recording the decisions:** H.5 step 2 writes the `REFUND` ledger entry at `AUTO_REFUND`. The existing reconciliation (`EscrowAccountRepository.countLedgerMismatches`) expects the full balance at `REFUND_APPROVED`, so the entry is written at `REFUND_PROCESSED` instead (4.4 step 5). This goes in the LLD's H.9 as-built section.

## 8. As built (2026-12-01)

Every step of section 4 is built; LLD H.9 has the full record. Deviations from this plan, and why:

| Plan | As built | Why |
|---|---|---|
| 4.3 step 5: a courier refusal is 422 | Refusal still 422 `ERROR_INVALID_RESCHEDULE_TIME`; an **unreachable** courier answers the new 503 `ERROR_LOGISTICS_UNAVAILABLE` | Telling the buyer the date is unavailable when the courier simply could not be reached would be wrong; the plan did not cover it |
| 4.4 step 2: amounts read from the order | Read from the shipment (`quoted_cost`, `buyer_fault_attempts`) through `ShipmentRefundBasisPort`, after commit | The last attempt's reason is recorded after the return in the same transaction, so it must be read after commit |
| 4.4 step 4: reason `SHIPMENT_<reason>` | `SHIPMENT_<reason>:<orderId>` | One checkout payment can cover several orders; the reason ties the settled refund back to its escrow |
| 4.4 step 5: reference `SHIPPING_KEPT:{orderNumber}` | `SHIPPING_KEPT:{orderId}` | The escrow module has no order number; the id is unique |
| 4.2 `RtoActionSender` retried by `NdrTimeoutJob` | As planned; both run in a new transaction | A transaction joined after commit would never be written (found by the integration test) |
| 4.5 four new messages | Also: the plain US-023 "returned to the seller" update is no longer sent | `DELIVERY_RETURNING` tells the buyer the same and more; two messages for one event would be noise |
| 4.6 dev endpoint sets the window to the past | It also runs the job once | Testers see the result at once |
| 4.7 layout from design-system components | Reuses the US-027 date chips and slot grid | Same picker, no new widgets |
| — | `TrackingView` gains `rescheduleBy`; `EscrowService` accepts `FEE` lines in a refund; `PaymentRefundService` publishes `PaymentRefundSettledEvent` | Needed for the tracking action, the kept shipping and G10 |

**Hand-offs closed:** US-092 (the refund listener for a lost item), US-122 (`deliveryAction`), US-029 plan G3 (`RESCHEDULE_DELIVERY`). The US-023 testing guide and the LLD hand-off notes are updated.

---

**Status:** Approved (owner, 2026-12-01). Implemented 2026-12-01.

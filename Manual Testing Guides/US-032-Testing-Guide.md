# US-032 — Failed Delivery and Rescheduling: QA Testing Guide

**Sprint 6 · Shipping & Delivery**

Manual checks of what happens when the courier cannot deliver:
- the buyer is told and can choose a new date, time and corrections;
- the courier tries again on its own when the buyer does not answer;
- after the third failure the item goes back to the seller and the buyer is refunded.

> **What this story ships:**
> - **API:** `GET` and `POST /api/v1/orders/{orderId}/delivery-reschedule`, buyer only. The tracking API gains the
>   `RESCHEDULE_DELIVERY` action.
> - **App:** the **Reschedule Delivery** screen (`/orders/{id}/reschedule-delivery`), opened from the "Delivery attempt
>   failed" notification and from the new **Reschedule delivery** button on Track order.
> - **Messages:** `DELIVERY_FAILED` (buyer), `DELIVERY_RETURNING` (buyer and seller), `RETURN_DELIVERED` (seller),
>   `REFUND_INITIATED` (buyer). The buyer's plain "Your item is being returned to the seller" update is replaced by
>   `DELIVERY_RETURNING`.
> - **Jobs:** `NdrTimeoutJob` every 15 minutes: re-attempts unanswered failures the next working day and asks the
>   courier again for returns it has not accepted.
> - **Refunds:** a return to the seller and a lost item now refund the buyer through escrow and the payment gateway.
> - **Dev endpoint:** `POST /api/v1/dev/shipments/{id}/ndr-expire` (dev profile): ends the 24-hour window now and runs
>   the job once.
>
> **Migration:** `V57__failed_delivery.sql`.
>
> See `Documents/LLD/Sprint-6-Shipping-Delivery-LLD.md` Part H (H.9 for what was built). Read **Not Testable Yet**
> before filing anything as a bug.

| Setting | Value |
|---|---|
| Backend | Branch `feature/US-032-failed-delivery-rescheduling`; `SHIPPING_PROVIDER=mock` (dev profile default); `PAYMENT_PROVIDER=mock` |
| App | Branch `feature/US-032-failed-delivery-rescheduling`. `SELLER_ORDERS=mock` shows a sample failed delivery on Reschedule Delivery without a backend |
| Settings (`platform_settings`) | `NDR_RESPONSE_HOURS` 24 (6 to 72), `DELIVERY_MAX_ATTEMPTS` 3 (1 to 5) |
| Job interval | Every 15 minutes. For testing use the dev endpoint, or start the backend with `VALUEX_SHIPPING_JOB_NDR_TIMEOUT_INTERVAL_MS=60000` |
| Courier events | `POST /api/v1/dev/logistics/{awb}/events` with `{"statusLabel":"Undelivered","reason":"Customer not available"}`. Labels used here: `Undelivered`, `Out For Delivery`, `Delivered`, `RTO Initiated`, `RTO Delivered`, `Lost` |
| Automated tests (backend) | `mvn test "-Dtest=DeliveryFailure*Test,DeliveryReschedul*Test,RtoActionSenderTest,NdrTimeoutJobTest,ShipmentTransitionServiceTest,ShipmentEventProcessorTest,EscrowRefundServiceTest,EscrowServiceTest,PaymentRefundServiceTest,TrackingNotificationListenerTest,OrderTrackingServiceTest,ShiprocketLogisticsAdapterTest,MockLogisticsAdapterTest"`; with Docker also `FailedDeliveryIntegrationTest` |
| Automated tests (app) | `flutter test test/features/order/reschedule_delivery_screen_test.dart test/features/order/delivery_reschedule_controller_test.dart test/features/order/delivery_reschedule_repository_test.dart test/features/order/tracking_screen_test.dart test/features/notifications/failed_delivery_notifications_test.dart --dart-define=SKIP_PIXEL_CONTRAST=true` |

---

## Setup: an order out for delivery

1. Create a paid delivery order (cart, checkout and payment with the mock gateway, US-021), or use
   `POST /api/v1/dev/orders {cartItemId}`.
2. Pack it (US-026) and schedule the pickup (US-027); note the AWB from `GET /api/v1/dev/shipments/{shipmentId}`.
3. Push `Picked Up`, `In Transit` and `Out For Delivery` for that AWB. Check: the order is "Out for delivery" and its
   escrow is `ESCROW_HELD` (`SELECT status FROM escrow_accounts WHERE order_id = …`).

---

## Test Scenarios Overview

| TC | Scenario | Expected Result |
|---|---|---|
| TC-001 | First failed attempt (AC1) | Buyer gets "Delivery attempt failed. Reschedule by {time}"; tapping opens Reschedule Delivery |
| TC-002 | Reschedule Delivery screen | Reason, "Attempt 1 of 3" bar, deadline, 7 days from tomorrow, 3 slots, address, masked phone |
| TC-003 | Reschedule (AC2, AC3) | Courier asked; screen shows "Delivery rescheduled / Expected on {date}"; tracking shows the new estimate |
| TC-004 | Corrections (EC3) | Line 2, landmark, phone sent to the courier; history note keeps the masked phone; city or pincode refused |
| TC-005 | Address problem (EC4) | Reason "The courier couldn't find your address"; the address section comes first |
| TC-006 | Invalid choices | Date outside the offer or unknown slot: "Selected time unavailable" (422); bad phone refused in the app |
| TC-007 | Courier refuses or is down | Refused: "Selected time unavailable" and nothing changes; down: "We couldn't reach the courier. Try again" (503) |
| TC-008 | Second failure (final attempt) | "Attempt 2 of 3"; "This is your last delivery attempt" on the screen and in the message |
| TC-009 | No answer in 24 hours (EC2) | Courier asked to retry the next working day (Sunday skipped); screen says the courier will try again automatically |
| TC-010 | Third failure (AC4, AC5, EC1, VR3) | Returned to seller; courier asked for the return; buyer and seller told; buyer refunded; reschedule answers `ERROR_MAX_ATTEMPTS_REACHED` |
| TC-011 | Refund amounts (G4) | Buyer at fault: shipping kept (`FEE` row); not at fault: everything refunded |
| TC-012 | Courier starts the return itself | Returned and refunded; ValueX does not ask the courier again |
| TC-013 | Courier unreachable when asked for the return | Shipment stays marked; the job asks again |
| TC-014 | Item back with the seller | Seller gets "Your item is back with you"; no second refund |
| TC-015 | Lost item | Buyer refunded in full |
| TC-016 | Who may reschedule | Seller and others 404; self-pickup 409; not failed or window closed 409 |
| TC-017 | Hindi, 320 px, 200 % text | Screen and messages in Hindi; nothing cut off |

---

## TC-001 — First failed attempt

1. Push `Undelivered` with reason "Customer not available".
2. **Expect:**
   - order and shipment `DELIVERY_FAILED`; `shipments.delivery_failure_reason = BUYER_UNAVAILABLE`,
     `ndr_respond_by` = now + 24 h;
   - the buyer's notification "Delivery attempt failed" / "Delivery attempt failed. Reschedule by {d MMM, h:mm a}",
     high priority;
   - tapping it opens Reschedule Delivery for that order;
   - Track order shows "Attempt 1 of 3", the exception banner and a **Reschedule delivery** button (buyer only; the
     seller's view has no button).
3. Push the same `Undelivered` again (same time). **Expect:** nothing new: no second message, counter still 1.

## TC-002 — The screen

1. Open Reschedule Delivery. **Expect:**
   - the reason ("The courier couldn't reach you"), "Attempt 1 of 3" with a progress bar a third full;
   - "Choose a new date by {time}, or the courier will try again the next working day";
   - 7 date chips from tomorrow; Morning, Afternoon and Evening with times and the hint "The courier will try to come
     at this time";
   - the address (line 1, city, pincode), "City and pincode can't be changed here…", fields for flat, landmark and
     phone (hint: the masked phone);
   - **Confirm new date** disabled until a date and a slot are chosen.

## TC-003 — Reschedule

1. Choose the day after tomorrow and Evening; confirm.
2. **Expect:**
   - "Delivery rescheduled" / "Expected on {date}" and a **Track order** button;
   - shipment `DELIVERY_RESCHEDULED`, order still `DELIVERY_FAILED`; `eta` = the chosen date; `ndr_respond_by` cleared;
   - the mock courier received a re-attempt with that date and "Preferred time 16:00-19:00";
   - Track order shows the new estimate and no longer offers Reschedule.
3. Push `Out For Delivery`, then `Delivered`. **Expect:** the order moves on as usual (US-030 receipt).

## TC-004 — Corrections

1. In a new failed delivery, enter flat "Flat 9", landmark "Temple", phone 9123456780; confirm.
2. **Expect:** the courier received phone 9123456780 and address "Flat 9, Landmark: Temple"; the
   `RESCHEDULE_DELIVERY` history note is "slot …; phone 91XXXX6780; address line 2 changed; landmark changed"; the
   order's delivery address is unchanged.
3. API only: send `"pincode":"411001"` (or `city`, `state`). **Expect:** 400 `ERROR_VALIDATION` "City, state and
   pincode cannot be changed. Contact support".

## TC-005 — Address problem

1. Push `Undelivered` with reason "Incomplete address". **Expect:** reason `ADDRESS_ISSUE`; the screen says "The
   courier couldn't find your address" and shows the address section above the dates.

## TC-006 — Invalid choices

1. API: `date` = today, or 8 days ahead, or `slot` = "NIGHT". **Expect:** 422 `ERROR_INVALID_RESCHEDULE_TIME`
   "Selected time unavailable"; nothing sent to the courier.
2. App: phone "12345". **Expect:** "Enter a 10-digit mobile number"; nothing sent.

## TC-007 — Courier refuses or is down

Only with the mock courier and a test hook (automated: `FailedDeliveryIntegrationTest`,
`DeliveryReschedulerTest`). **Expect:** a refusal shows "Selected time unavailable" and leaves the shipment
`DELIVERY_FAILED` with the window open; an unreachable courier answers 503 `ERROR_LOGISTICS_UNAVAILABLE` and the app
says "We couldn't reach the courier. Try again".

## TC-008 — Final attempt

1. After a first failure, reschedule, push `Out For Delivery`, then `Undelivered` again.
2. **Expect:** counter 2; the message ends "This is your last delivery attempt"; the screen shows "Attempt 2 of 3"
   and the red warning.

## TC-009 — No answer in 24 hours

1. After a failure, call `POST /api/v1/dev/shipments/{shipmentId}/ndr-expire`.
2. **Expect:** shipment `DELIVERY_RESCHEDULED` with history actor `SYSTEM` and note "no answer from the buyer"; the
   courier asked to retry on the next working day (a Saturday gives Monday); `eta` = that day.
3. Open the screen. **Expect:** "The time to choose has passed. The courier will try again automatically" and a
   **Track order** button.

## TC-010 — Third failure

1. Fail three times (reschedule or `Out For Delivery` between them).
2. **Expect:**
   - shipment and order `RETURN_TO_SELLER`; history `RETURN` by `SYSTEM`, "max delivery attempts reached";
   - the mock courier received a return request; `rto_action_pending` = false;
   - buyer: "Item returned to seller" / "Item returned to seller. Refund initiated" (opens the order), then "Refund
     initiated" / "Refund of ₹{amount} initiated. Expect it in 5 to 7 business days";
   - seller: "Your item is coming back" (opens Incoming Orders);
   - no plain "Your item is being returned to the seller" order update;
   - escrow `REFUND_PROCESSED`; `payment_refunds` has one `PROCESSED` row with reason `SHIPMENT_RTO:{orderId}`;
   - `POST …/delivery-reschedule` answers 409 `ERROR_MAX_ATTEMPTS_REACHED`; the screen shows the same text.

## TC-011 — Refund amounts

1. Three failures with reason "Incomplete address" (not the buyer's fault). **Expect:** ledger `DEPOSIT`, `REFUND` of
   the full amount.
2. Three failures with "Customer not available". **Expect:** `REFUND` = total − shipping, plus a `FEE` row of the
   shipping with reference `SHIPPING_KEPT:{orderId}`; the escrow balance is 0 (no mismatch in the ledger
   reconciliation).

## TC-012 — Courier starts the return itself

1. After one failure, push `RTO Initiated`. **Expect:** returned to the seller, buyer refunded, no return request
   sent by ValueX.

## TC-013 — Courier unreachable for the return

Automated (`FailedDeliveryIntegrationTest.shouldAskForTheReturnAgainWhenTheCourierCouldNotBeReached`): the shipment
stays `rto_action_pending = true` and the next job run asks again.

## TC-014 — Item back with the seller

1. After TC-010, push `RTO Initiated`, then `RTO Delivered`. **Expect:** `rto_delivered_at` set; seller gets "Your
   item is back with you"; still only one refund.

## TC-015 — Lost item

1. On an order out for delivery, push `Lost`. **Expect:** investigation opened (US-029), escrow `REFUND_PROCESSED`,
   full refund with reason `SHIPMENT_LOST:{orderId}`.

## TC-016 — Who may reschedule

| Caller / order | Expect |
|---|---|
| The seller, another user, a deleted order | 404 `ERROR_ORDER_NOT_FOUND` |
| A self-pickup order | 409 `ERROR_ORDER_ACTION_NOT_ALLOWED` |
| Not failed (e.g. in transit), already rescheduled, or window closed | 409 `ERROR_ORDER_ACTION_NOT_ALLOWED` |

## TC-017 — Hindi and large text

1. Switch the app to Hindi, open the screen with 200 % text on a narrow phone. **Expect:** "डिलीवरी का समय बदलें",
   the warning "यह डिलीवरी का आपका आखिरी प्रयास है"; nothing cut off; the messages in Hindi in the notification list.

---

## Not Testable Yet

| Item | Why |
|---|---|
| The real Shiprocket NDR call (`POST /ndr/{awb}/action`) | Path and fields are still to verify against the live API (LLD G19); the mock courier is used |
| Delivering to another pincode | Needs a new booking; support handles it |
| Relisting the item after a return | US-125 / Sprint 7 (LLD G15) |
| Refund retry after a gateway failure | The escrow stays `REFUND_APPROVED`; retried by the US-117 refund reconciliation |

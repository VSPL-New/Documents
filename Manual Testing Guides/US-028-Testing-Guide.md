# US-028 — Item Pickup by Logistics Partner: QA Testing Guide

**Sprint 6 · Shipping & Delivery**

Manual checks of what happens when the courier reports on a pickup: a failed pickup is sorted by the courier's reason
and rescheduled on its own or sent to support, the seller is told, and a successful pickup gives the seller a receipt
(backend only).

> **What this story ships:**
> - the courier's reason carried with every courier event and written into the shipment history
> - `PickupExceptionHandler`: automatic reschedule to the next working day in the same slot, or support escalation
>   (log line `SUPPORT_ESCALATION` and metric `support.escalation{reason}`)
> - seller notifications `PICKUP_FAILED` and the new `PICKED_UP` (the pickup receipt), in app and push
> - a "Picked Up" scan is accepted after a failed pickup and while a reschedule is waiting
> - the dev endpoint `POST /api/v1/dev/logistics/{awb}/events` takes an optional `reason`
>
> **There is no new endpoint, screen or migration.** With Shiprocket the courier works in its own system; its scans
> arrive as events. In dev and test you play the courier with the dev endpoint above (dev and test profiles only).
>
> See `Documents/LLD/Sprint-6-Shipping-Delivery-LLD.md` Part F (F.5 for what was built), and read **Not Testable
> Yet** before filing anything as a bug.

| Setting | Value |
|---|---|
| Backend | Branch `feature/US-028-pickup-events`; `SHIPPING_PROVIDER=mock` (dev profile default) so bookings use the dummy courier |
| App | `main` (no app change in this story). The two new messages show in English in the notification list (Hindi with US-029); push titles are in both languages |
| Settings (`platform_settings`) | `PICKUP_MAX_RESCHEDULES` 2 (shared by the seller's reschedules and the automatic ones) |
| Working days | Monday to Saturday; Sunday is skipped; no holiday calendar |
| Automated tests (backend) | `mvn test "-Dtest=PickupFailureReasonTest,PickupDaysTest,PickupExceptionHandlerTest,PickupReceiptPublisherTest,ShipmentEventProcessorTest,ShipmentStateMachineTest,ShipmentTest,ShipmentBookingServiceTest,DevShipmentSimulation*Test,ShiprocketWebhookParserTest,ShiprocketLogisticsAdapterTest,ShipmentEventStoreReasonTest,PickupNotification*Test,PushPolicyTest,PushCopyTest"`; with Docker also `ShiprocketDeliveryIntegrationTest` |

---

## Test Scenarios Overview

| TC | Scenario | Expected Result |
|---|---|---|
| TC-001 | Picked up | Shipment and order `PICKED_UP`; seller receipt with courier, AWB, order number and time |
| TC-002 | Seller not available | `PICKUP_FAILED` → automatic reschedule to the next working day, same slot; "Seller not available. Rescheduling pickup" with the new date |
| TC-003 | Reschedule booked, then picked up | New date accepted, order stays Pickup Scheduled, then picked up with a receipt |
| TC-004 | Third failure | No reschedule; support alerted (`PICKUP_FAILED_FINAL`); seller told to contact support |
| TC-005 | Item not ready, unknown reason, no reason | Rescheduled like seller not available |
| TC-006 | Item mismatch | Never rescheduled; support alerted; "Item doesn't match order. Escalating to support" |
| TC-007 | Package too large or heavy | Never rescheduled; support alerted |
| TC-008 | Repeated failure scan | Handled once: one notification, one alert |
| TC-009 | Picked up after a failure | Accepted from Pickup Failed; waiting reschedule dropped |
| TC-010 | Picked up without "Out For Pickup" | Straight from Pickup Scheduled to Picked Up |
| TC-011 | Seller reschedules after a failure | US-027 Reschedule still offered while reschedules remain, also after a mismatch |
| TC-012 | Multiple pickups from one seller | Each order handled on its own |
| TC-013 | Notifications | Push channel, priority, deep link, Hindi push title |
| TC-014 | Automated tests | All pass |

---

## Setup — A Booked Pickup

1. Make a delivery order and pack it (US-122 guide TC-006 and the US-026 guide, or the packed-order SQL in the US-027
   guide "Setup").
2. Schedule the pickup as the seller (US-027 guide TC-006). With the dummy courier the booking finishes within a few
   seconds; the card moves to **Scheduled**.
3. Note the order's AWB:

```sql
SELECT s.id AS shipment, s.awb, s.pickup_date, s.pickup_slot FROM shipments s WHERE s.order_id = '<order>';
```

**Playing the courier** (signed in as any user, dev profile):

```http
POST /api/v1/dev/logistics/{awb}/events
Content-Type: application/json

{ "statusLabel": "Pickup Exception", "reason": "Seller not available" }
```

`statusLabel` is the courier's status (`Pickup Exception`, `Pickup Error`, `Out For Pickup`, `Picked Up`, …);
`reason` (optional, up to 200 characters) is the courier's words; `occurredAt` (optional) is the scan time. The answer
shows the shipment's `status`, the order's `orderStatus`, `pickupDate` and `bookingStep`.

**Running the reschedule's booking:** the dummy courier books it right after the event commits. If the dev profile has
`valuex.shipping.job.async-triggers=false`, the booking job runs it within its interval instead.

**Checking the result:**

```sql
SELECT status, pickup_date, pickup_slot, reschedule_date, reschedule_slot, pickup_reschedules, booking_step,
       picked_up_at FROM shipments WHERE order_id = '<order>';
SELECT action, actor_type, note FROM shipment_status_history h JOIN shipments s ON s.id = h.shipment_id
WHERE s.order_id = '<order>' ORDER BY changed_at;
SELECT status FROM orders WHERE id = '<order>';
SELECT status_label, outcome, payload->>'reason' AS reason FROM shipment_events WHERE awb = '<awb>'
ORDER BY received_at;
SELECT event_type, title, body, params FROM notifications WHERE user_id = '<seller>' ORDER BY created_at DESC;
```

Support alerts are in the backend log (`SUPPORT_ESCALATION reason=… shipmentId=… orderId=…`) and in the metric
`support.escalation` (`/actuator/metrics/support.escalation`). The failure count is `shipping.pickup.failed` with the
tags `reason` and `outcome`.

---

## TC-001 — Picked Up

1. Push `{ "statusLabel": "Picked Up" }` for the AWB.

**Expect:**
- Answer: `status` `PICKED_UP`, `orderStatus` `PICKED_UP`.
- History: `CONFIRM_PICKUP` by `LOGISTICS`; `picked_up_at` set.
- Seller notification `PICKED_UP`: "Item picked up" / "Picked up by Mock Standard, AWB {awb}. Order {order number},
  {d MMM, h:mm a}" in India time. Params hold `orderId`, `orderNumber`, `courier`, `awb`, `pickedUpAt`.
- Incoming Orders shows the order under **Shipped**.

## TC-002 — Seller Not Available

1. Push `{ "statusLabel": "Pickup Exception", "reason": "Seller not available" }`.

**Expect:**
- Answer: `status` `PICKUP_RESCHEDULED` (or `PICKUP_SCHEDULED` once the booking ran), `orderStatus`
  `PICKUP_SCHEDULED`.
- History: `FAIL_PICKUP` with note "Pickup Exception: Seller not available", then `RESCHEDULE_PICKUP` by `SYSTEM`.
- `pickup_reschedules` 1; `reschedule_date` is the **next working day after today** in India time (a Saturday failure
  gives Monday), `reschedule_slot` the booked slot.
- Seller notification `PICKUP_FAILED` (high priority): "Pickup failed" / "Seller not available. Rescheduling pickup.
  New pickup on {Tue, 2 Dec}. Tap Reschedule to choose another date". Params: `code` `ERROR_SELLER_UNAVAILABLE`,
  `outcome` `RESCHEDULED`, `date`, `slot`, `reschedulesLeft` 1.
- `shipment_events.payload.reason` is "Seller not available".

## TC-003 — Reschedule Booked, Then Picked Up

1. After TC-002, wait for the booking (or run the booking job).

**Expect:** `status` `PICKUP_SCHEDULED`; `pickup_date` is the new date; `reschedule_date` empty; history `BOOKED`;
a second `PICKUP_SCHEDULED` notification "Pickup booked"; the order stays `PICKUP_SCHEDULED`; the same AWB.

2. Push "Picked Up".

**Expect:** as TC-001.

## TC-004 — Third Failure

1. On a fresh booked pickup, push "Pickup Exception" with "Door locked", let the reschedule book; repeat once more.
2. Push a third "Pickup Exception" with "Door locked".

**Expect:**
- After the third: `status` `PICKUP_FAILED`, `pickup_reschedules` 2, no new `RESCHEDULE_PICKUP` in the history.
- Log `SUPPORT_ESCALATION reason=PICKUP_FAILED_FINAL`.
- Seller notification `PICKUP_FAILED`: "Pickup failed again. Pickup can be rescheduled only twice. Contact support"
  (`code` `ERROR_MAX_PICKUP_RESCHEDULES`, `outcome` `ESCALATED`).
- Incoming Orders: the card has the tag "Pickup failed" and only View Schedule (no reschedules left).
- The order stays `PICKUP_SCHEDULED`; cancelling it is Sprint 7.

## TC-005 — Item Not Ready, Unknown Reason, No Reason

Push "Pickup Exception" with `"reason": "Shipment not ready"`, then on other orders with `"reason": "Rain"` and with
no `reason`. Also try `"statusLabel": "Pickup Error"`.

**Expect:** each is rescheduled as TC-002. The history note is "Pickup Exception: Shipment not ready",
"Pickup Exception: Rain", or just "Pickup Exception" with no reason. Metric `shipping.pickup.failed` tags:
`ITEM_NOT_READY` / `OTHER`.

## TC-006 — Item Mismatch

1. Push "Pickup Exception" with `"reason": "Product mismatch"` (or "Wrong item", "Item doesn't match").

**Expect:**
- `status` `PICKUP_FAILED`; `pickup_reschedules` unchanged (0); no reschedule.
- Log `SUPPORT_ESCALATION reason=PICKUP_ITEM_MISMATCH`.
- Seller notification `PICKUP_FAILED`: "Item doesn't match order. Escalating to support" (`code`
  `ERROR_ITEM_MISMATCH`, `outcome` `MISMATCH`, `reschedulesLeft` 2).

## TC-007 — Package Too Large or Heavy

Push "Pickup Exception" with `"reason": "Overweight shipment"` (or "too large", "weight discrepancy").

**Expect:** as TC-006, with log reason `PICKUP_PACKAGE_TOO_LARGE`.

## TC-008 — Repeated Failure Scan

After TC-006, push the same "Pickup Exception" again (any reason).

**Expect:** the event is stored with outcome `IGNORED`; no second notification and no second `SUPPORT_ESCALATION` line.

## TC-009 — Picked Up After a Failure

1. After TC-006 (shipment `PICKUP_FAILED`), push "Picked Up".

**Expect:** `status` and `orderStatus` `PICKED_UP`; history `CONFIRM_PICKUP` from `PICKUP_FAILED`; receipt sent.

2. On another order, push "Pickup Exception" ("Seller not available") and, **before the reschedule is booked** (set
   `valuex.shipping.job.async-triggers=false`), push "Picked Up".

**Expect:** `status` `PICKED_UP`; `reschedule_date` and `reschedule_slot` empty; `booking_step` `DONE`; the booked
`pickup_date` unchanged; when the booking job runs later, nothing happens to the shipment.

## TC-010 — Picked Up Without "Out For Pickup"

On a booked pickup push only "Picked Up" (no "Out For Pickup" first).

**Expect:** `PICKUP_SCHEDULED → PICKED_UP` directly, no inferred `PICKUP_ASSIGNED` step.

## TC-011 — Seller Reschedules After a Failure

1. After TC-003 (one reschedule used, new pickup booked), open the order in the app.

**Expect:** Incoming Orders shows the order under **Scheduled** with View Schedule and Reschedule Pickup (1 left).

2. After TC-006 (mismatch, 2 left), open the order.

**Expect:** the card has the tag "Pickup failed" with View Schedule and Reschedule Pickup.

3. Tap **Reschedule Pickup** and choose a date (US-027 flow).

**Expect:** the reschedule is accepted and booked; `pickup_reschedules` 1 (decision G5: support may ask the seller to
re-pack and reschedule).

## TC-012 — Multiple Pickups From One Seller

Book two orders of the same seller for the same day; push "Picked Up" for one AWB and "Pickup Exception" for the other.

**Expect:** each shipment moves on its own; one receipt and one failure notification.

## TC-013 — Notifications

With the app signed in as the seller and push enabled:

**Expect:**
- `PICKUP_FAILED` arrives at high priority on the **Orders** channel; `PICKED_UP` at normal priority on the same
  channel. Push titles: "Your pickup could not be completed" / "आपका पिकअप पूरा नहीं हो सका" and "Your item has been
  picked up" / "आपका सामान पिकअप हो गया है" (app language Hindi).
- Tapping either opens Incoming Orders.
- In the notification list both show the English text from the backend (Hindi list text with US-029).

## TC-014 — Automated Tests

Run the commands in the table at the top.

**Expect:** All pass.

---

## Not Testable Yet

| Item | Comes with |
|---|---|
| Real courier events and Shiprocket's real reason texts (the keyword table is a first version) | US-122 G19 (credentials, live smoke test) |
| Hindi text of `PICKUP_FAILED` and `PICKED_UP` in the app's notification list | US-029 |
| The buyer's notification when the item is picked up | US-023 (buyer status notifications) |
| Photo proof of pickup, seller signature, ±30 minute grace | Not given by Shiprocket (decision G3); not planned |
| Cancelling an order after the final failed pickup | Sprint 7 (US-059, admin cancellation) |
| Support tickets for escalations (Sprint 6 writes a log line and a metric) | Sprint 11 support module |

# US-029 — Shipment Tracking: QA Testing Guide

**Sprint 6 · Shipping & Delivery**

Manual checks of shipment tracking for the buyer and the seller:
- the tracking page: steps, delivery estimate, courier and AWB;
- the buyer's messages as the item moves;
- what happens when the courier goes silent or the item is lost.

> **What this story ships:**
> - **API:** `GET /api/v1/orders/{orderId}/tracking`, for the buyer or the seller of the order.
> - **App:** the **Track order** screen (`/orders/{id}/tracking`). It opens from the new notifications, and from the
>   details button of a **Shipped** order in Incoming Orders.
> - **Buyer messages:**
>   - `ORDER_STATUS_CHANGED` for picked up, in transit, out for delivery and delivered;
>   - `SHIPMENT_DELAYED`, once per delay;
>   - `SHIPMENT_LOST`, to buyer and seller.
> - **Realtime:** `order.updated` is sent to buyer and seller on every shipment change; the screen reloads on it.
> - **Hourly stale tracking job:**
>   - polls the courier first;
>   - marks an in-transit shipment delayed;
>   - alerts support once (`TRACKING_STALE`), and after 7 silent days once more (`SUSPECTED_LOST`).
> - **Admin endpoints:** `POST /api/v1/admin/shipments/{id}/report-lost` and `/found`.
> - **Hindi text** in the notification list for the US-028 messages `PICKUP_FAILED` and `PICKED_UP`.
>
> **Migration:** `V52__shipment_tracking.sql`.
>
> See `Documents/LLD/Sprint-6-Shipping-Delivery-LLD.md` Part G (G.8 for what was built). Read **Not Testable Yet**
> before filing anything as a bug.

| Setting | Value |
|---|---|
| Backend | Branch `feature/US-029-shipment-tracking`; `SHIPPING_PROVIDER=mock` (dev profile default) |
| App | Branch `feature/US-029-shipment-tracking`. `SELLER_ORDERS=mock` shows a sample shipment on Track order without a backend |
| Settings (`platform_settings`) | `TRACKING_STALE_HOURS` 24 (6 to 96), `LOST_INVESTIGATION_DAYS` 7 (1 to 30), `DELIVERY_MAX_ATTEMPTS` 3 |
| Stale job interval | Hourly. For testing, start the backend with `VALUEX_SHIPPING_JOB_TRACKING_STALE_INTERVAL_MS=60000` (every minute; the first run comes one interval after start) |
| Tracking link | Only for `shiprocket` shipments: `valuex.shipping.shiprocket.tracking-url-template` (default `https://shiprocket.co/tracking/{awb}`). Mock shipments have none |
| Automated tests (backend) | `mvn test "-Dtest=BuyerOrderStatusTest,TrackingCheckpointCodeTest,OrderTrackingServiceTest,OrderTrackingControllerTest,ShipmentTrackingAdapterTest,TrackingStale*Test,ShipmentInvestigationServiceTest,AdminShipmentControllerTest,TrackingNotificationListenerTest,OrderRealtimeListenerTest,ShipmentEventProcessorTest,ShipmentTest,ShipmentJobsTest,PushPolicyTest"`; with Docker also `ShiprocketDeliveryIntegrationTest` |
| Automated tests (app) | `flutter test test/features/order/tracking_screen_test.dart test/features/order/tracking_repository_test.dart test/features/notifications/tracking_notifications_test.dart test/features/order/seller_incoming_orders_screen_test.dart --dart-define=SKIP_PIXEL_CONTRAST=true` |

---

## Test Scenarios Overview

| TC | Scenario | Expected Result |
|---|---|---|
| TC-001 | Before pickup | Track order says tracking starts once the courier collects the item; status Awaiting pickup |
| TC-002 | Picked up → in transit → out for delivery → delivered | One step each; buyer gets four messages; Contact support gone once delivered |
| TC-003 | Hub scan while in transit | "At logistics hub" step with the hub's name; no message; tracking stays fresh |
| TC-004 | Delivery estimate and courier | "Estimated delivery …" from the courier, "Expected by …" for the quote date; courier name, AWB copy |
| TC-005 | Courier tracking link | Shown and copied for a Shiprocket shipment; hidden for mock |
| TC-006 | Who can see tracking | Buyer and seller yes; anyone else 404; self-pickup order 409 |
| TC-007 | No scan for 24 hours (in transit) | Stale banner; job polls, then marks delayed; one "Delivery delayed" message; support alerted once |
| TC-008 | No scan for 24 hours (picked up / out for delivery) | Stale banner; support alerted once; state unchanged |
| TC-009 | Courier scans again after a stall | Back to in transit; banner gone; a later stall alerts again |
| TC-010 | No scan for 7 days (item stuck at hub) | Support asked once to confirm with the courier (`SUSPECTED_LOST`) |
| TC-011 | Support reports the item lost, then found | Lost banner and step; both parties told; found → back to the seller |
| TC-012 | Courier reports "Lost" | Same as TC-011 without the admin call |
| TC-013 | Delivery attempt failed | Failed step, "Attempt 1 of 3", exception banner (notification and reschedule are US-032) |
| TC-014 | Live refresh and pull to refresh | Screen updates on its own when the courier scans |
| TC-015 | Seller's Shipped order | Details button opens Track order; other buckets still say coming soon |
| TC-016 | Notifications | Text in English and Hindi, Orders tab, opens Track order |
| TC-017 | US-028 messages in Hindi | `PICKUP_FAILED` and `PICKED_UP` shown in Hindi in the list |
| TC-018 | Layout | 320 px wide, 200 % text, Hindi: nothing cut off |
| TC-019 | Automated tests | All pass |

---

## Setup — A Booked Delivery Order

1. Make a delivery order, pack it and schedule the pickup (US-027 guide "Setup" and TC-006). With the dummy courier
   the booking finishes within seconds.
2. Note the order, its AWB and both users:

```sql
SELECT o.id AS order_id, o.order_number, o.buyer_id, o.seller_id, s.id AS shipment, s.awb, s.eta, s.eta_source
FROM orders o JOIN shipments s ON s.order_id = o.id WHERE o.id = '<order>';
```

**Playing the courier** (signed in as any user, dev profile):

```http
POST /api/v1/dev/logistics/{awb}/events
Content-Type: application/json

{ "statusLabel": "Reached at Destination Hub", "location": "Bengaluru Hub" }
```

Labels used here: `Picked Up`, `In Transit`, `Reached at Destination Hub`, `Out For Delivery`, `Delivered`,
`Undelivered`, `Delayed`, `Lost`. `location` and `occurredAt` are optional. A scan dated before the shipment's last
change is placed just after that change (US-092). To make tracking look old, change the time in the database (TC-007)
rather than sending old scans.

**Reading tracking as the buyer or the seller:**

```http
GET /api/v1/orders/{orderId}/tracking
```

**Checking the result:**

```sql
SELECT status, last_event_at, eta, eta_source, tracking_escalated_at, lost_escalated_at FROM shipments
WHERE order_id = '<order>';
SELECT event_type, title, body, params, deep_link FROM notifications WHERE user_id IN ('<buyer>', '<seller>')
ORDER BY created_at DESC;
SELECT status_label, outcome, occurred_at, payload->>'location' FROM shipment_events WHERE awb = '<awb>'
ORDER BY received_at;
```

Support alerts are in the backend log (`SUPPORT_ESCALATION reason=TRACKING_STALE|SUSPECTED_LOST …`) and in the
metric `support.escalation`. The stale job also counts `shipping.tracking.stale{outcome=delayed|escalated|suspected_lost}`.

---

## TC-001 — Before Pickup

1. As the buyer, `GET .../tracking` for the booked order (the app has no order list yet: use the API, or open
   `/orders/{id}/tracking` from a notification later).

**Expect:** 200; `buyerStatus` `AWAITING_PICKUP`; `checkpoints` empty; `courier.name` and `courier.awb` set;
`actions` `["CONTACT_SUPPORT"]`. In the app: "Tracking starts once the courier collects your item".

## TC-002 — Picked Up to Delivered

1. Push `Picked Up` (with `"location": "Pune"`), then `In Transit`, then `Out For Delivery`, then `Delivered`.
2. Read tracking after each.

**Expect:**
- The steps, oldest first: "Picked up from seller · Pune", "In transit to destination", "Out for delivery",
  "Delivered", each with time in India time.
- `buyerStatus` moves through `PICKED_UP`, `IN_TRANSIT`, `OUT_FOR_DELIVERY` and `DELIVERED`. The app's chip matches.
- The buyer has exactly three `ORDER_STATUS_CHANGED` notifications. Title "Order update"; bodies "Your item has been
  picked up", "Your item is on its way", "Your item is out for delivery". Deep link `/orders/{id}/tracking`. The
  seller gets none of these.
- On delivery the buyer gets `RECEIPT_PROOF_REQUESTED` ("Your item is delivered") instead of a fourth "Order update"
  (US-030, plan G4; see the US-030 guide, TC-001).
- Once delivered, the app shows no Contact support. For the buyer, `actions` is `["CONFIRM_RECEIPT"]` (US-030); for
  the seller it is empty.

## TC-003 — Hub Scan While in Transit

1. After `In Transit`, push `Reached at Destination Hub` with `"location": "Bengaluru Hub"`.

**Expect:**
- The shipment stays `IN_TRANSIT`, and the raw event is `IGNORED`.
- An "At logistics hub · Bengaluru Hub" step after "In transit to destination".
- No notification.
- `last_event_at` is the hub scan's time, so tracking is not stale.
- If the hub scan is the first scan after pickup, it moves the shipment to in transit and shows once, as
  "At logistics hub".

## TC-004 — Delivery Estimate and Courier

1. Read tracking before any courier estimate: `eta_source` `QUOTE`. The app shows "Expected by {date}".
2. Push a webhook or poll scan carrying an `etd` (Shiprocket only), or set `eta_source = 'PARTNER'` in the
   database. The app shows "Estimated delivery {date}".
3. Tap the copy icon next to the tracking number.

**Expect:** the courier's name and AWB show; "Tracking number copied", and the AWB is on the clipboard.

## TC-005 — Courier Tracking Link

1. Mock shipment: no "Copy courier tracking link" button, and `courier.trackingUrl` is null.
2. With `SHIPPING_PROVIDER=shiprocket`, or after `UPDATE shipments SET partner = 'shiprocket' WHERE id = …`:
   `trackingUrl` is `https://shiprocket.co/tracking/{awb}`.
3. Tap **Copy courier tracking link**.

**Expect:** "Link copied. Open it in your browser". The app does not open a browser (Not Testable Yet).

## TC-006 — Who Can See Tracking

| Caller | Expect |
|---|---|
| Buyer of the order | 200 |
| Seller of the order | 200 |
| Any other user | 404 `ERROR_ORDER_NOT_FOUND` |
| Unknown order id | 404 `ERROR_ORDER_NOT_FOUND` |
| Self-pickup order (buyer) | 409 `ERROR_ORDER_ACTION_NOT_ALLOWED` |
| No token | 401 |

## TC-007 — No Scan for 24 Hours (in Transit)

1. With the shipment `IN_TRANSIT`, make it silent:
   `UPDATE shipments SET last_event_at = NOW() - INTERVAL '25 hours' WHERE order_id = '<order>';`
2. Read tracking: `flags.stale` true, `flags.warning` `WARNING_TRACKING_DELAYED`. The app shows "Tracking not
   updated. We're investigating".
3. Wait for the stale job (fast interval, see Settings).

**Expect:**
- The mock courier is polled first (no new scans).
- The shipment becomes `SHIPMENT_DELAYED`: history `DELAY` by `SYSTEM`, note "no courier scan".
- `tracking_escalated_at` is set.
- One `TRACKING_STALE` alert.
- The buyer gets one `SHIPMENT_DELAYED`: "Delivery delayed" / "Delivery delayed due to logistical issues".
- Tracking shows `flags.exception` `ERROR_SHIPMENT_EXCEPTION`, with the banner and a "Delayed" step.
- Further runs alert nothing more.

## TC-008 — No Scan for 24 Hours (Picked Up or Out for Delivery)

1. As in TC-007, with the shipment `PICKED_UP`, then again with `OUT_FOR_DELIVERY`.

**Expect:** the stale banner; one `TRACKING_STALE` alert each; the state does not change (no delayed state from
these, LLD B.3); no buyer message.

## TC-009 — Courier Scans Again After a Stall

1. After TC-007, push `In Transit` (current time).

**Expect:**
- The shipment returns to `IN_TRANSIT` (`RESUME`).
- `tracking_escalated_at` is cleared and the banners are gone.
- Repeating TC-007 alerts again, once.

## TC-010 — No Scan for 7 Days (Item Stuck at Hub)

1. `UPDATE shipments SET last_event_at = NOW() - INTERVAL '8 days' WHERE order_id = '<order>';`
2. Wait for the stale job.

**Expect:** one `SUSPECTED_LOST` alert; `lost_escalated_at` set; further runs do not alert again.

## TC-011 — Support Reports the Item Lost, Then Found

1. As a normal user, `POST /api/v1/admin/shipments/{shipment}/report-lost`: 403.
2. As an admin (role `ADMIN` or `SUPER_ADMIN`), `POST .../found` before any loss: 400 `INVALID_STATE_TRANSITION`.
3. As the admin, `POST .../report-lost`.

**Expect:**
- 200 with `status` `INVESTIGATION_OPENED`.
- History rows `REPORT_LOST` by `ADMIN` with the admin's id, then `OPEN_INVESTIGATION`.
- Order `SHIPMENT_LOST`.
- Buyer and seller each get one `SHIPMENT_LOST`: "Item cannot be located" / "Item cannot be located. Dispute
  process initiated", high priority.
- Tracking: `flags.exception` `ERROR_ITEM_LOST`, a last step "Item cannot be located", `buyerStatus` `DISPUTE`, and
  Contact support still offered.

4. `POST .../found`: 200 with `RETURN_TO_SELLER`. An unknown shipment id: 404 `SHIPMENT_NOT_FOUND`.

## TC-012 — Courier Reports "Lost"

1. Push `Lost` for a moving shipment.

**Expect:** the same as TC-011 step 3, with the actor `LOGISTICS`.

## TC-013 — Delivery Attempt Failed

1. From out for delivery, push `Undelivered`.

**Expect:**
- A "Delivery attempt failed" step.
- "Attempt 1 of 3" above the timeline.
- `flags.exception` `ERROR_SHIPMENT_EXCEPTION`.
- Status chip "Out for delivery".
- No US-029 notification (the failed-delivery message and reschedule are US-032).

## TC-014 — Live Refresh and Pull to Refresh

1. Open Track order on a phone signed in as the buyer (or the seller).
2. Push a courier scan.

**Expect:** the screen updates within seconds without touching it (`order.updated`). Pulling down also reloads it.
With the server's realtime off, pull to refresh still works.

## TC-015 — Seller's Shipped Order

1. In Incoming Orders, tap the details button of an order under **Shipped**.

**Expect:** Track order opens for that order. The details button of an order in New, Packing or Scheduled still shows
"This is coming soon".

## TC-016 — Notifications

**Expect:**
- The new messages are in the **Orders** tab, with the delivery icon (the lost one has a warning icon).
- Tapping one opens Track order for its order.
- With the app in Hindi, the texts are Hindi, for example "ऑर्डर अपडेट" / "आपका सामान रास्ते में है".
- Push titles are in both languages: "Your order has an update", "Your delivery is delayed", "We cannot locate your
  item".

## TC-017 — US-028 Messages in Hindi

1. With the app in Hindi, open notifications for a seller who has a `PICKUP_FAILED` (rescheduled) and a `PICKED_UP`.

**Expect:**
- "पिकअप विफल" / "विक्रेता उपलब्ध नहीं थे। पिकअप दोबारा तय किया जा रहा है. नया पिकअप …".
- "सामान पिकअप हो गया" / "{courier} ने पिकअप किया, AWB …".
- The receipt now sits in **Orders**; it was "Others" before.

## TC-018 — Layout

1. On a 320 px wide device with the largest text size and Hindi, open Track order with a stale and a failed-attempt
   shipment.

**Expect:** nothing overflows or is cut off; all text is readable; buttons are at least 48 dp; the screen reader reads
each step as one item.

## TC-019 — Automated Tests

Run the two commands in the Settings table. **Expect:** all pass.

---

## Not Testable Yet

| What | Why | When |
|---|---|---|
| ~~Buyer opening tracking from an order list or order details~~ | **Built by US-023:** My Orders "Track order" and Order Details "Track live shipment" | Done |
| Opening the courier page in a browser | `url_launcher` could not be added in this build; the link is copied | Follow-up |
| Contact support | The support module does not exist; the button says coming soon | Sprint 11 |
| Failed delivery message, NDR window, Reschedule delivery | Part H | US-032 |
| Refund after a loss | Needs escrow (US-091) and `EscrowRefundService` (H.5) | US-032 / US-091 |
| Real Shiprocket estimates and tracking page | Needs the live account (LLD G7, G19) | Production switch |
| Admin screen for lost and found | Endpoints only | Sprint 10 |

# US-027 — Pickup Scheduling: QA Testing Guide

**Sprint 6 · Shipping & Delivery**

Manual checks of Schedule Pickup, Reschedule Pickup and View Schedule (mobile), their four endpoints, the booking with
the dummy courier, the seller's pickup notifications and the pickup SLA job (backend).

> **What this story ships:**
> - `GET /api/v1/seller/orders/{id}/pickup/options`
> - `POST /api/v1/seller/orders/{id}/pickup` (202)
> - `GET /api/v1/seller/orders/{id}/pickup`
> - `POST /api/v1/seller/orders/{id}/pickup/reschedule` (202)
> - migration `V50__pickup_scheduling.sql` (reschedule date and slot, `pickup_reminded_at`, booking index,
>   `PICKUP_DAYS_AHEAD` setting)
> - the reschedule booking path (only a new pickup request), `PickupSlaJob`, `SupportEscalationPort` (log + metric)
> - notifications `PICKUP_SCHEDULED`, `PICKUP_SCHEDULE_REMINDER`, `PICKUP_ESCALATED` (in app and push, English and
>   Hindi)
> - the Make Schedule Pickup screen, the View Schedule sheet, and Schedule Pickup opening straight after packing
> - the dev stand-in `POST /api/v1/dev/shipments/{id}/schedule-and-book` is **removed**; use the real endpoint
>
> **Checkout (US-021) is not built.** Make an order with `POST /api/v1/dev/orders` (US-122 guide TC-006) and pack it
> (US-026 guide), or insert a packed order with the SQL below, or use the app's sample orders.
>
> See `Documents/LLD/Sprint-6-Shipping-Delivery-LLD.md` Part E (E.8 for what was built), and read **Not Testable
> Yet** before filing anything as a bug.

| Setting | Value |
|---|---|
| Backend | Branch `feature/US-027-pickup-scheduling`; `SHIPPING_PROVIDER=mock` (dev profile default) so bookings use the dummy courier |
| App | Branch `feature/US-027-pickup-scheduling`. Sample orders: `--dart-define=SELLER_ORDERS=mock` (dev configs only); "Mechanical Keyboard HHKB Pro 2" is already booked; pack "Sony A7III Camera Body" to schedule a new pickup |
| Settings (`platform_settings`) | `PICKUP_DAYS_AHEAD` 7, `PICKUP_SLA_HOURS` 48, `PICKUP_MAX_RESCHEDULES` 2 |
| Slots (India time) | Morning 10:00–13:00, Afternoon 13:00–16:00, Evening 16:00–19:00; a slot closes 2 hours before it starts |
| Dummy courier | A buyer pincode starting with `9` has no courier |
| Automated tests (backend) | `mvn test "-Dtest=PickupSchedulingServiceTest,PickupWindowTest,PickupControllerTest,PickupBookingAdapterTest,PickupSlaServiceTest,ShipmentBookingServiceTest,ShipmentPickupSchedulerTest,ShipmentTest,PickupNotification*Test,SellerPickupIntegrationTest,ShiprocketDeliveryIntegrationTest"` (Docker running; on this machine set `JAVA_TOOL_OPTIONS="-Duser.timezone=Asia/Kolkata"` first) |
| Automated tests (app) | `flutter test test/features/order test/features/notifications/pickup_notifications_test.dart --dart-define=SKIP_PIXEL_CONTRAST=true` |

---

## Test Scenarios Overview

| TC | Scenario | Expected Result |
|---|---|---|
| TC-001 | Open Schedule Pickup | From Schedule Pickup on the card, and straight after packing |
| TC-002 | Screen content (Make) | Address card, 8 date chips, 3 slots, courier card, availability box, deadline, Confirm Pickup |
| TC-003 | Dates and slots | Today only while a slot starts more than 2 hours away; closed slots greyed |
| TC-004 | Address: change, add, incomplete | Sheet with saved addresses and "Add a new address"; incomplete address flagged and refused |
| TC-005 | Availability and consent | Confirm disabled until ticked; consent only for an address never shared |
| TC-006 | Schedule and booking | "Arranging your pickup…", then "Pickup Scheduled!" with courier and AWB; card moves to Scheduled |
| TC-007 | No courier in the area | "No pickup service in your area. Contact support"; nothing scheduled |
| TC-008 | Booking fails | "We couldn't book the pickup" with Try again; card back to Schedule Pickup with the reason |
| TC-009 | View Schedule | Date, slot, address, courier, AWB, "Contact support", label link, Reschedule |
| TC-010 | Reschedule | Address read-only; only a new pickup request; counter shared; third refused |
| TC-011 | Past or closed slot (API) | 422 `ERROR_INVALID_TIMESLOT` "Selected time slot unavailable" |
| TC-012 | Pickup SLA | Reminder at 48 h; escalation the day after a missed pickup; each once |
| TC-013 | Notifications | Booked, reminder, delayed: in app and push, English and Hindi, open Incoming Orders |
| TC-014 | Ownership, state and account | Other seller 404; before packing 422; twice 409; suspended 403 |
| TC-015 | Hindi, 200% text, screen reader | No overflow; headings and labels |
| TC-016 | Automated tests | All pass |

---

## Setup — A Packed Order

Sign in as the **seller** and note your user id and one of your listing ids; you also need a **buyer** user id. The
seller needs at least one saved address (Profile > My Addresses).

```sql
WITH o AS (
  INSERT INTO orders (order_number, checkout_id, buyer_id, seller_id, delivery_mode, payment_option, status,
                      item_amount, shipping_amount, total_amount, delivery_address, seller_display_name,
                      shipping_courier_id, shipping_courier_name, created_at, updated_at)
  VALUES ('VX-QA-' || nextval('order_number_seq'), gen_random_uuid(), '<buyer>', '<seller>', 'DELIVERY', 'PAY_NOW',
          'SELLER_PROOF_UPLOADED', 55000, 99, 55099,
          '{"line1": "12 MG Road", "city": "Bengaluru", "state": "Karnataka", "pincode": "560001"}',
          'QA Seller', '102', 'Mock Standard', now() - interval '2 hours', now())
  RETURNING id
), i AS (
  INSERT INTO order_items (order_id, listing_id, seller_id, price, title)
  SELECT id, '<listing>', '<seller>', 55000, 'iPhone 15 Pro Max' FROM o
)
INSERT INTO shipments (order_id, status, partner, courier_id, courier_name, quoted_cost, declared_value,
                       weight_grams, length_cm, breadth_cm, height_cm)
SELECT id, 'SHIPPING_REQUIRED', 'mock', '102', 'Mock Standard', 99, 55000, 1200, 30, 20, 10 FROM o
RETURNING order_id;
```

For TC-007 use a delivery pincode starting with `9` (for example `900001`). For TC-014 also insert one order with
status `SELLER_PACKING_PENDING`.

**Checking the result:**

```sql
SELECT status, pickup_date, pickup_slot, reschedule_date, reschedule_slot, pickup_reschedules, booking_step,
       booking_error, awb, courier_name, pickup_token, label_url, pickup_reminded_at, escalated_at
FROM shipments WHERE order_id = '<order>';
SELECT action, actor_type, note FROM shipment_status_history h JOIN shipments s ON s.id = h.shipment_id
WHERE s.order_id = '<order>' ORDER BY changed_at;
SELECT status FROM orders WHERE id = '<order>';
SELECT address_id, status, consent_at FROM pickup_locations WHERE seller_id = '<seller>';
SELECT event_type, title, body, params FROM notifications WHERE user_id = '<seller>' ORDER BY created_at DESC;
```

---

## TC-001 — Open Schedule Pickup

1. Profile > Selling > **Incoming Orders**; on the packed order (Packing group) tap **Schedule Pickup**.

**Expect:** Schedule Pickup opens for that order (no "coming soon").

2. On a New delivery order tap **Start Packing**, pack it (US-026 guide TC-003) and tap **Submit Proof & Schedule
   Pickup**.

**Expect:** "Proof uploaded. Schedule the pickup next", and Schedule Pickup opens at once for that order (plan G8).

## TC-002 — Screen Content (Make)

**Expect, top to bottom:**
- Back button, "Schedule Pickup", "Choose a convenient time for pickup".
- **Pickup Address** card: your preselected address (the listing's pickup address if it has one, else your default)
  with **Change**.
- **Select Date**: chips with weekday, day and month, today first when a slot is still open, 8 at most.
- **Select Time Slot**: Morning, Afternoon, Evening in two columns with their times; no "Full" (plan G3).
- **Logistics Partner**: the courier the buyer chose (for example "Mock Standard"), "Tracked • Insured •
  Door-to-door" (plan G5).
- "I will be available at this address during this slot".
- "Schedule by …" (order time + 48 hours).
- **Confirm Pickup**, disabled.

## TC-003 — Dates and Slots

1. Before 14:00 (India): **expect** today's chip; slots that start within 2 hours read **Closed** and cannot be tapped.
2. After 17:00: **expect** no chip for today; tomorrow is first.
3. Pick a slot, then switch to a date where it is closed: **expect** the slot is cleared.
4. Set `PICKUP_DAYS_AHEAD` to `3` and reopen: **expect** today plus 3 days at most.

## TC-004 — Address: Change, Add, Incomplete

1. Tap **Change**. **Expect** a sheet "Choose pickup address" with your saved addresses and **Add a new address**.
2. Choose another address. **Expect** the card shows it.
3. **Add a new address**, save it. **Expect** it is selected and the consent box appears (TC-005).
4. Make an address incomplete (`UPDATE addresses SET city = '' WHERE id = '<address>';`), choose it. **Expect** red
   "This address is incomplete. Update it or choose another" and Confirm disabled.
5. API: post that address id. **Expect** 422 `ERROR_INVALID_ADDRESS`. Also with another user's address id.

## TC-005 — Availability and Consent

1. Choose a date and slot without ticking availability. **Expect** Confirm disabled; the API answers 400
   `ERROR_VALIDATION` with `"available": false`.
2. For an address never used for a pickup, **expect** the box "I agree to share my name, phone number and this address
   with the courier"; Confirm stays disabled until ticked. API without `"consent": true`: 400 `ERROR_VALIDATION`.
3. After one pickup from that address, schedule another order from it. **Expect** no consent box, and one
   `pickup_locations` row with `consent_at`.

## TC-006 — Schedule and Booking

1. Choose tomorrow, Morning, tick availability (and consent), tap **Confirm Pickup**.

**Expect:**
- "Arranging your pickup…" with a spinner, then within seconds "Pickup Scheduled!" with the date, slot, "Mock
  Standard will collect your item" and "Tracking number …".
- **Done** returns to Incoming Orders with "Pickup booked"; the card is in Scheduled with View Schedule and
  Reschedule Pickup.
- Database: shipment `PICKUP_SCHEDULED`, `awb`, `pickup_token`, `label_url` set; order `PICKUP_SCHEDULED`; history
  `SELECT_SLOT` (SELLER), `START_BOOKING`, `BOOKED`.
- A `PICKUP_SCHEDULED` notification (TC-013).

2. API call:
```http
POST /api/v1/seller/orders/{orderId}/pickup
{ "date": "<tomorrow>", "slot": "MORNING", "addressId": "<address>", "available": true, "consent": true }
```
**Expect** 202 with the order card tagged `ARRANGING_PICKUP` and no buttons.

3. If the booking is still running after a minute (stop the backend's async trigger with
   `valuex.shipping.job.async-triggers=false`): **expect** "We'll notify you when the pickup is booked" and **Done**.

## TC-007 — No Courier in the Area

Use the order whose buyer pincode starts with `9`. Confirm.

**Expect:** "No pickup service in your area. Contact support"; you stay on the screen; API 409
`ERROR_NO_LOGISTICS_AVAILABLE`; the shipment stays `SHIPPING_REQUIRED` with no history row.

## TC-008 — Booking Fails

Make the dummy courier refuse (automated in `SellerPickupIntegrationTest`; by hand, point `SHIPPING_PROVIDER=shiprocket`
at a wrong `SHIPROCKET_BASE_URL` and shorten the retries as in the US-122 guide TC-008).

**Expect:**
- "We couldn't book the pickup" with the reason ("We could not arrange the shipment. Please try again") and
  **Try again**, which returns to the choices.
- Incoming Orders: the card is back in Packing with **Schedule Pickup** and the reason; the shipment is
  `SHIPPING_REQUIRED` with `booking_error`.

## TC-009 — View Schedule

Tap **View Schedule** on a booked order.

**Expect:**
- "Pickup schedule" with date, time slot, pickup address, courier and tracking number (AWB).
- "Contact support for the courier's contact details" (the courier's agent is not given by the partner, plan G12).
- **Download label** copies the label link ("Label link copied…").
- **Reschedule** and "2 reschedules left"; hidden once none remain.
- While a new date waits for the courier: "New date requested: …".

## TC-010 — Reschedule

1. Tap **Reschedule Pickup** (or Reschedule in View Schedule).

**Expect:** "Reschedule Pickup"; the booked address without **Change**; "2 reschedules left"; no consent box.

2. Choose another date and slot and confirm.

**Expect:**
- "Pickup Scheduled!" with the new date; Incoming Orders says "Pickup booked".
- Database: the same `awb`; `pickup_reschedules` 1; new `pickup_date` and `pickup_slot`; history
  `RESCHEDULE_PICKUP` then `BOOKED`; the order stays `PICKUP_SCHEDULED`; no new partner order.
- A second `PICKUP_SCHEDULED` notification.

3. Reschedule once more, then try a third time.

**Expect:** the card shows only View Schedule; the API answers 409 `ERROR_MAX_PICKUP_RESCHEDULES` "Pickup can be
rescheduled only twice. Contact support".

4. If the courier refuses the new date (automated in `ShipmentBookingServiceTest`): **expect** the old date stays,
   View Schedule shows the reason, and the screen says "The courier could not take the new date. Your pickup stays as
   booked".

## TC-011 — Past or Closed Slot (API)

Post yesterday, a date 8 days ahead, today's slot that starts within 2 hours, or `"slot": "NIGHT"`.

**Expect:** 422 `ERROR_INVALID_TIMESLOT` "Selected time slot unavailable". In the app, a refused slot reloads the dates.

## TC-012 — Pickup SLA

The job runs every 15 minutes (`valuex.shipping.job.pickup-sla-interval-ms`).

1. Not scheduled in time: make a packed order 49 hours old
   (`UPDATE orders SET created_at = now() - interval '49 hours' WHERE id = '<order>';`). After the next run,
   **expect** `pickup_reminded_at` set, a `PICKUP_SCHEDULE_REMINDER` notification, and the log line
   `SUPPORT_ESCALATION reason=PICKUP_NOT_SCHEDULED`. The next run adds nothing.
2. Courier did not come: on a booked order set `pickup_date` to two days ago. After the next run, **expect**
   `escalated_at` set, a `PICKUP_ESCALATED` notification "Pickup delayed. We'll notify you when rescheduled", and
   `SUPPORT_ESCALATION reason=PICKUP_OVERDUE`. The next run adds nothing.
3. The metric `support.escalation{reason}` at `/actuator/metrics/support.escalation` counts both.

## TC-013 — Notifications

**Expect** in the Notifications Orders tab, with a courier icon, opening Incoming Orders when tapped:
- "Pickup booked" / "Mock Standard will collect iPhone 15 Pro Max on Tue, Dec 1".
- "Schedule your pickup" / "Pack the item and schedule the pickup now so the order is not delayed".
- "Pickup delayed" / "Pickup delayed. We'll notify you when rescheduled".

In Hindi the titles and bodies are Hindi. With push set up, each arrives on the `orders` channel (the reminder at
high priority).

## TC-014 — Ownership, State and Account

- Another seller's order: 404 `ERROR_ORDER_NOT_FOUND`.
- An order still packing: options and schedule 422 `ERROR_IMAGE_REQUIRED`; the screen says "Please upload package
  images before scheduling pickup".
- Schedule twice, or reschedule an order not booked: 409 `ERROR_ORDER_ACTION_NOT_ALLOWED`; the app returns to the list
  with "This order has already moved to the next step. Refreshing".
- A self-pickup order: 409.
- Suspended seller: 403 `ERROR_ACCOUNT_NOT_ACTIVE`; the app sends them to the blocked page.

## TC-015 — Hindi, 200% Text, Screen Reader

1. Hindi at 200% text. **Expect** no overflow; the date chips grow; the button stays at the bottom.
2. With TalkBack or VoiceOver: the title and section titles are headings; date chips read the full date; slots read
   "Morning, 10:00 AM – 1:00 PM" and "Closed" when closed; **Change** reads "Change pickup address"; the result title
   is announced.

## TC-016 — Automated Tests

Run the commands in the table at the top.

**Expect:** All pass. On this machine, `google_accessibility_test.dart` (2 tests) also fails on a clean main.

---

## Not Testable Yet

| Item | Comes with |
|---|---|
| Real orders created by payment | US-021 |
| The courier's agent name and phone | Not given by Shiprocket (plan G12); "Contact support" until it is |
| Track button and the tracking timeline | US-029 |
| Automatic reschedule after a failed pickup (shares the reschedule limit) | Built in US-028: see `US-028-Testing-Guide.md` TC-002 to TC-004 |
| Real Shiprocket pickup requests and labels | US-122 G19 (credentials) |
| Support tickets for escalations (Sprint 6 writes a log line and a metric) | Sprint 11 support module |
| The app refreshing on `order.updated` (it polls for up to a minute instead) | The app's realtime order topic |

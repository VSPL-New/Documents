# US-023 — Order Creation and Tracking: QA Testing Guide

**Sprint 5 · Cart, Checkout & Payments**

Manual checks of what the buyer and the seller see about an order:
- **My Orders**, the buyer's list (Profile → My Orders);
- **Order Details**, one order for its buyer or seller, following the Make "Order Details" design;
- the buyer's notifications for awaiting pickup, cancelled and returned to seller;
- the live refresh when the order moves.

> **What this story ships:**
> - **API:**
>   ```http
>   GET /api/v1/orders?page=0&size=20     # the caller's orders as a buyer, newest first (size capped at 50)
>   GET /api/v1/orders/{orderId}          # one order, for its buyer or seller; 404 ERROR_ORDER_NOT_FOUND otherwise
>   ```
>   The details carry `viewer`, `buyerStatus`, `escrowProtected`, `item` (with the listing's `condition`),
>   `counterparty` (the seller for the buyer, the buyer for the seller, with `verified` for an Aadhaar-verified
>   seller), four `progress` steps, `eta`, `timeline`, `shipment`, `address` (name and masked phone), `payment`,
>   `sellerProofs`, `buyerProofs`, `flags` and `actions`.
> - **Progress steps:** delivery: Ordered, Shipped, In transit, Delivered. Self-pickup: Ordered, Ready for pickup,
>   Collected, Completed. The latest reached step is current; all are done once delivered or completed; none is current
>   once cancelled or returned.
> - **Stale:** an open delivery order unchanged for `TRACKING_STALE_HOURS` (24), or a courier silent for that long,
>   sets `flags.stale` with `WARNING_TRACKING_DELAYED` and the `CONTACT_SUPPORT` action.
> - **Messages:** `ORDER_STATUS_CHANGED` to the buyer when the order reaches `PICKUP_SCHEDULED` ("Your order is
>   awaiting pickup by the courier"), `CANCELLED` ("Your order was cancelled") or `RETURN_TO_SELLER` ("Your item is
>   being returned to the seller"); these open `/orders/{id}`. `ORDER_PLACED` now opens `/orders/{id}` too. A Pay at
>   Pickup no-show cancellation keeps its own `ORDER_PICKUP_CANCELLED` and sends no second message.
> - **Realtime:** `order.updated` `{orderId, orderState}` to both parties on every order move (the shipment moves
>   already sent it).
> - **App:** My Orders, Order Details, the courier line and **Track live shipment** (opens the US-029 tracking),
>   **Confirm Delivery** (opens US-030), and the entry points: Profile → My Orders, the order confirmation's
>   **View order**, Incoming Orders' details button, and the notifications.
>
> **No migration.**
>
> Design: `Documents/LLD/Sprint-5-Cart-Checkout-Payments-LLD.md` Part H (H.3 for what was built) and
> `US-Implementation-Plans/US-023-Implementation-Plan.md`.

| Setting | Value |
|---|---|
| Backend | Branch `feature/US-023-order-details`; `SHIPPING_PROVIDER=mock` (dev profile default) |
| App | Branch `feature/US-023-order-details`. With `SELLER_ORDERS=mock`, My Orders shows two sample orders (one in transit, one delivered) without a backend |
| Settings (`platform_settings`) | `TRACKING_STALE_HOURS` 24 |
| Automated tests (backend) | `mvn test "-Dtest=OrderDetailServiceTest,OrderProgressTest,OrderDetailControllerTest,TrackingNotificationListenerTest,OrderNotificationListenerTest,OrderRealtimeListenerTest,OrderListingAdapterTest,OrderPartyDirectoryAdapterTest,PackingServiceTest,OrderTrackingServiceTest"`; with Docker also `OrderDetailIntegrationTest` |
| Automated tests (app) | `flutter test --dart-define=SKIP_PIXEL_CONTRAST=true test/features/order/order_details_screen_test.dart test/features/order/my_orders_screen_test.dart test/features/order/order_detail_repository_test.dart test/features/notifications/tracking_notifications_test.dart test/features/checkout/order_confirmation_screen_test.dart test/features/order/seller_incoming_orders_screen_test.dart test/features/profile/profile_test.dart` |

---

## Test Scenarios Overview

| TC | Scenario | Expected |
|---|---|---|
| TC-001 | My Orders | Newest first; order ID, status chip, image, title, price, seller, date; buttons by status |
| TC-002 | Order Details for the buyer, in transit | Make blocks; "Arriving tomorrow"; four steps with times and the hub; courier and AWB; Track live shipment |
| TC-003 | Timeline | Each buyer status once, oldest first, with its time |
| TC-004 | Delivered, then completed | Confirm Delivery opens the receipt; after completion Rate seller (coming soon) |
| TC-005 | Pay at Pickup self-pickup order | "Not protected by escrow"; pickup steps; pickup address; "Pay at pickup" |
| TC-006 | Seller's view | "Bought by"; no Chat; buyer's photos after completion; opened from Incoming Orders |
| TC-007 | Photos | Buyer sees the seller's packing photos once submitted |
| TC-008 | Stale and exception | Banners and Contact support (coming soon) |
| TC-009 | Refusals | Another user or unknown id → 404 |
| TC-010 | Notifications | Awaiting pickup, cancelled, returned; English and Hindi; open Order Details |
| TC-011 | Live refresh | The open page reloads when the order moves |
| TC-012 | Two items from one seller | Two orders, two cards (EC3) |
| TC-013 | Coming soon buttons | Download invoice, Report an issue, Get help |
| TC-014 | Layout and accessibility | 320 px, 200 % text, Hindi, 48 dp buttons, screen reader |
| TC-015 | Automated tests | All pass |

---

## Setup — Orders to Look At

1. As a buyer, buy one delivery item and one self-pickup item with **Pay at Pickup** (US-021, US-022 guides).
2. Move the delivery order with the seller's flow (US-112 Start Packing, US-026 photos, US-027 pickup) and the dev
   courier simulation (US-028, US-029 guides) to `IN_TRANSIT`.

**Reading the API** (as the buyer, then as the seller):

```http
GET /api/v1/orders
GET /api/v1/orders/{orderId}
```

**Checking the data:**

```sql
SELECT id, order_number, status, delivery_mode, payment_option, updated_at FROM orders WHERE buyer_id = '<buyer>'
ORDER BY created_at DESC;
SELECT to_status, changed_at FROM order_status_history WHERE order_id = '<order>' ORDER BY changed_at;
SELECT user_id, event_type, body, deep_link FROM notifications WHERE dedupe_key LIKE '<order>:%' ORDER BY created_at;
```

---

## TC-001 — My Orders

1. Profile → **My Orders**.

**Expect:** newest order first. Each card: "Order VX-…", the status chip, the image, title, total, "Sold by {seller}",
"Ordered {date}". **Track order** on delivery orders (not cancelled); **Confirm Delivery** while the buyer checks a
delivered item; **Rate seller** once completed (coming soon). Tapping a card opens Order Details. With more than 20
orders the next page loads on scroll. With none: "You haven't placed any orders yet". With the backend down: "Unable to load
orders. Refresh" and **Retry** (text changed by US-070). The status chips under the title are US-070 (TC-001 to TC-004
of its guide).

## TC-002 — Order Details for the Buyer, In Transit

1. Open the in-transit order.

**Expect:**
- header "Order details", "Order VX-…" and a copy icon ("Order number copied");
- hero: "In transit" chip, "Arriving tomorrow" (or "Arriving today" / "Arriving {date}", never a time), four steps
  (Ordered and Shipped done with time and place, In transit current, Delivered to do), "{courier} · AWB {awb}" and
  **Track live shipment**, which opens the US-029 tracking;
- item: "PRE-OWNED · {CONDITION}" (just "NEW" for a new item; nothing if the listing has no condition), title, price,
  "Qty 1 · Shipping included";
- "Payment protected · IN ESCROW";
- "Sold by" with the seller's name, a verified tick only for an Aadhaar-verified seller, and **Chat** (opens the chat
  about the item, or a message if the server refuses); no rating, sales or reply time, and no Call button;
- delivery address with the buyer's name and masked phone (98XXXX3210);
- payment summary: item price, shipping ("Free" at 0), fees if any, total, "Paid on {date}";
- order timeline; **Report an issue** and **Get help**.

## TC-003 — Timeline

**Expect:** Awaiting pickup (at the order's creation), Picked up, In transit…, each once, oldest first, with date and
time. Packing and booking steps do not add rows (they are all "Awaiting pickup").

## TC-004 — Delivered, Then Completed

1. Simulate delivery. **Expect:** all four steps done, no "Arriving", **Confirm Delivery** opens the US-030 receipt
   screen.
2. Confirm (US-031). **Expect:** chip "Completed", **Rate seller** (coming soon), no Confirm Delivery.

## TC-005 — Pay at Pickup Self-Pickup Order

**Expect:** chip "Pay at pickup", "Not protected by escrow" with the explanation, steps Ordered (done), Ready for
pickup (current), Collected, Completed; "Qty 1 · Self pickup"; "Pickup address" with the seller's name and masked
phone; "Pay at pickup" instead of "Paid on"; no Arriving line, courier line or Track live shipment.

## TC-006 — Seller's View

1. As the seller, Profile → Incoming Orders → the order's details button (any group, not only Shipped).

**Expect:** the same page with "Bought by {buyer}" and no Chat; the escrow card says the buyer's payment is held until
they confirm. After the buyer confirms (US-031): "Buyer's photos on receipt" shows their photos.

## TC-007 — Photos

1. As the buyer, open an order whose seller completed packing (US-026).

**Expect:** "Seller's packing photos" with the submitted photos. Drafts (before Mark as packed) are never shown.

## TC-008 — Stale and Exception

```sql
UPDATE orders SET updated_at = now() - interval '25 hours' WHERE id = '<packing order>';
```

**Expect:** the amber "Tracking not updated. We're investigating" banner and **Contact support** (coming soon). A
courier delay (US-029 simulation `SHIPMENT_DELAYED`) adds the red "Delivery delayed due to logistical issues" banner.
A completed, cancelled or self-pickup order is never stale.

## TC-009 — Refusals

`GET /api/v1/orders/{orderId}` as a third user, for an unknown id, and for an order with `deleted_at` set. **Expect:**
404 `ERROR_ORDER_NOT_FOUND` each time. `GET /api/v1/orders` as a seller with no purchases returns an empty list.

## TC-010 — Notifications

1. Book the pickup (US-027). **Expect:** the buyer gets "Order update" / "Your order is awaiting pickup by the courier";
   tapping opens Order Details.
2. Simulate delivery failures until `RETURN_TO_SELLER` (US-032 path, or the dev simulation). **Expect:** chip "Return".
   Since US-032 the buyer's message is "Item returned to seller" / "Item returned to seller. Refund initiated"
   (`DELIVERY_RETURNING`), which replaces the plain "Your item is being returned to the seller" order update.
3. Let a Pay at Pickup order expire (US-022 no-show). **Expect:** only "Order cancelled…" (`ORDER_PICKUP_CANCELLED`),
   no second "Your order was cancelled".
4. Switch the app to Hindi. **Expect:** the Hindi texts.

Each message is sent once per order and status (`dedupe_key` `{order}:ORDER_STATUS_CHANGED:{state}`). `ORDER_PLACED`
now opens Order Details instead of the tracking.

## TC-011 — Live Refresh

1. Keep Order Details open; move the order on another device or through the dev simulation (including a self-pickup
   hand-over, which has no shipment).

**Expect:** the page reloads by itself; other orders' moves do not reload it.

## TC-012 — Two Items From One Seller

Buy two items of the same seller in one checkout. **Expect:** two orders in My Orders, each with its own details and
shipment (EC3).

## TC-013 — Coming Soon Buttons

**Download invoice**, **Report an issue**, **Get help**, **Rate seller** and **Contact support** show "This is coming
soon".

## TC-014 — Layout and Accessibility

At 320 px wide with 200 % text, in Hindi, both screens scroll without overflow. Buttons are at least 48 dp. With a
screen reader, each progress step reads as "{step}, Done / Current step / Not yet".

## TC-015 — Automated Tests

Run the two commands in the Settings table. **Expect:** all pass.

---

## Not Testable Yet

| What | Why | When |
|---|---|---|
| Seller rating, sales count, "Usually replies in 5 min" | No data until ratings (plan G5) | Sprint 8 |
| Call button | Calls are not offered from order details (plan G8) | When calls are enabled for orders |
| "Paid via UPI", Download invoice | The payment method is not stored; no invoice story yet (plan G9) | Sprint 10 (to confirm) |
| Report an issue, Get help, Contact support | Disputes and support (plan G10) | Sprint 8, Sprint 11 |
| My Orders filter chips, 2-year history window | Built by US-070: see the US-070 testing guide | Done |
| Real Shiprocket courier data | Needs the live account (Sprint 6 LLD G7, G19) | Production switch |

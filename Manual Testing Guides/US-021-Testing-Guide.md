# US-021 - Buyer Makes Payment (Escrow): QA Testing Guide

**Sprint 5 · Cart, Checkout & Payments**

Manual test cases for paying for cart items: the checkout summary, the single payment, one order and one escrow per item,
the notifications and the confirmation, and every failure path (failed payment, timeout, late payment, one item failing,
closing the app, duplicate attempts). Backend and mobile.

> **What ships:** `POST /api/v1/checkouts`, `GET /api/v1/checkouts/{id}`, `POST /api/v1/checkouts/{id}/payment` and
> `POST /api/v1/checkouts/{id}/cancel`; migration `V53` (`checkouts`, `checkout_lines`, the foreign key
> `fk_orders_checkout`, setting `CHECKOUT_PAYMENT_WINDOW_MINUTES` 15, fee settings `PLATFORM_FEE_PERCENT` 5 and
> `PLATFORM_FEE_MIN_AMOUNT` 10); order creation after payment (one order, one escrow, one shipment for a delivery line);
> the expiry and recovery jobs; the notifications `ORDER_PLACED`, `NEW_ORDER`, `PAYMENT_FAILED`, `CHECKOUT_EXPIRED`,
> `ORDER_LINE_REFUNDED` and `PAYMENT_REFUNDED`; the listing state `ORDER_CREATED`; in the app the checkout screen
> (`/checkout/new?items=...` then `/checkout/:id`), the order confirmation, the enabled "Proceed to checkout" button and
> the Buy Now hand-off into checkout.
> **Not in this story:** Pay at Pickup orders and the seller switch (built later by US-022, see `US-022-Testing-Guide.md`: a
> checkout now accepts Pay at Pickup lines and `ERROR_CHECKOUT_PICKUP_PAYMENT` no longer exists), the attempt limit, "Attempt n of 3" and the first-failure deadline extension (US-075),
> order details and timeline (US-023), order history (US-070), the fee preview, fee deduction and payout (US-025, US-024),
> transactions (US-071). The platform fee is the seller's cost: the buyer fee is always 0.
> Everything needs `CHECKOUT_ENABLED=true` (the dev and test profiles set it).

| Setting | Value |
|---|---|
| Backend base URL | `http://localhost:8080` |
| Flag | `CHECKOUT_ENABLED=true` (default true in the dev profile, false otherwise) |
| Admin settings | `CHECKOUT_PAYMENT_WINDOW_MINUTES` 15 (5 to 60), `PLATFORM_FEE_PERCENT` 5, `PLATFORM_FEE_MIN_AMOUNT` 10 |
| Payment gateway | The dummy gateway (`PAYMENT_PROVIDER=mock`); results are set with the dev endpoint `POST /api/v1/dev/payments/{paymentId}/simulate` with `{"outcome":"SUCCESS"|"FAILURE"|"INSUFFICIENT_FUNDS"}` |
| Error codes | 503 `ERROR_CHECKOUT_UNAVAILABLE`, `ERROR_GATEWAY_UNAVAILABLE`; 409 `ERROR_CHECKOUT_IN_PROGRESS` (details `checkoutId`), `ERROR_DELIVERY_NOT_CHOSEN`, `ERROR_SHIPPING_CHANGED` (details `shippingCost`), `ERROR_CHECKOUT_PICKUP_PAYMENT` (removed by US-022), `ERROR_PAYMENT_TIMEOUT`, `ERROR_CHECKOUT_ALREADY_PAID`, `ERROR_CHECKOUT_CLOSED`, the price codes (`ERROR_PRICE_CHANGED`, `ERROR_ITEM_UNAVAILABLE`, `ERROR_ITEM_RESERVED`, `ERROR_ACCEPTANCE_EXPIRED`, `ERROR_PRICE_NOT_ACCEPTED`, `ERROR_CART_EXPIRED`); 404 `ERROR_CHECKOUT_NOT_FOUND`, `ERROR_CART_ITEM_NOT_FOUND`; 400 terms not accepted |
| Known gaps | Hindi texts and the checkout terms wording need review; the insufficient-funds code of a live gateway is not known yet; only the dummy gateway exists |

---

## Prerequisites

1. Backend, PostgreSQL and Redis running with `CHECKOUT_ENABLED=true` and the dummy gateway. `SHIPPING_PROVIDER=stub`
   (flat ₹60, delivery by date) is the simplest; `mock` also works (couriers are listed on the Delivery screen).
2. Two sellers `$S1` and `$S2`, each with a published goods listing (`$L1` at ₹1,000 and `$L2` at ₹500, Buy Now on), and an
   Aadhaar-verified buyer `$BUYER` with a saved address. A second buyer `$OTHER`.
3. `$BUYER` holds both listings in the cart through Buy Now (or accepted offers) and has chosen **Delivery** for `$L1`
   and **Self-pickup, Pay Now** for `$L2` (see US-019 and US-020 guides). Keep one extra item for the single-item cases.
4. Handy variables:

```bash
B="localhost:8080/api/v1"
HB="Authorization: Bearer $BUYER"
HO="Authorization: Bearer $OTHER"
J="Content-Type: application/json"
REQ=$(uuidgen)
start() { curl -s -X POST $B/checkouts -H "$HB" -H "$J" -d "{\"itemIds\":[],\"termsAccepted\":true,\"clientRequestId\":\"${1:-$REQ}\"}"; }
CO=$(start | jq -r '.data.checkoutId')
pay() { curl -s -X POST $B/checkouts/$CO/payment -H "$HB"; }
sim() { curl -s -X POST $B/dev/payments/$PAY/simulate -H "$HB" -H "$J" -d "{\"outcome\":\"$1\"}"; }
```

---

## A. Migration and settings

| # | Steps | Expected |
|---|---|---|
| A1 | `SELECT version, success FROM flyway_schema_history WHERE version = '53';` | One successful row. |
| A2 | `\d checkouts`, `\d checkout_lines`, `\d orders` | The tables exist; `orders` has the constraint `fk_orders_checkout`. |
| A3 | `SELECT setting_key, setting_value FROM platform_settings WHERE setting_key IN ('CHECKOUT_PAYMENT_WINDOW_MINUTES','PLATFORM_FEE_PERCENT','PLATFORM_FEE_MIN_AMOUNT');` | 15, 5 and 10. |
| A4 | `INSERT INTO orders (...) ` with a `checkout_id` that does not exist (copy a row and change the id). | Refused by the foreign key. |
| A5 | Dev database that had sample orders before this version. | The migration succeeded; each old order has a settled checkout (no orphan). |

## B. Start a checkout (API) - AC1

| # | Steps | Expected |
|---|---|---|
| B1 | `start` with both lines chosen. | 200; `status` `CHECKOUT_STARTED`; `summary.lines` has 2 lines with title, seller name, price, `shippingCost` (60 for the delivery line, 0 for pickup), `deliveryMode`, `paymentOption` `PAY_NOW`; `itemsTotal` 1500, `shippingTotal` 60, `buyerFee` 0.00, `grandTotal` 1560; `deadlineAt` about 15 minutes after `serverTime`. |
| B2 | Repeat the same call (same `clientRequestId`). | 200; the same `checkoutId` (no second checkout). |
| B3 | Call with a different `clientRequestId` while the first is open. | 409 `ERROR_CHECKOUT_IN_PROGRESS`; `details.checkoutId` is the open one. |
| B4 | `termsAccepted: false`, or no `clientRequestId`. | 400. |
| B5 | A cart line with no delivery choice. | 409 `ERROR_DELIVERY_NOT_CHOSEN` "Choose how to receive each item". |
| B6 | A line with Pay at Pickup (US-020 choice). | **Before US-022:** 409 `ERROR_CHECKOUT_PICKUP_PAYMENT` "Choose Pay Now to continue". **Since US-022:** the line is accepted when the seller allows Pay at Pickup (see `US-022-Testing-Guide.md`). |
| B7 | The seller edits `$L2`'s price after it was added (the Buy Now price ends), then start. | 409 `ERROR_PRICE_CHANGED`; nothing created. |
| B8 | Another buyer holds the item (agreement belongs to `$OTHER`). | 409 `ERROR_ITEM_RESERVED`. |
| B9 | Agreement expired before start. | 409 `ERROR_ACCEPTANCE_EXPIRED`. |
| B10 | Change the stored quote (`UPDATE cart_items SET shipping_quote_valid_until = now() - interval '1 minute'`) and the flat rate in settings, then start. | 409 `ERROR_SHIPPING_CHANGED` with `details.shippingCost` (the new price); nothing created. |
| B11 | `CHECKOUT_ENABLED=false`, start. | 503 `ERROR_CHECKOUT_UNAVAILABLE`. |
| B12 | `GET /checkouts/{id}` as `$OTHER`. | 404 `ERROR_CHECKOUT_NOT_FOUND`. |
| B13 | Look at both agreements. | `valid_until` is moved to the checkout deadline plus 2 minutes (never shortened). |

## C. Pay and order creation (API) - AC2 to AC6

| # | Steps | Expected |
|---|---|---|
| C1 | `pay` (create the payment). | 200 `paymentId`, `orderId` (gateway), `amount` 1560.00, `currency` INR, `publicKey`, `expiresAt` not later than the checkout deadline. Checkout status `PAYMENT_PENDING`. Keep `PAY=<paymentId>`. |
| C2 | `pay` again. | The same payment (no second one while it is open). |
| C3 | `sim SUCCESS`, wait a few seconds, `GET /checkouts/$CO`. | `status` `PAID`; both lines `outcome` `ORDERED` with `orderId` and `orderNumber` (two different numbers). |
| C4 | `SELECT order_number, status, item_amount, shipping_amount, total_amount FROM orders WHERE checkout_id = '<CO>';` | Two orders, status `SHIPPING_MODE_SELECTED`, amounts 1000 + 60 and 500 + 0. |
| C5 | `SELECT count(*) FROM order_items WHERE order_id IN (<orders>);` | One row per order. |
| C6 | `SELECT order_id, amount, fee_amount, status FROM escrow_accounts WHERE order_id IN (<orders>);` | One account per order, `ESCROW_HELD`, amount 1060 and 500, fee = max(10, 5 %) of the **item** price (50 and 25) and a tax on it per the tax setting; the sum of `amount` equals the payment amount 1560. |
| C7 | `SELECT escrow_id, entry_type, amount FROM escrow_ledger WHERE escrow_id IN (<escrows>);` | One `DEPOSIT` per account for its amount. |
| C8 | `SELECT from_status, to_status, changed_at FROM order_status_history WHERE order_id = '<order>' ORDER BY changed_at;` | `SELLER_PRICE_ACCEPTED`, `ORDER_INITIATED`, `CHECKOUT_STARTED`, `PAYMENT_PENDING`, `PAYMENT_SUCCESS`, `ESCROW_HELD`, `SHIPPING_MODE_SELECTED`, strictly increasing times, no skipped state. |
| C9 | `SELECT order_id, status FROM shipments WHERE order_id IN (<orders>);` | The delivery order has a shipment `SHIPPING_REQUIRED` (courier from the cart line); the pickup order has `SHIPPING_NOT_REQUIRED`. |
| C10 | `SELECT status FROM price_agreements WHERE listing_id IN (<L1>,<L2>);` and `SELECT state FROM listings WHERE id IN (...)`. | Agreements `CONSUMED`; listings `ORDER_CREATED`; they no longer appear in search or can be bought again. |
| C11 | `GET /cart` as `$BUYER`. | Both lines are gone. |
| C12 | `GET /notifications` as `$BUYER` and as `$S1`, `$S2`. | Buyer: two `ORDER_PLACED` (one per order, order number in params). Each seller: one `NEW_ORDER` for **their own** item only ("{buyer} bought {item}"). |
| C13 | Seller `$S1` opens Incoming Orders (US-112). | The new delivery order is listed under **New**. |
| C14 | Repeat the success event (`sim SUCCESS` again, or the callback twice). | No new order, escrow or notification; counts unchanged. |
| C15 | `POST /checkouts/$CO/cancel` after payment. | 409 `ERROR_CHECKOUT_ALREADY_PAID`. |
| C16 | `POST /checkouts/$CO/payment` after payment. | 409 `ERROR_CHECKOUT_ALREADY_PAID`. |

## D. Failures and edge cases

| # | Steps | Expected |
|---|---|---|
| D1 | New checkout, `pay`, `sim FAILURE`. | Checkout `PAYMENT_FAILED`, `lastFailureReason` `ERROR_PAYMENT_FAILED`; cart lines intact; buyer gets `PAYMENT_FAILED` ("Your cart is still saved"); no order, no escrow. |
| D2 | `pay` again, `sim SUCCESS`. | A new payment; the checkout becomes `PAID`; orders created once. |
| D3 | `pay`, `sim INSUFFICIENT_FUNDS`. | `lastFailureReason` `ERROR_INSUFFICIENT_BALANCE`; the app says "Payment failed due to insufficient funds". |
| D4 | Start a checkout and wait past `deadlineAt` (or `UPDATE checkouts SET deadline_at = now() - interval '1 minute'`), wait for `CheckoutExpiryJob` (every minute). | `status` `EXPIRED`; open payment closed; buyer gets `CHECKOUT_EXPIRED` ("Payment timed out. Your cart is still saved"); cart lines intact. |
| D5 | On the expired checkout `pay`. | 409 `ERROR_PAYMENT_TIMEOUT`. A new `start` works. |
| D6 | Pay at the gateway after expiry (create the payment, expire the checkout in SQL, then `sim SUCCESS`). | No order is created; the whole amount is refunded (`payment_refunds` row, payment moves to refund review); buyer gets `PAYMENT_REFUNDED`; the checkout stays `EXPIRED`. |
| D7 | Make the gateway unavailable (`PAYMENT_PROVIDER` empty) and `pay`. | 503 `ERROR_GATEWAY_UNAVAILABLE` "Payment service temporarily unavailable"; the checkout stays open; paying works again when the gateway is back. |
| D8 | Make creating one order fail (for example `UPDATE listings SET state = 'REMOVED_BY_ADMIN'` for `$L2` after the checkout started), then `sim SUCCESS`. | The `$L1` order is created; the `$L2` line stays `PENDING`; checkout stays open for recovery. Restore the listing and wait one minute: `CheckoutRecoveryJob` creates the order; the checkout becomes `PAID`. |
| D9 | Leave D8's failure in place. | After 5 retries the line is `FAILED`, a partial refund of price + shipping is made, the line becomes `REFUNDED`, the buyer gets `ORDER_LINE_REFUNDED` ("We could not complete one of your items, refunded"), the checkout is `PARTIALLY_FULFILLED`. |
| D10 | Stop the backend after `sim SUCCESS` was accepted but before orders exist, restart. | The recovery job creates the orders; no order is created twice. |
| D11 | Two parallel `POST /checkouts` for the same buyer with different request ids. | One checkout is created; the other gets `ERROR_CHECKOUT_IN_PROGRESS`. |
| D12 | `POST /checkouts/{id}/cancel` while open. | 204; cart lines intact; the open payment is closed; a new checkout can start. |
| D13 | Update/delete an `order_status_history` or `escrow_ledger` row in SQL. | Refused by the insert-only trigger. |
| D14 | Payment amount rule: `SELECT amount FROM payments WHERE reference_type='CHECKOUT' AND reference_id = '<CO>';` | Equals `grand_total` and the sum of the escrow amounts. |

## E. The app

| # | Steps | Expected |
|---|---|---|
| E1 | Cart with two payable lines (one with no delivery choice). | "Proceed to checkout" is enabled once at least one line is ready; no "coming soon" caption. Since US-022 a Pay at Pickup line is ready too. |
| E2 | Tap it. | The review step lists the chosen lines with the terms checkbox; Continue is off until it is ticked. A line with no choice opens the Delivery screen. |
| E3 | Continue. | The summary shows item price(s), shipping, the total, **no** "Platform fee" row (buyer fee is 0), the 15-minute timer counting down, and **Pay**. |
| E4 | Pay (dummy sheet: success). | The payment screen hides in screenshots (screen protection), then the confirmation: one card per order with the order number, item, seller, amount and "Paid by escrow"; **Track order** opens the tracking screen. |
| E5 | Dummy sheet: fail. | "Payment unsuccessful. Please try again" with **Try again**; the cart still has the items; trying again and succeeding gives the confirmation once. |
| E6 | Dummy sheet: insufficient funds. | "Payment failed due to insufficient funds". |
| E7 | Close the app while the payment is pending, reopen and open the checkout/orders. | It shows the checkout or the orders (never a second payment of a paid checkout). |
| E8 | Let the timer reach 0. | "Payment timed out. Your cart is still saved" and back to the cart. |
| E9 | Start a second checkout from another phone/session. | "Checkout in progress": **Resume** opens it, **Cancel** cancels it. |
| E10 | Gateway down. | "Payment service temporarily unavailable" with a retry. |
| E11 | Buy Now on a listing. | After the reservation the item is added to the cart and the review step opens with that line selected (no "Checkout is coming soon"). With the flag off the old "not available" message shows. |
| E12 | Partially fulfilled checkout (D9). | The confirmation lists the ordered items and the refunded one. |
| E13 | Notifications screen. | `ORDER_PLACED`, `NEW_ORDER` (seller), `PAYMENT_FAILED`, `CHECKOUT_EXPIRED`, `PAYMENT_REFUNDED`, `ORDER_LINE_REFUNDED` appear under Orders with English and Hindi text. |
| E14 | My Listings (seller) after a sale. | The sold-through-checkout listing shows the badge "Order placed" under **All**. |
| E15 | Switch the language to Hindi; set text size to 200 %; 320 px wide screen. | All checkout screens are in Hindi, nothing overflows, controls have spoken labels. |

---

## Automated tests

```bash
# Backend (needs Docker for the integration tests; set the time zone for the Postgres container on IST machines)
set JAVA_TOOL_OPTIONS=-Dapi.version=1.44 -Duser.timezone=UTC
mvn -q -Dtest="Checkout*Test,OrderCreationServiceTest,OrderNotificationListenerTest,FeeCalculatorTest,OrderListingAdapterTest" test
mvn verify

# Mobile
flutter test test/features/checkout test/features/cart test/features/buy_now test/features/notifications
dart format lib test
flutter analyze
```

`CheckoutFlowIntegrationTest` covers the two-seller flow, failure then retry, insufficient funds, expiry and late payment,
recovery and refund of a line, parallel starts, cancel and ownership, the changed shipping cost and the foreign key.

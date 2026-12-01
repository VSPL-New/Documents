# US-022 - Self-Pickup Payment Options: QA Testing Guide

**Sprint 5 · Cart, Checkout & Payments**

Manual test cases for paying for a self-pickup item at pickup instead of through escrow: the seller's "Allow Pay at Pickup"
switch, the buyer's Pay Now / Pay at Pickup choice, a checkout of only Pay at Pickup lines (no payment), a mixed checkout,
the order without escrow or fee, the notifications, and the automatic cancel when nobody collects the item. Backend and
mobile.

> **What ships:** migration `V56__pay_at_pickup.sql` (`listings.pay_at_pickup_enabled`, `checkouts.pay_at_pickup_total`,
> the checkout line status `DROPPED`, setting `PAY_AT_PICKUP_HOLD_HOURS` 48); `POST /api/v1/checkouts/{id}/confirm`;
> `payAtPickup` in the delivery options; the new codes `ERROR_SELLER_DISABLED_PAY_AT_PICKUP`,
> `ERROR_CHECKOUT_NOTHING_TO_PAY` and `ERROR_CHECKOUT_PAYMENT_REQUIRED`; orders with `payment_option = PAY_AT_PICKUP`
> (no payment, no escrow, no fee); the job `PayAtPickupNoShowJob` (every 10 minutes); the notifications
> `ORDER_LINE_DROPPED` and `ORDER_PICKUP_CANCELLED` and the Pay at Pickup wording of `NEW_ORDER` and `ORDER_PLACED`; in the
> app the "Allow Pay at Pickup" switch on the listing form, the Pay at Pickup card only for allowed listings, "Confirm
> order", the "Pay now" / "Pay at pickup" totals and the "Pending Pickup Payment" status on the confirmation.
> **Not in this story:** the seller's Reject and its penalty rules (US-059), no-show, refusal and quality disputes
> (Sprint 8), the "Not protected by escrow" block of the order page (US-023), retries and the attempt limit (US-075).
> There is no pickup appointment or pickup hours; the seller is told the buyer will collect and pay at pickup.
> Everything needs `CHECKOUT_ENABLED=true` (the dev and test profiles set it).

| Setting | Value |
|---|---|
| Backend base URL | `http://localhost:8080` |
| Flag | `CHECKOUT_ENABLED=true` |
| Admin settings | `PAY_AT_PICKUP_HOLD_HOURS` 48 (1 to 168), `CHECKOUT_PAYMENT_WINDOW_MINUTES` 15 |
| Payment gateway | The dummy gateway (`PAYMENT_PROVIDER=mock`); results via `POST /api/v1/dev/payments/{paymentId}/simulate` |
| Job interval | `valuex.order.job.pickup-no-show-interval-ms` (default 600000, 10 minutes); lower it or run the test `PayAtPickupNoShowJob.runOnce()` to see the cancel at once |
| Error codes | 409 `ERROR_SELLER_DISABLED_PAY_AT_PICKUP` "Seller requires advance payment", `ERROR_CHECKOUT_NOTHING_TO_PAY` "Nothing to pay online. Confirm your order instead", `ERROR_CHECKOUT_PAYMENT_REQUIRED` "This checkout needs an online payment", `ERROR_PAYMENT_TIMEOUT`, `ERROR_CHECKOUT_CLOSED`; 404 `ERROR_CHECKOUT_NOT_FOUND`. The warning `WARNING_NO_PLATFORM_PROTECTION` "Pay at Pickup is not protected by escrow" is not an error |
| Known gaps | Hindi texts for the new messages need native review; no pickup appointment data exists; the buyer's price agreement is not restored after a no-show cancel |

---

## Prerequisites

1. Backend, PostgreSQL and Redis running as in the US-021 guide (dummy gateway, `SHIPPING_PROVIDER=stub`).
2. Seller `$S1` with a published goods listing `$L1` (₹1,000) that has a place to collect from (the place typed on the
   listing is enough) and Buy Now on. A second seller `$S2` with `$L2` (₹500). Aadhaar-verified buyer `$BUYER` with a saved
   address. `$OTHER` is another buyer.
3. `$BUYER` holds `$L1` and `$L2` in the cart (Buy Now or accepted offers, US-019).
4. Variables as in the US-021 guide; add:

```bash
choose() { curl -s -X PUT $B/cart/items/$1/delivery -H "$HB" -H "$J" -d "$2"; }
PICK_LATER='{"mode":"SELF_PICKUP","paymentOption":"PAY_AT_PICKUP","termsAccepted":true}'
PICK_NOW='{"mode":"SELF_PICKUP","paymentOption":"PAY_NOW","termsAccepted":true}'
confirm() { curl -s -X POST $B/checkouts/$CO/confirm -H "$HB"; }
```

---

## A. Migration and settings

| # | Steps | Expected |
|---|---|---|
| A1 | `SELECT version, success FROM flyway_schema_history WHERE version = '56';` | One successful row. |
| A2 | `SELECT pay_at_pickup_enabled, count(*) FROM listings GROUP BY 1;` | Every existing listing is `false`. |
| A3 | `\d checkouts` | Column `pay_at_pickup_total` (default 0); `grand_total >= 0` allowed; the check `grand_total + pay_at_pickup_total = items_total + shipping_total + buyer_fee_total`. |
| A4 | `SELECT setting_value FROM platform_settings WHERE setting_key = 'PAY_AT_PICKUP_HOLD_HOURS';` | `48`. |
| A5 | Insert a checkout line with status `DROPPED` (or update one). | Accepted. |

## B. The seller's switch (API) - "Pay at Pickup requires the seller to enable it"

| # | Steps | Expected |
|---|---|---|
| B1 | `GET` the listing as `$S1` (edit screen data). | `payAtPickupEnabled` is `false`. |
| B2 | `PUT` the details with `"payAtPickupEnabled": true` (other fields unchanged). | 200 with `payAtPickupEnabled: true`; the listing stays published (a minor edit, no review). |
| B3 | Look at the edit history of the listing. | One entry whose changed fields are `payAtPickupEnabled` (false to true). |
| B4 | `PUT` the details without the field (an older app). | The value is kept. |
| B5 | Switch it off again. | `payAtPickupEnabled: false`. |
| B6 | Real Estate listing: send `"payAtPickupEnabled": true`. | Stored as `false` (the form has no Buy Now). |

## C. The buyer's choice (API) - AC1 and the error scenarios

| # | Steps | Expected |
|---|---|---|
| C1 | `GET /cart/items/$I1/delivery-options` while the switch is **off**. | `selfPickup.available` true; `selfPickup.payAtPickup` is `{ available: false, reason: "ERROR_SELLER_DISABLED_PAY_AT_PICKUP" }`. |
| C2 | `choose $I1 "$PICK_LATER"` while off. | 409 `ERROR_SELLER_DISABLED_PAY_AT_PICKUP`, "Seller requires advance payment"; nothing stored (the cart line is unchanged). |
| C3 | `choose $I1 "$PICK_NOW"` while off. | 200; Pay Now always works. |
| C4 | Switch on (B2); options again. | `payAtPickup` is `{ available: true, warning: "WARNING_NO_PLATFORM_PROTECTION" }`. |
| C5 | `choose $I1 "$PICK_LATER"`. | 200; the line shows `delivery.mode` `SELF_PICKUP`, `paymentOption` `PAY_AT_PICKUP`, no cost, no address; `terms_version` `PICKUP_PAY_AT_PICKUP-1`. |
| C6 | Delivery mode with `paymentOption`. | A delivery line carries no payment option and is always paid now. |
| C7 | Switch the listing **off** after C5, then `GET /cart`. | The line is `ACCEPTED` but shows no delivery choice and `problem` `ERROR_SELLER_DISABLED_PAY_AT_PICKUP`. |
| C8 | With C7 in place, `start` a checkout. | 409 `ERROR_SELLER_DISABLED_PAY_AT_PICKUP`; no checkout created. |
| C9 | Buyer changes their mind: `choose $I1 "$PICK_NOW"`. | 200; the line is a normal Pay Now line again. |

## D. A checkout of only Pay at Pickup lines - AC3

Switch `$L1` on, `choose $I1 "$PICK_LATER"`, then `CO=$(start | jq -r .data.checkoutId)` for that item only.

| # | Steps | Expected |
|---|---|---|
| D1 | Look at the `start` answer. | `summary.grandTotal` 0, `summary.payAtPickupTotal` 1000, `itemsTotal` 1000, `shippingTotal` 0, line `paymentOption` `PAY_AT_PICKUP`, `payNow` false. |
| D2 | `pay` (create a payment). | 409 `ERROR_CHECKOUT_NOTHING_TO_PAY`; no payment row (`SELECT count(*) FROM payments WHERE reference_id = '<CO>'` is 0). |
| D3 | `confirm`. | 200; `status` `PAID`; the line `outcome` `ORDERED` with `orderId` and `orderNumber`. |
| D4 | `confirm` again. | 200, the same answer; no second order. |
| D5 | `SELECT payment_option, status FROM orders WHERE checkout_id = '<CO>';` | One order, `PAY_AT_PICKUP`, `SHIPPING_MODE_SELECTED`. |
| D6 | `SELECT to_status FROM order_status_history WHERE order_id = '<order>' ORDER BY changed_at;` | `SELLER_PRICE_ACCEPTED`, `ORDER_INITIATED`, `CHECKOUT_STARTED`, `SHIPPING_MODE_SELECTED` (no payment, no escrow state), strictly increasing times. |
| D7 | `SELECT count(*) FROM escrow_accounts WHERE order_id = '<order>';` and the ledger. | 0. No platform fee is stored anywhere for the order. |
| D8 | `SELECT payment_id, paid_at FROM checkouts WHERE id = '<CO>';` | No payment id; `paid_at` set (the checkout is committed). |
| D9 | `SELECT status FROM shipments WHERE order_id = '<order>';` | `SHIPPING_NOT_REQUIRED`. |
| D10 | Agreement, listing and cart. | Agreement `CONSUMED`; listing `ORDER_CREATED` (off sale); the cart line is gone. |
| D11 | Notifications of `$S1`. | One `NEW_ORDER`: "{buyer} will collect {item} and pay you at pickup" (param `paymentOption` `PAY_AT_PICKUP`). |
| D12 | Notifications of `$BUYER`. | One `ORDER_PLACED`: "Your order {number} is confirmed. Pay the seller when you collect it. Pay at Pickup is not protected by escrow". |
| D13 | `$S1` opens Incoming Orders. | The order is under **New** with the tag "Self Pickup by Buyer" and the actions View Pickup Details, Mark Handed Over and Reject. |
| D14 | `GET /orders/{id}/tracking` as `$BUYER`. | The buyer status is `PENDING_PICKUP_PAYMENT`. |
| D15 | `confirm` as `$OTHER`, or with an unknown id. | 404 `ERROR_CHECKOUT_NOT_FOUND`. |
| D16 | Cancel a started pickup-only checkout (`POST /checkouts/{id}/cancel`) instead of confirming. | 204; the cart line is intact. |
| D17 | Start a pickup-only checkout, let the deadline pass (`UPDATE checkouts SET deadline_at = now() - interval '1 minute'`), then `confirm`. | 409 `ERROR_PAYMENT_TIMEOUT`; after the expiry job the checkout is `EXPIRED`; no order. |
| D18 | `confirm` on a cancelled or expired checkout. | 409 `ERROR_CHECKOUT_CLOSED` / `ERROR_PAYMENT_TIMEOUT`. |

## E. A mixed checkout (Pay Now + Pay at Pickup)

`$L1` delivery (Pay Now, ₹1,000 + ₹60), `$L2` Pay at Pickup (₹500, switch on for `$S2`), start both.

| # | Steps | Expected |
|---|---|---|
| E1 | The `start` answer. | `grandTotal` 1060 (charged online), `payAtPickupTotal` 500, `itemsTotal` 1500. |
| E2 | `confirm` before paying. | 409 `ERROR_CHECKOUT_PAYMENT_REQUIRED`; no order. |
| E3 | `pay`: the payment amount. | 1060.00 (the Pay Now line only). |
| E4 | `sim SUCCESS`, then `GET /checkouts/$CO`. | `PAID`; both lines `ORDERED`. |
| E5 | `SELECT payment_option, count(*) FROM orders WHERE checkout_id = '<CO>' GROUP BY 1;` and the escrow accounts. | One `PAY_NOW` order with an escrow account (amount 1060), one `PAY_AT_PICKUP` order with none; the payment amount equals the escrow amount. |
| E6 | `sim FAILURE` instead of success. | The checkout waits for another try; **no** order for either line; both cart lines intact; the pickup listing still `PUBLISHED`. |
| E7 | Expire the checkout, then let the payment arrive late (US-021 D6). | The whole ₹1,060 is refunded; **no** pickup order is created. |

## F. A pickup line that cannot be ordered

| # | Steps | Expected |
|---|---|---|
| F1 | Confirm a pickup-only checkout after making the order fail (for example set the listing `REMOVED_BY_ADMIN` between `start` and `confirm`). | The line stays `PENDING` and is retried by the recovery job each minute. |
| F2 | After 5 failed tries. | The line becomes `DROPPED` (no refund row is created), the checkout `PARTIALLY_FULFILLED`, and the buyer gets `ORDER_LINE_DROPPED` "We could not place your order for {item}. It is still in your cart". |
| F3 | The cart. | The line is still there. |

## G. No-show: nobody collects the item

| # | Steps | Expected |
|---|---|---|
| G1 | Run the job right after D3 (or wait 10 minutes). | Nothing happens (the order is younger than 48 hours). |
| G2 | `UPDATE orders SET created_at = now() - interval '49 hours' WHERE id = '<order>';` and wait for the job (or lower the interval). | The order is `CANCELLED` (history action `CANCEL_PICKUP_NO_SHOW`, actor `SYSTEM`); the listing is `PUBLISHED` again and shows in search; nothing is refunded (nothing was paid). |
| G3 | Notifications. | Buyer and seller each get one `ORDER_PICKUP_CANCELLED` ("Order {number} was cancelled because the item was not collected in time"); the seller does **not** get "Your listing is published". |
| G4 | Run the job again. | Nothing more happens. |
| G5 | The buyer tries to buy the item again. | They need a new price agreement (the old one was used up); Buy Now works if the seller allows it. |
| G6 | Set `PAY_AT_PICKUP_HOLD_HOURS` to 24 and age an order by 25 hours. | It is cancelled. |
| G7 | The seller marks the order handed over (`POST /api/v1/seller/orders/{id}/mark-handed-over`), then age it by 49 hours and run the job. | The order is **not** cancelled; it stays in the buyer-confirmation flow. |
| G8 | An escrow (Pay Now) self-pickup order older than 48 hours. | Never cancelled by this job. |

## H. The app

| # | Steps | Expected |
|---|---|---|
| H1 | Seller: edit a goods listing. | Under "Allow Buy Now" there is "Allow Pay at Pickup" (off by default) with the hint that it is not protected by escrow; turning it on and saving keeps the listing published. A Real Estate listing has no such switch. |
| H2 | Buyer: Delivery screen, Self-pickup, for a listing that did **not** allow it. | Only **Pay Now**; Pay at Pickup is not shown. |
| H3 | The same for an allowing listing. | **Pay Now** and **Pay at Pickup**; choosing Pay at Pickup shows the red notice "Pay at Pickup is not protected by escrow" and the terms about paying the seller directly. |
| H4 | Save a Pay at Pickup choice. | The cart line reads "Self-pickup, pay at pickup"; "Proceed to checkout" is enabled; there is no "checkout needs Pay Now" note any more. |
| H5 | The seller switches it off, buyer opens the cart. | The line shows "Seller requires advance payment" and "Choose delivery"; checkout is disabled until the buyer chooses again. |
| H6 | Checkout review with a Pay at Pickup line only. | The warning banner, the totals "Pay now ₹0"-style split ("Pay at pickup ₹1,000"), the terms "I will pay the seller directly ... not protected by escrow", and the button "Continue to confirm". |
| H7 | Continue. | The summary with the timer, the line note "Pay ₹1,000 to the seller at pickup", the banner and the button **Confirm order** (no gateway sheet, no screenshot protection needed). |
| H8 | Confirm order. | The confirmation: the order number, "Pending Pickup Payment" and "Pay the seller when you collect it. Not protected by escrow."; Track order opens tracking (status "Pay at pickup"). |
| H9 | A mixed review. | The terms text mentions both escrow and Pay at Pickup items; the button is "Continue to payment" then **Pay ₹1,060** (only the online part); after payment the confirmation shows "Paid by escrow" for one order and "Pending Pickup Payment" for the other. |
| H10 | A dropped line (F2). | The confirmation lists it under "Not ordered" with "Nothing was charged and the item is still in your cart." |
| H11 | Notifications screen. | Pay at Pickup wording for the seller and buyer, "Order not placed" and "Order cancelled" entries under the Orders tab, in English and Hindi. |
| H12 | Switch the app to Hindi and repeat H2 to H8. | Every new text is in Hindi (the wording needs native review); nothing is cut off at 200 % text size; each control is at least 48 dp and read out by a screen reader. |

## I. Regression

| # | Steps | Expected |
|---|---|---|
| I1 | The US-021 flow (delivery + Pay Now pickup, one payment, two orders, two escrows). | Unchanged: escrow accounts, ledger, fee, shipments and notifications as before. |
| I2 | A Pay Now self-pickup order. | Still has an escrow account and a fee; the seller's hand-over completes it as before. |
| I3 | Edit history of an unrelated listing edit. | No `payAtPickupEnabled` entry when it did not change. |
| I4 | A release of the item after a no-show. | Saved-listing and search screens show it available again; negotiations of the old agreement stay ended. |

---

## Automated tests

```bash
# backend (needs Docker for the Testcontainers tests; on Windows add -Duser.timezone=UTC to JAVA_TOOL_OPTIONS)
cd valuex-backend
mvn test -Dtest="CheckoutFlowIntegrationTest,CartDeliveryIntegrationTest,CheckoutConfirmServiceTest,CheckoutSettlementServiceTest,CheckoutLinePlannerTest,DeliveryChoiceServiceTest,DeliveryOptionsServiceTest,CartItemViewAssemblerTest,CheckoutRefundAndHandlerTest,CheckoutPaymentServiceTest,CheckoutOrderCreationTest,CheckoutControllerTest,CheckoutStateMachineTest,OrderCreationServiceTest,OrderHistoryReplayTest,OrderStateMachineTest,PayAtPickupNoShowServiceTest,PayAtPickupNoShowJobTest,ListingStateMachineTest,OrderListingAdapterTest,CartListingAdapterTest,ListingDetailsServiceTest,ListingEditServiceTest,OrderNotificationListenerTest,PushPolicyTest,PushCopyTest,CheckoutSettingTest"

# mobile
cd valuex-mobile
flutter test test/features/cart test/features/checkout test/features/notifications test/features/listing/buy_now_switch_test.dart test/features/listing/item_details_test.dart
```

The accessibility tests that check text contrast (for example the sign-in screen) already fail in this environment on a
clean `main`; they are not caused by this story.

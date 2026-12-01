# US-031 — Delivery Confirmation via In-App Button: QA Testing Guide

**Sprint 6 · Shipping & Delivery**

Manual checks of how an order is completed:
- the buyer's one-time confirmation on **Confirm Delivery**;
- the automatic confirmation when the buyer's 7-day window ends;
- the reminder 48 hours before it ends;
- the messages that tell each party.

> **What this story ships:**
> - **API** (buyer only):
>   ```http
>   POST /api/v1/orders/{orderId}/confirm-receipt
>   Idempotency-Key: <uuid>
>   { "confirmed": true }
>   ```
>   - It completes the order from `BUYER_PROOF_PENDING`, from `BUYER_CONFIRMATION_PENDING`, or from a self-pickup
>     order the seller has not marked handed over yet.
>   - It answers with the receipt view, whose `actions` are now `["RATE_SELLER"]`.
>   - The same key again gets the same answer; any other request after completion gets `ERROR_ALREADY_CONFIRMED`.
> - **On completion:**
>   - `orders.completed_at` and `confirmed_by` (`BUYER` or `SYSTEM`) are set;
>   - the buyer's photos are frozen (`submitted_at`);
>   - both parties' proof photos are kept until completion plus 2 years (`media_assets.retention_until`);
>   - `OrderCompletedEvent` is published.
> - **Job:** every 15 minutes it auto-confirms orders whose `confirm_by` has passed, and sends one reminder 48 hours
>   before. Orders whose escrow is on admin hold are left alone.
> - **Messages:**
>   - `ORDER_CONFIRMED` to the seller;
>   - `ORDER_AUTO_CONFIRMED` to both parties;
>   - `RECEIPT_CONFIRM_REMINDER` to the buyer.
> - **App:**
>   - the two-step confirmation dialog;
>   - the thank-you view with a **Rate the seller** card (coming soon);
>   - the texts for the three messages, in English and Hindi.
>
> **Migration:** `V55__delivery_confirmation.sql`. V54 is US-021's checkouts migration, renamed from V53 by the fix in
> valuex-backend PR #110. A database that already applied the old `V53__checkouts` needs `flyway repair` or a reset.
>
> **Not real yet:** the seller is not actually paid. "Confirm & Release Payment" and "Payment auto-released due to no
> response" are the story texts (plan G6), but the release is US-024, so the escrow stays `ESCROW_HELD`. See **Not
> Testable Yet** before filing anything as a bug.
>
> Design: `Documents/LLD/Sprint-6-Shipping-Delivery-LLD.md` Part J (J.7 for what was built) and
> `US-Implementation-Plans/US-031-Implementation-Plan.md`.

| Setting | Value |
|---|---|
| Backend | Branch `feature/US-031-delivery-confirmation`; `SHIPPING_PROVIDER=mock` (dev profile default) |
| App | Branch `feature/US-031-delivery-confirmation`. With `SELLER_ORDERS=mock`, Confirm Delivery shows a sample order that can be confirmed without a backend |
| Settings (`platform_settings`) | `BUYER_CONFIRM_DAYS` 7, `SELF_PICKUP_CONFIRM_DAYS` 7 |
| Job | `valuex.order.job.auto-confirm-interval-ms` 900000 (15 minutes, first run 15 minutes after start-up), `valuex.order.job.batch-size` 100 |
| Automated tests (backend) | `mvn test "-Dtest=OrderConfirmationServiceTest,OrderAutoConfirmServiceTest,OrderAutoConfirmJobTest,EscrowHoldAdapterTest,OrderConfirmationNotificationListenerTest,TrackingNotificationListenerTest,ReceiptControllerTest,ReceiptServiceTest,OrderEvidenceAdapterTest,PushPolicyTest,PushCopyTest"`; with Docker also `DeliveryConfirmationIntegrationTest` |
| Automated tests (app) | `flutter test test/features/order/receipt_screen_test.dart test/features/order/receipt_controller_test.dart test/features/order/receipt_repository_test.dart test/features/notifications/confirmation_notifications_test.dart --dart-define=SKIP_PIXEL_CONTRAST=true` |

## Test Scenarios Overview

| ID | Scenario | Key check |
|---|---|---|
| TC-001 | Confirm after adding photos | Two-step dialog; order `COMPLETED`, `confirmed_by` `BUYER`; photos frozen; thank-you view; seller told once |
| TC-002 | Confirm without photos | Works at 0/3; history notes `no photos` |
| TC-003 | Cancel or go back in the dialog | Nothing changes |
| TC-004 | Confirm twice | Same key → same answer; another key or a second device → "Item already confirmed" |
| TC-005 | Self-pickup confirmed before the seller's hand-over | Four history rows by the buyer; no "Your item is delivered" message |
| TC-006 | Pay at Pickup order | "Confirm Item Received"; dialog says the order will be completed; "Thanks! The order is complete" |
| TC-007 | Admin hold on the payment | 409 "Cannot release payment during active dispute"; not auto-confirmed |
| TC-008 | Refusals | Before delivery 409; another user 404; `confirmed: false` 400; key over 64 characters 400 |
| TC-009 | Auto-confirmation after the window | Job completes it as `SYSTEM`, note `auto`; both told |
| TC-010 | Reminder 48 hours before | Once only, with the hours left |
| TC-011 | Buyer and job at the same moment | One completion, one message |
| TC-012 | After completion | Read-only screen; "Delivery confirmed"; Rate the seller says coming soon; photos cannot change |
| TC-013 | Photo retention | `retention_until` = completion + 2 years on both parties' photos |
| TC-014 | Notifications | English and Hindi, Orders tab, the right screen opens |
| TC-015 | Layout and accessibility | 320 px wide, 200 % text, Hindi; 48 dp buttons |
| TC-016 | Automated tests | All pass |

---

## Setup — An Order Waiting for the Buyer

Follow the US-030 guide, "Setup — A Delivered Delivery Order". The order is then `BUYER_PROOF_PENDING` with
`confirm_by` 7 days out. For a self-pickup order, use the US-030 guide's TC-002 up to (not including) the seller's
**Mark as handed over**.

**Confirming through the API** (as the buyer):

```http
POST /api/v1/orders/{orderId}/confirm-receipt
Idempotency-Key: 7b1d3c2e-0000-4000-8000-000000000001
Content-Type: application/json

{ "confirmed": true }
```

**Checking the result:**

```sql
SELECT status, confirm_by, completed_at, confirmed_by, confirm_idempotency_key, confirm_reminded_at
FROM orders WHERE id = '<order>';
SELECT action, actor_type, note, changed_at FROM order_status_history WHERE order_id = '<order>' ORDER BY changed_at;
SELECT party, kind, media_id, submitted_at FROM order_proofs WHERE order_id = '<order>';
SELECT id, media_purpose, retention_until FROM media_assets
WHERE id IN (SELECT media_id FROM order_proofs WHERE order_id = '<order>');
SELECT user_id, event_type, title, body, params, deep_link FROM notifications
WHERE dedupe_key LIKE '<order>:%' ORDER BY created_at;
```

**Making the job run now:** the job first runs 15 minutes after start-up. To test it sooner, start the backend with
`VALUEX_ORDER_JOB_AUTO_CONFIRM_INTERVAL_MS=60000`. Then move the deadline:

```sql
-- due for auto-confirmation
UPDATE orders SET confirm_by = now() - interval '1 minute' WHERE id = '<order>';
-- due for the reminder (ends within 48 hours)
UPDATE orders SET confirm_by = now() + interval '24 hours', confirm_reminded_at = NULL WHERE id = '<order>';
```

---

## TC-001 — Confirm After Adding Photos

1. As the buyer, open **Confirm Delivery** and add one package photo (US-030 guide TC-004).
2. Tap **Confirm & Release Payment**.
3. Read the first step, then tap **Yes, continue**.
4. Read the second step, then tap **Confirm**.

**Expect:**
- **Step 1:** "Confirm item received in good condition?" with **Cancel** and **Yes, continue**.
- **Step 2:** "This can't be undone", "Once confirmed, you cannot dispute quality" and "The payment will be released
  from escrow to the seller and the order will be completed." with **Back** and **Confirm**. While sending, Confirm
  shows a spinner and cannot be tapped again.
- **Screen:** the dialog closes. The green card says "Thanks! The seller will be paid", with **Rate the seller**
  below it. There is no confirm button and no amber card.
- **Database:**
  - `status` `COMPLETED`, `completed_at` now, `confirmed_by` `BUYER`, and `confirm_idempotency_key` the app's key;
  - history ends with `UPLOAD_BUYER_PROOF` (from the photo) and `CONFIRM`, both by `BUYER`;
  - the photo's `submitted_at` is set.
- **Seller:** one `ORDER_CONFIRMED` message, "Item received / Ananya Sharma confirmed receipt of VX-…". It opens
  Incoming Orders.
- **Buyer:** no message.

## TC-002 — Confirm Without Photos

1. On a new delivered order with no photos, confirm through the dialog.

**Expect:** it works at 0/3. The history has `UPLOAD_BUYER_PROOF` with note `no photos`, then `CONFIRM`.

## TC-003 — Cancel or Go Back in the Dialog

1. Open the dialog and tap **Cancel**.
2. Open it again, tap **Yes, continue**, tap **Back**, then **Cancel**.

**Expect:**
- **Back** returns to step 1, and **Cancel** closes the dialog.
- Tapping outside the dialog does not close it.
- The order is unchanged and no request was sent.

## TC-004 — Confirm Twice

1. Confirm through the API with key `K1`.
2. Send the same request again with `K1`.
3. Send it with `K2`, and once with no key.
4. In the app on a second device, which still shows the open screen, confirm.

**Expect:**
- **Step 2:** `200` with the same body, and nothing new in the history or the notifications.
- **Step 3:** `409 ERROR_ALREADY_CONFIRMED` "Item already confirmed".
- **Step 4:** the app says "Item already confirmed" and reloads into the completed view ("Delivery confirmed").

## TC-005 — Self-Pickup Confirmed Before the Seller's Hand-Over

1. On a self-pickup order in `SHIPPING_MODE_SELECTED`, confirm as the buyer through the API (the app reaches Confirm
   Delivery only after the hand-over).

**Expect:**
- The history has `HANDED_OVER`, `REQUEST_BUYER_PROOF`, `UPLOAD_BUYER_PROOF` (`no photos`) and `CONFIRM`, all by
  `BUYER`, and the status is `COMPLETED`.
- The buyer gets no "Your item is delivered" message. The seller gets `ORDER_CONFIRMED`.
- The seller's **Mark as handed over** afterwards answers `409 ERROR_ORDER_ACTION_NOT_ALLOWED`.

## TC-006 — Pay at Pickup Order

1. On a delivered Pay at Pickup order, confirm in the app.

**Expect:**
- The button says **Confirm Item Received**.
- Step 2 says "The order will be completed." with no payment line.
- The screen then says "Thanks! The order is complete".

## TC-007 — Admin Hold on the Payment

1. Put the order's escrow on hold:
   `UPDATE escrow_accounts SET status = 'ADMIN_HOLD' WHERE order_id = '<order>'`.
2. Confirm in the app.
3. Make the order due (Setup) and let the job run.

**Expect:**
- **Step 2:** `409 ERROR_DISPUTE_PENDING`. The app says "Cannot release payment during active dispute" and stays
  open.
- **Step 3:** the order stays `BUYER_…_PENDING`, with no reminder and no auto-confirmation.

## TC-008 — Refusals

| Request | Expect |
|---|---|
| Confirm an order still in transit | `409 ERROR_ORDER_ACTION_NOT_ALLOWED` |
| Confirm as the seller or another user | `404 ERROR_ORDER_NOT_FOUND` |
| Body `{ "confirmed": false }` or no body | `400` |
| `Idempotency-Key` of 65 characters, or blank | `400 ERROR_VALIDATION` |

The order is unchanged after each.

## TC-009 — Auto-Confirmation After the Window

1. Make an order due (Setup) and wait for the next job run.

**Expect:**
- `status` `COMPLETED`, `confirmed_by` `SYSTEM`.
- The history has `UPLOAD_BUYER_PROOF` with note `auto, no photos` (when no photos were added), then `CONFIRM` with
  note `auto`, both by `SYSTEM`.
- The buyer and the seller each get one `ORDER_AUTO_CONFIRMED`, "Order completed / Payment auto-released due to no
  response". The buyer's opens Confirm Delivery and the seller's opens Incoming Orders.
- The buyer's open screen shows "Delivery confirmed" after a reload.

## TC-010 — Reminder 48 Hours Before

1. Set `confirm_by` 24 hours ahead (Setup) and wait for two job runs.

**Expect:**
- The buyer gets one `RECEIPT_CONFIRM_REMINDER`, "Confirm your item / 24 hours left to confirm or report a problem".
  It opens Confirm Delivery.
- `confirm_reminded_at` is set, and the second run sends nothing.

## TC-011 — Buyer and Job at the Same Moment

1. Make an order due and confirm in the app just as the job runs (or fire the API request while the job runs, with a
   1-minute interval).

**Expect:**
- **Database:** one `CONFIRM` row.
- **Who won:** `confirmed_by` is either `BUYER` (the app shows the thank-you) or `SYSTEM` (the app says "Item already
  confirmed").
- **Seller:** exactly one completion message, `ORDER_CONFIRMED` or `ORDER_AUTO_CONFIRMED`.

## TC-012 — After Completion

1. Reopen Confirm Delivery on a completed order.
2. Tap **Rate the seller**.
3. Try to add or remove a photo through the API.

**Expect:**
- **Screen:** "Delivery confirmed", the photos without ×, and the **Rate the seller** card. Its button says coming
  soon (ratings are Sprint 8).
- **`GET /receipt`:** answers `actions: ["RATE_SELLER"]`.
- **Photo changes:** `409`.
- **Database:** deleting a submitted photo row is refused by the trigger.
- **Track order:** no longer shows Confirm Delivery.

## TC-013 — Photo Retention

1. After TC-001 (with a packed delivery order, so the seller's packing photos exist), run the `media_assets` query.

**Expect:** both the buyer's and the seller's photos have `retention_until` = `completed_at` plus 2 years.

## TC-014 — Notifications

1. Switch the app to Hindi and open the Notifications screen as the seller and as the buyer.

**Expect:**
- The three messages show in Hindi (for example "सामान मिल गया / Ananya Sharma ने VX-… मिलने की पुष्टि की").
- They are under the Orders tab and open the screens listed in TC-001, TC-009 and TC-010.
- Push titles come from `PushCopy` in both languages.

## TC-015 — Layout and Accessibility

1. On a 320 px-wide screen with text at 200 % and the app in Hindi, open the dialog and both steps, then the
   completed view.
2. Repeat with TalkBack or VoiceOver.

**Expect:**
- Nothing is cut off, and every button is at least 48 dp.
- The dialog titles are read as headings, and the spinner is read as "Confirming".
- The thank-you line is announced when it appears.

## TC-016 — Automated Tests

Run the two commands in the Settings table. **Expect:** all pass.

---

## Not Testable Yet

| What | Why | When |
|---|---|---|
| The seller actually being paid (escrow `RELEASED_TO_SELLER`, payout within 24 hours) | `EscrowReleaseService` listens to `OrderCompletedEvent` but is not built; escrow stays `ESCROW_HELD` though the texts say "released" (plan G6) | US-024, US-085 |
| Rating the seller, and the seller rating the buyer | Ratings are Sprint 8; the card says coming soon | US-036, US-037 |
| Refusing a quality dispute after confirmation | Disputes are Sprint 8; Report a problem is gone after completion | Sprint 8 |
| A `DISPUTE_RAISED` order refusing confirmation | Nothing reaches that state before Sprint 8; covered by a unit test | Sprint 8 |
| ~~The seller seeing the buyer's frozen photos~~ | **Built by US-023** (Order Details, "Buyer's photos on receipt") | Done |
| ~~Confirming from order details or the order list~~ | **Built by US-023** (Confirm Delivery on Order Details and My Orders) | Done |
| Damage noticed after confirming | A support case | Sprint 11 |

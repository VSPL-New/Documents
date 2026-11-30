# US-021: Buyer Makes Payment (Escrow) — Implementation Plan

## 1. Header

| Field | Value |
|---|---|
| Story ID | US-021 |
| Title | Buyer Makes Payment (Escrow) |
| Sprint | Sprint 5 — Cart, Checkout & Payments |
| Story Points | 13 |
| Repos | `valuex-backend` and `valuex-mobile` (`valuex-ai`, `valuex-web`, `valuex-infra` not involved) |
| Dependency | US-091 (built 2026-11-30, merged). Also built and reused: US-019 cart, US-020 delivery choice, US-090 orders, US-117 payments, US-018 price guard, US-092 and US-122 shipments |
| Branches | `feature/US-021-buyer-payment-escrow` in both repos, cut from an up-to-date `main` (backend worktree `wt/US-021-backend`, as US-090 and US-091 did) |
| Migration | `V53__checkouts.sql` (highest on `main` is `V52__shipment_tracking.sql`; re-check on `origin/*` when the branch is cut) |

**Scope in one line:** the buyer starts a checkout from cart lines, sees the summary, pays once through the gateway, and on success the server creates **one order and one escrow per item**, notifies each seller and the buyer, and removes the paid lines from the cart. The feature flag `valuex.checkout.enabled` is turned on.

**Out of scope (owner in brackets):** Pay at Pickup and the seller switch (US-022) · the retry counter, 3-attempt limit and deadline extension (US-075) · order detail, timeline and buyer status screens (US-023) · order list (US-070) · the fee preview endpoint, GST on the fee and the fee deduction at release (US-025, US-024) · transaction history (US-071) · payout methods (US-072) · release of escrow (US-024) · the real escrow provider (no story, LLD G9a).

## 2. Story Recap

**As a** buyer **I want to** pay securely via escrow **so that** my money is protected until I receive the item.

**Acceptance Criteria** (`Documents/user-stories.md`, US-021):
1. Given items in the cart with chosen delivery options, when I proceed to checkout, I see an order summary: item price(s), shipping cost (if delivery), platform fees, total amount.
2. When I confirm and pay, the payment is processed through the payment gateway.
3. When payment succeeds, funds are held in escrow, **separate per item**.
4. **One order is created per item**, each with its own order number.
5. Each seller is notified to ship their own items.
6. I receive an order confirmation.

**Edge cases:** payment gateway timeout · payment fails after deduction · payment succeeds but creating the order for one item fails (the consolidated payment covers several orders) · user closes the app during payment · duplicate payment attempt.

**Validation rules:** the payment amount equals the total of all item orders in the checkout · escrow is per item, never combined, and each item is paid out only to its seller · every order covers exactly one item · payment confirmation is required before an order is created · the buyer must pay within 15 minutes · failed payments auto-cancel the order.

**Error scenarios:** `ERROR_PAYMENT_FAILED` "Payment unsuccessful. Please try again" · `ERROR_PAYMENT_TIMEOUT` "Payment timed out. Your cart is still saved" · `ERROR_GATEWAY_UNAVAILABLE` "Payment service temporarily unavailable" · `ERROR_INSUFFICIENT_BALANCE` "Payment failed due to insufficient funds".

## 3. Design Reference

Primary: [Sprint-5 LLD, Part E](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#part-e---us-021-buyer-makes-payment-escrow) (E.1 to E.7). Also used: 0.2 module ownership, 0.3 money flow, 0.4 settings, 0.5 error codes, 0.6 events and notifications, 0.7 D2 to D5, D7, D10; [Part C](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#part-c---us-090-lifecycle-state-order) (state replay, C.3 and the as-built hand-off "check each replayed step"); [Part D.5](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#d5-as-built-2026-11-30-us-091) (`EscrowService.create` behaviour); [Part J](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#part-j---us-025-platform-fee-deduction) (`FeeCalculator`); [Part N](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#part-n---end-to-end-flow-nfr-testing-decisions-and-open-items) (flow, NFR, tests, G-list); [Sprint 6 LLD B.5 and C.14](../LLD/Sprint-6-Shipping-Delivery-LLD.md#b5-creating-the-shipment-s1) (`ShipmentCreationPort` hand-off).

**Key decisions already made (LLD):**
- **No order exists before payment (D2).** The pre-payment record is a `checkout` with `checkout_lines`; orders are inserted after `PaymentSucceededEvent`.
- **One payment, many orders:** `payments.reference_type = 'CHECKOUT'`, `reference_id = checkouts.id`, `amount = checkouts.grand_total`. Σ line price + Σ shipping = payment amount = Σ escrow amounts, checked in code and by a test.
- **Server decides every amount.** The app sends item ids, `termsAccepted` and `clientRequestId` only.
- **Per-line transaction:** `CheckoutPaymentListener` (AFTER_COMMIT) calls `OrderCreationService.createForLine` per line in `REQUIRES_NEW` (existing `RequiresNewTransaction`), idempotent on `checkout_lines.order_id`. A failing line does not roll back the others; `CheckoutRecoveryJob` retries it and finally refunds that line (D5).
- **Locks:** listing advisory lock first, then agreement row (`CheckoutPriceGuard.requireValid` does this), then order rows; lines processed in `listing_id` order.
- **Buyer fee is 0 (D7, G4 confirmed):** the summary carries `buyerFee: "0.00"`.
- **Escrow is `internal` (D.2a):** `EscrowService.create` writes the `DEPOSIT` and lands in `ESCROW_HELD`.

**What already exists in the code (checked on `main` 2026-11-30):**
- Reuse as is: `PaymentService.createOrReuse`, `PaymentRefundService`, `PaymentSucceededEvent` (`late`), `PaymentFailedEvent`; `CheckoutPriceGuard.requireValid/markConsumed`; `EscrowService.create`; `OrderTransitionService.move`, `OrderNumberGenerator`, `Order`/`OrderItem` builders; `ShipmentCreationPort.createFor`; `RequiresNewTransaction`; `NotificationDispatcher`; `CartRepository`, `CartLine.Delivery`; `CheckoutSetting` registry and `PlatformSettingsService.checkout()`; mobile `PaymentFlow`, `PaymentCheckout` (mock sheet), `ReservationTimer`, `DeliveryScreen`, `ScreenProtectionService`.
- **Does not exist yet:** `checkouts`/`checkout_lines`, `CheckoutService`, `OrderCreationService`, `PriceAgreementService.extendForCheckout` (the `CheckoutPriceGuard` port has no such method), `FeeCalculator`, `ORDER_PLACED`/`NEW_ORDER`/`PAYMENT_FAILED` notification copy, the `CHECKOUT_PAYMENT_WINDOW_MINUTES` setting, any checkout screen.
- **Known side effects of the planned FK `fk_orders_checkout`:** `DevOrderSimulationService` and 8 existing test classes insert orders with a random `checkout_id` (see step 1.3).

## 4. Implementation Steps

### 0. Workflow (CLAUDE.md §5)
- [ ] `git fetch`; create the backend and mobile branches from an up-to-date `main` and rebase on `main`. Re-check the highest migration number on `main` and every open `origin/*` branch.
- [ ] Read `Documents/CODING_STANDARDS.md` again before coding; keep classes small and modular (separate services for start, payment, order creation, recovery).

### 1. Database — `valuex-backend`
- [ ] 1.1 `V53__checkouts.sql`: `checkouts` and `checkout_lines` as in LLD E.2 (including `uq_checkouts_request`, `uq_checkouts_open_buyer`, `uq_checkout_line`, `idx_checkout_lines_order`), with CHECK constraints for the status sets, `grand_total = items_total + shipping_total + buyer_fee_total` for the PAY_NOW lines, and money `> 0` / `>= 0`. Ids use `gen_random_uuid()` like the other migrations.
- [ ] 1.2 **Columns the LLD does not list but order creation needs** (recorded as a deviation in the as-built section): on `checkout_lines` add `shipping_eta DATE`, `shipping_courier_id`, `shipping_courier_name`, `title`, `image_url`, `seller_name` (snapshots of what the buyer saw; US-122 `ShipmentCreationRequest` needs eta and courier, `order_items` needs title and image). Also `checkout_lines.failure_count SMALLINT` and `last_failure_at` for `CheckoutRecoveryJob` (retry up to 5 times).
- [ ] 1.3 `ALTER TABLE orders ADD CONSTRAINT fk_orders_checkout ...` (LLD E.2, plan gap G2 of US-090). Because existing rows would block it: (a) change `DevOrderSimulationService` to insert a real `PAID` checkout and line instead of `UUID.randomUUID()`; (b) update `scripts/dev-seed-dummy-orders.sql` and `scripts/dev-remove-dummy-orders.sql`; (c) give the 8 test classes that insert orders (`OrderLifecycleIntegrationTest`, `EscrowLifecycleIntegrationTest`, `ShipmentLifecycleIntegrationTest`, `SellerIncomingOrdersIntegrationTest`, `SellerPickupIntegrationTest`, `SellerPackingIntegrationTest`, `SellerOrderQueueServiceTest`, `PackingServiceTest`) one shared test helper that creates the checkout row first. See gap G6.
- [ ] 1.4 Seed `CHECKOUT_PAYMENT_WINDOW_MINUTES` = 15 into `platform_settings` (`ON CONFLICT DO NOTHING`, as V42 did).
- [ ] 1.5 Add `PLATFORM_FEE_PERCENT` = 5 and `PLATFORM_FEE_MIN_AMOUNT` = 10 seeds (G1 agreed: only the calculator is built in this story).

### 2. Backend — settings, ports and fee
- [ ] 2.1 `CheckoutSetting`: add `CHECKOUT_PAYMENT_WINDOW_MINUTES` (default 15, 5 to 60). `CHECKOUT_MAX_PAYMENT_ATTEMPTS` waits for US-075.
- [ ] 2.2 Error codes (message texts exactly as the stories): `ERROR_CHECKOUT_NOT_FOUND` 404, `ERROR_CHECKOUT_UNAVAILABLE` 503 (already used by Buy Now; reuse the constant), `ERROR_CHECKOUT_IN_PROGRESS` 409 (carries the open checkout id), `ERROR_DELIVERY_NOT_CHOSEN` 409 "Choose how to receive each item", `ERROR_SHIPPING_CHANGED` 409 (exists, carries the new cost), `ERROR_PAYMENT_FAILED` 402, `ERROR_PAYMENT_TIMEOUT` 409, `ERROR_INSUFFICIENT_BALANCE` 402. Put them in a `CheckoutErrors` class in `cart.domain` (like `CartErrors`).
- [ ] 2.3 `PriceAgreementService.extendForCheckout(agreementIds, until)` (D4) exposed to the cart through a new `CartAgreementPort` method (or a small `CheckoutAgreementPort`), implemented in the negotiation module. It never shortens an agreement and publishes `AgreementUpdatedEvent` so the countdown in the app refreshes.
- [ ] 2.4 `FeeCalculator` and `FeeBreakdown` (Part J.1) in `escrow.application.service`: `max(min, price × percent / 100)`, HALF_UP, scale 2, capped at the price, `feeTax` through `TaxSettingsService` (0 when the rate is 0), `ERROR_FEE_CALCULATION` when settings are missing or out of range. **Only the calculator and its two settings; the preview endpoint, release deduction and the accept-dialog call stay with US-025** (gap G1).
- [ ] 2.5 `PaymentReference.CHECKOUT = "CHECKOUT"` constant (payment module). Gap G2: let `CreatePaymentCommand` carry an optional gateway-order expiry so the gateway order cannot outlive the 15-minute checkout window.

### 3. Backend — checkout (package `com.valuex.cart`)
- [ ] 3.1 Domain: `Checkout`, `CheckoutLine` (JPA entities or the cart module's JDBC row style; follow the existing `cart.infrastructure.persistence` pattern), `CheckoutStatus` (`CHECKOUT_STARTED`, `PAYMENT_PENDING`, `PAYMENT_FAILED`, `PAID`, `PARTIALLY_FULFILLED`, `EXPIRED`, `CANCELLED`), `CheckoutLineStatus` (`PENDING`, `ORDERED`, `REFUNDED`, `FAILED`), terms version constant for the checkout. State changes only through one method per transition, like `Order.applyTrigger`.
- [ ] 3.2 `CheckoutService.start(buyerId, StartCheckoutRequest)`, one transaction, in the order of LLD E.4: flag check → idempotency on `clientRequestId` / `ERROR_CHECKOUT_IN_PROGRESS` → load lines, every line must have a delivery choice and be unexpired → per line in `listing_id` order: lock listing, `CheckoutPriceGuard.requireValid` (passes through its codes), sold check, re-quote shipping when the stored quote is past `shipping_quote_valid_until` and refuse a changed cost with `ERROR_SHIPPING_CHANGED` → `extendForCheckout(deadline + 2 min)` → insert checkout and lines with `deadline_at = now + CHECKOUT_PAYMENT_WINDOW_MINUTES`. Cart lines stay until paid. Pay-at-pickup lines: see gap G3.
- [ ] 3.3 `CheckoutPaymentService.createPayment(buyerId, checkoutId)` for `POST /checkouts/{id}/payment`: buyer owns it, checkout open and before `deadline_at`, total recomputed from stored lines (never from the app), `PaymentService.createOrReuse(CHECKOUT, id, buyer, grandTotal)`, checkout to `PAYMENT_PENDING`, order-state replay marker. Gateway failure → `ERROR_GATEWAY_UNAVAILABLE` (exists in `PaymentService`), checkout stays open.
- [ ] 3.4 `CheckoutQueryService.get` for `GET /checkouts/{id}` (buyer only): summary, status, `deadlineAt`, `serverTime`, per-line outcome (`PENDING`, `ORDERED` with `orderId` and `orderNumber`, `REFUNDED`, `FAILED`), `paymentId` when open.
- [ ] 3.5 `CheckoutService.cancel` for `POST /checkouts/{id}/cancel`: 204; lines stay in the cart; open payment superseded through `PaymentService.supersedeOpenPayment`; not allowed once paid.
- [ ] 3.6 `CheckoutController` (`/api/v1/checkouts`): `POST /`, `GET /{id}`, `POST /{id}/payment`, `POST /{id}/cancel`; request DTOs with Bean Validation (`termsAccepted` must be true, `clientRequestId` required, `itemIds` max 20); OpenAPI annotations as in `PaymentController`. `CheckoutResponse.summary` per LLD E.3 with money as numbers (as built in US-019, not strings; log in as-built).
- [ ] 3.7 `CheckoutPaymentListener`: `@TransactionalEventListener(AFTER_COMMIT)` on `PaymentSucceededEvent` for `CHECKOUT`; a normal success creates orders for every `PENDING` line; a `late` success follows D5 (see 4.6). On `PaymentFailedEvent` (`FAILED`, `EXPIRED`; `SUPERSEDED` ignored): checkout to `PAYMENT_FAILED`, buyer notification `PAYMENT_FAILED` "Your cart is still saved". A failure never throws out of the listener (log with `ERROR_*` code, as `ListingPaymentResultListener` does).
- [ ] 3.8 `CheckoutExpiryJob` (every minute, ShedLock like the existing jobs, `SKIP LOCKED` batches): open checkouts past `deadline_at` → `EXPIRED`, payment superseded, buyer told `ERROR_PAYMENT_TIMEOUT` ("Payment timed out. Your cart is still saved"); agreements left to their own expiry.
- [ ] 3.9 Metrics (N.2): `checkout.started`, `checkout.expired`, `checkout.paid`; logs carry ids only.

### 4. Backend — order creation (package `com.valuex.order`)
- [ ] 4.1 `OrderCreationPort` in `order/application/port` (called by the cart module; cart does not touch order tables) and `OrderCreationService.createForLine(checkoutLineId)` in `REQUIRES_NEW`. Steps in the order of LLD E.5: skip when `order_id` is set → `CheckoutPriceGuard.requireValid` (skipped for a `late` checkout) → insert `orders` (`OrderNumberGenerator`, snapshots of address, seller display name, courier) and `order_items` → replay history through `OrderStateMachine` **checking every step** (`SELLER_PRICE_ACCEPTED` at the cart line's `added_at`, `ORDER_INITIATED`, `CHECKOUT_STARTED`, `PAYMENT_PENDING`, then `PAYMENT_SUCCESS`, `ESCROW_HELD`, `SHIPPING_MODE_SELECTED` with the real times, C.3 and the C.3 hand-off) → `EscrowService.create` with fee from `FeeCalculator` (amount = item price + shipping) → `ShipmentCreationPort.createFor(ShipmentCreationRequest)` with the line's courier, eta, `listingId` (Sprint 6 B.5 and C.14) → `CheckoutPriceGuard.markConsumed(agreementId, orderId)` → listing leaves `PUBLISHED` (gap G4) → delete the cart line and mark `checkout_lines.status = ORDERED` → publish `OrderCreatedEvent` (new, in `order.domain`).
- [ ] 4.2 `OrderCreatedEvent` listeners (notification module, after commit, `dedupeKey = orderId`): `ORDER_PLACED` to the buyer ("Order placed" / "Your order {orderNumber} is confirmed") and `NEW_ORDER` to the seller ("New order" / "{buyer} bought {item}") through `NotificationDispatcher` (in-app + push, like `PickupNotificationListener`); copy in a `OrderPlacedNotificationCopy` class; English and Hindi texts are created on the mobile side (step 5.7). `search`/seller badge refresh is already driven by the listing and order events (US-112); verify, do not add.
- [ ] 4.3 `CheckoutOutcomeService` (own transaction): after each line, when all lines are `ORDERED` the checkout becomes `PAID` (`checkout.paid`); when a line failed permanently it becomes `PARTIALLY_FULFILLED`.
- [ ] 4.4 `CheckoutRecoveryJob` (every minute, ShedLock): retries `PENDING` lines of `PAID`/`PARTIALLY_FULFILLED` checkouts, at most 5 times each (`failure_count`); then refunds that line through `PaymentRefundService.requestRefund` + `approveAndExecute` (partial refund of price + shipping), line `REFUNDED`, notification "We could not complete one of your items, refunded". Metric `order.line_failed`.
- [ ] 4.5 Update `DevOrderSimulationService` (see 1.3) so the dev endpoint still works with the foreign key.
- [ ] 4.6 Late payment (D5): `late = true` on a `CHECKOUT` payment → no orders; the whole amount is refunded through `PaymentRefundService`; checkout stays `EXPIRED`; buyer notified.

### 5. Mobile — `valuex-mobile` (`lib/features/checkout`, `lib/features/cart`, `lib/features/order`)
- [ ] 5.1 Data and domain: `checkout_repository.dart` (`start`, `get`, `createPayment`, `cancel`), `checkout.dart` models (`CheckoutSummary`, `CheckoutLine`, `CheckoutStatus`), `ApiConstants` entries for the four endpoints. Generate a `clientRequestId` once per checkout attempt and reuse it on retries of the same tap (idempotent start).
- [ ] 5.2 `CheckoutNotifier` (Riverpod): start → summary → pay → settle → outcome. After the app was closed mid-payment, `GET /checkouts/{id}` on the next open shows the checkout or the orders; poll `GET /payments/{id}` (existing `PaymentFlow`) before offering another payment so a successful payment is never paid twice.
- [ ] 5.3 `CheckoutScreen` (route `/checkout/:id`): per-line step reuses `DeliveryScreen` when a line has no choice; summary with item price(s), shipping, "Platform fee" row only when `buyerFee > 0`, total, the terms checkbox, `ReservationTimer` with the 15-minute deadline from the server (`serverTime` corrects clock skew), "Pay" button. Payment through the existing `PaymentFlow` and `PaymentCheckout` (mock sheet in dev). Screenshot protection is already inside `PaymentFlow`.
- [ ] 5.4 `OrderConfirmationScreen`: one card per order (order number, item, seller, amount, "Paid by escrow") with "Track order" to the existing tracking route and "Continue shopping"; shown for `PAID`; for `PARTIALLY_FULFILLED` also lists the refunded line.
- [ ] 5.5 Error and state UI: `ERROR_PAYMENT_FAILED`, `ERROR_INSUFFICIENT_BALANCE`, `ERROR_PAYMENT_TIMEOUT` ("Your cart is still saved", back to the cart), `ERROR_GATEWAY_UNAVAILABLE` with retry, `ERROR_CHECKOUT_IN_PROGRESS` (resume or cancel), `ERROR_SHIPPING_CHANGED`, price changed / item unavailable messages from `cart_error_messages.dart`. A failed payment keeps the buyer on the checkout with a "Try again" button (the attempt counter and limit come with US-075).
- [ ] 5.6 Cart: enable the checkout button in `cart_screen.dart` `_Footer` (remove the `cartCheckoutSoon` caption) when at least one line is payable and has a delivery choice; Buy Now: `listing_view_screen.dart` after the reservation calls `POST /cart/items` for the listing and opens checkout with that line selected (D3), replacing the "Checkout is coming soon" snackbar (`buyNowReserved` text changes).
- [ ] 5.7 Notifications: add `ORDER_PLACED`, `NEW_ORDER`, `PAYMENT_FAILED` to `notification_text.dart`; new strings in `app_en.arb` and `app_hi.arb`, then `flutter gen-l10n`. Hindi texts are flagged for native review (as US-020 did).
- [ ] 5.8 Accessibility and layout: semantics labels on the summary and timer, 320 px width and 200 % text scale (existing widget tests do this for the cart).

### 6. Configuration, docs, tooling
- [ ] 6.1 `valuex.checkout.enabled`: default stays `false` in `application.yml` but is set `true` in the dev and test profiles; document `CHECKOUT_ENABLED=true` for release (LLD 0.4: "set true when US-021 ships"). Remove the "coming soon" wording in the `application.yml` comment.
- [ ] 6.2 Docs (CLAUDE.md §5.10, LLD N.5): Sprint-5 LLD (new "E.8 As built" and a version row, FK note in C.2, mark G-list items), Sprint 6 LLD (B.5/C.14 hand-off closed), Sprint 4 LLD (K.7 and M.11 cart hand-offs closed), `Sprint-plan.md` (US-021 built note), `user-stories.md` (built note), HLD 02 section 4.8 to 4.11 and HLD 07 sections 8 to 11 (`POST /checkouts/{id}/payment` replaces `/payments/initiate`, G10), the US-018 and US-068 testing guides ("coming soon" text), `scripts/` seed files.
- [ ] 6.3 Testing guide `Documents/Manual Testing Guides/US-021-Testing-Guide.md` (two-seller flow with the dummy gateway: success, failure then pay again, timeout, close app mid-payment, one line failing).
- [ ] 6.4 Build, Checkstyle, SonarQube scan for the backend; `flutter analyze`, `dart format`, `flutter test` for mobile; fix every finding before pushing (CLAUDE.md §5.7 and 5.8).

## 5. Test Plan

Target: above 90 % coverage of new and changed code (CLAUDE.md §5.4). Names are indicative.

**Backend unit**

| Test | Covers |
|---|---|
| `CheckoutServiceStartTest` | AC1 summary totals (items, shipping, `buyerFee` 0, total); amount only from stored lines; `ERROR_DELIVERY_NOT_CHOSEN`; expired line; every `CheckoutPriceGuard` refusal passes through; `ERROR_SHIPPING_CHANGED` with the new figure; same `clientRequestId` returns the same checkout; `ERROR_CHECKOUT_IN_PROGRESS`; flag off → `ERROR_CHECKOUT_UNAVAILABLE`; empty `itemIds` takes all payable lines; locks taken in `listing_id` order |
| `CheckoutPaymentServiceTest` | amount equals Σ price + Σ shipping; expired checkout refused; another buyer's checkout is 404; gateway failure → `ERROR_GATEWAY_UNAVAILABLE` and checkout still open; reuse while a payment is open (duplicate attempt) |
| `OrderCreationServiceTest` | AC3 and AC4: order, item, history replay (each step checked, strictly increasing times), escrow with fee fields, shipment request values, agreement consumed, cart line removed, event published; idempotent when the line already has an order; price guard failure leaves nothing written; `late` skips the guard |
| `CheckoutPaymentListenerTest` | other reference types ignored; success creates one order per line; one line throwing does not stop the others (edge case "one item fails"); `FAILED`/`EXPIRED` set `PAYMENT_FAILED` and notify; `SUPERSEDED` ignored; listener never throws |
| `CheckoutExpiryJobTest`, `CheckoutRecoveryJobTest` | deadline expiry and `ERROR_PAYMENT_TIMEOUT` text; retries up to 5 then partial refund of price + shipping; `PARTIALLY_FULFILLED` then `PAID`; batch uses `SKIP LOCKED` |
| `FeeCalculatorTest` | price 100 gives fee 10 (not 5); rounding HALF_UP; cap at price; percent 0; missing settings → `ERROR_FEE_CALCULATION` |
| `OrderNotificationListenerTest` | `ORDER_PLACED` to the buyer and `NEW_ORDER` to the seller (AC5, AC6), dedupe key, failure logged and swallowed |
| `PriceAgreementServiceTest` (extend) | `extendForCheckout` extends, never shortens |

**Backend integration (Testcontainers, existing pattern)**
- `CheckoutFlowIntegrationTest`: **two sellers, one payment** (LLD N.1): start → pay with the mock gateway → two orders, two escrows, two shipments (delivery line) / none for pickup line, two `markConsumed`, listings leave `PUBLISHED`, cart emptied, amount equals the sum of the escrow amounts, two order numbers, escrow ledger has one `DEPOSIT` per escrow, `escrow.ledger_mismatch` 0.
- Failures: payment failed callback → checkout `PAYMENT_FAILED`, cart intact, buyer can start the payment again; deadline passes → `EXPIRED`, cart restored; late payment → full refund, no orders; repeated `PaymentSucceededEvent` / duplicate callback → still one order per line; one line fails then `CheckoutRecoveryJob` recovers it; one line permanently fails → partial refund; amount mismatch is rejected by settlement (existing `AMOUNT_MISMATCH`).
- Concurrency: two parallel `POST /checkouts` for one buyer give one checkout; two buyers racing for one item (agreement held, one refusal with `ERROR_ITEM_RESERVED`).
- Triggers: order history and escrow ledger remain insert-only; FK `fk_orders_checkout` refuses an order without a checkout.
- `CheckoutControllerTest` (MockMvc): validation (`termsAccepted` false → 400, missing `clientRequestId`), auth, error mapping and HTTP codes, buyer-only access, idempotent replay returns 200 with the same body.
- Regression: the 8 existing order/escrow/shipment test classes pass with the shared checkout helper.

**Mobile (flutter_test)**
- `checkout_repository_test` (request shapes, error mapping), `checkout_notifier_test` (start, pay, success, failure, timeout, in-progress resume, no double payment after reopening), `checkout_screen_test` (summary rows, fee row hidden when 0, timer, terms must be ticked, error texts in English and Hindi, 320 px and 200 % text), `order_confirmation_screen_test` (one card per order, partial fulfilment), `cart_screen_test` (button enabled/disabled), Buy Now hand-off test, notification text tests for the three new types.

## 6. Validation Checklist

Acceptance criteria
- [ ] AC1 Summary shows item price(s), shipping (delivery lines), platform fee (row only when > 0), total.
- [ ] AC2 Pay confirmed → one gateway payment for the whole checkout; the app never sends an amount.
- [ ] AC3 One escrow per item in `ESCROW_HELD`, ledger `DEPOSIT` equals item + shipping, fee fixed at creation.
- [ ] AC4 One order per item, unique order numbers, one `order_items` row each.
- [ ] AC5 Each seller gets `NEW_ORDER` for their own items only (appears in Incoming Orders, US-112).
- [ ] AC6 Buyer gets `ORDER_PLACED` and sees the confirmation screen.

Edge cases
- [ ] Gateway timeout: `ERROR_GATEWAY_UNAVAILABLE`, checkout open, retry works.
- [ ] Payment fails after deduction: reconciliation and `late` path; never two orders for a line.
- [ ] One order fails inside a multi-item payment: other orders stand; recovery or line refund.
- [ ] App closed during payment: callback still creates the orders; reopening shows the right screen.
- [ ] Duplicate payment attempt: same open payment returned; a second paid callback is a no-op.

Validation rules
- [ ] Payment amount = Σ price + Σ shipping = `checkouts.grand_total` = Σ escrow amounts (code check and test).
- [ ] Escrow per item, seller id on each account; every order has exactly one item.
- [ ] No order before `PaymentSucceededEvent`; 15-minute window enforced by the server (`deadline_at`), shown by the timer; failed payment leaves the cart intact.
- [ ] Order-state replay never skips a state (`OrderStateMachine` checked for every replayed step).

Error scenarios
- [ ] `ERROR_PAYMENT_FAILED`, `ERROR_PAYMENT_TIMEOUT`, `ERROR_GATEWAY_UNAVAILABLE`, `ERROR_INSUFFICIENT_BALANCE` raised or shown with the exact story texts in English and Hindi.

Quality gates
- [ ] Build, Checkstyle, SonarQube clean; coverage above 90 % on new and changed code; `flutter analyze` and tests clean.
- [ ] No money, card, UPI or bank detail in logs; only ids.
- [ ] `valuex.checkout.enabled` documented; Buy Now and cart no longer say "coming soon" when it is on and still do when it is off.
- [ ] LLD, `Sprint-plan.md`, `user-stories.md`, HLD and testing guides updated; manual testing guide written.

## 7. Open Gaps / Questions

**Decision (2026-11-30, product owner): G1 to G11 are all agreed as proposed below.** Two follow-ups stay open for implementation: the insufficient-funds code list for G5 (mock gateway and the live gateway once chosen) and the Hindi and terms sign-off of G11.

| # | Gap | Proposal |
|---|---|---|
| G1 | **Fee at escrow creation.** `EscrowService.create` needs `feeAmount`, `feeTaxAmount`, `feePercent`, but `FeeCalculator` belongs to US-025, which `Sprint-plan.md` lists as depending on US-021. The LLD build order says "US-021 with US-025". | Build only `FeeCalculator`, its two settings and `ERROR_FEE_CALCULATION` here (steps 1.5, 2.4); US-025 keeps the preview endpoint, release deduction, accept-dialog call and tax decision (G13). **Agreed.** |
| G2 | **Gateway order expiry is 30 minutes** (`valuex.payment.order-expiry-minutes`), the checkout window is 15. A buyer could pay after the checkout expired; that is handled by the `late` refund path but is poor experience. | Add an optional expiry to `CreatePaymentCommand` (checkout passes `deadline_at`); other callers unchanged. Needs a small change in the payment module. **Agreed.** |
| G3 | **Pay-at-pickup lines in a checkout.** US-020 already lets a cart line choose `PAY_AT_PICKUP`, but creating that order, `POST /checkouts/{id}/confirm` and the seller switch are US-022 (Part F). | In US-021 a checkout accepts only `PAY_NOW` lines; selecting a pay-at-pickup line returns a clear 409 and the cart keeps it until US-022. Needs a code and text (none in the LLD) — proposal: reuse the delivery-not-chosen style message "Choose Pay Now to continue" as `ERROR_CHECKOUT_PICKUP_PAYMENT`. **Agreed.** |
| G4 | **Listing transition to `ORDER_CREATED`.** Listings stay `PUBLISHED` during agreements (Sprint 4 D6), but the machine only reaches `ORDER_CREATED` from `OFFER_ACCEPTED`. Sprint 4 K.5 left the choice to Sprint 5. | Add `PUBLISHED → ORDER_CREATED` (`CREATE_ORDER`) to `ListingStateMachine`, through `ListingLifecycleService.transition`. Also check My Listings, search index removal and the seller's listing card for the new state. **Agreed.** |
| G5 | **`ERROR_INSUFFICIENT_BALANCE` mapping.** The LLD says "mapped from the gateway failure reason", but only free text (`payments.failure_reason`, 100 chars) is stored and the mock gateway's reasons are not defined. | Map when the stored reason contains the gateway's insufficient-funds code (to be listed for the mock and the chosen live gateway); otherwise `ERROR_PAYMENT_FAILED`. **Agreed;** the code list is settled during implementation. |
| G6 | **FK `fk_orders_checkout` breaks existing dev data and 8 test classes** (random `checkout_id`). | Plain FK as in the LLD, with the dev simulation, dev seed scripts and a shared test helper updated (step 1.3). Local dev databases with simulated orders must run `dev-remove-dummy-orders.sql` first. **Agreed.** |
| G7 | **E.2 lacks snapshot columns** (eta, courier, title, image, seller name) and line retry counters. | Added in step 1.2; recorded as a deviation in the as-built section. |
| G8 | **Failed-payment handling split with US-075.** US-021 says "failed payments auto-cancel order"; D2 reads that as "the checkout stays payable until the deadline". | US-021 sets `PAYMENT_FAILED` and allows another `POST /checkouts/{id}/payment` until `deadline_at`; the attempt limit (`ERROR_MAX_RETRIES`), first-failure deadline extension and "Attempt n of 3" UI are US-075. |
| G9 | **Order confirmation vs US-023.** E.7 names an `OrderConfirmationScreen`, while order detail and tracking text belong to US-023. | The confirmation screen lists orders and links to the existing tracking screen; no order detail API is added here. |
| G10 | **Real gateway and escrow provider** are not chosen (G9a). A provider that also collects the buyer's money could change this flow. | Build against the existing `PaymentGatewayPort` and `internal` escrow; re-check when the provider is chosen. |
| G11 | Hindi texts for the new notifications and checkout screens need native review; the checkout terms wording needs sign-off by whoever owns the terms of service. | Same handling as US-020. |

**Status:** Approved (G1 to G11 agreed and plan approved by the user 2026-11-30)

## 8. Implementation outcome (2026-11-30)

All steps of section 4 are implemented in backend (`feature/US-021-buyer-payment-escrow`, migration `V53`) and mobile (same branch name), with the tests of section 5. The deviations from this plan are recorded in [Sprint-5 LLD E.8](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#e8-as-built-2026-11-30-us-021); the ones that change what the plan said:

- **Step 1.2 / 1.3:** more snapshot columns than listed (`cart_item_id`, `cart_added_at`, `order_number`, `refund_id`, `payment_started_at`, `paid_at`, `last_failure_reason`); V53 also back-fills a settled checkout for orphan orders before adding `fk_orders_checkout`, because dummy orders with history cannot be deleted (so "run the remove script first" in G6 was not needed).
- **Step 3.8 / 4.4:** no ShedLock exists in the project; both jobs use `SKIP LOCKED` and row locks like `CartItemExpiryJob`.
- **Step 4.1:** `OrderCreationPort.create(CreateOrderCommand)` instead of `OrderCreationService.createForLine`; one `REQUIRES_NEW` transaction per line is driven from the cart module.
- **Step 4.1 (replay):** only the successful path is replayed into the order history (failed attempts stay on the checkout).
- **Checkout status:** `PAID` only when every line is ordered; money arriving sets `paid_at` (G8 unchanged for the buyer).
- **Step 5.1 to 5.3:** the app uses two steps (`/checkout/new?items=...` for the terms, then `/checkout/<id>`), because the checkout id does not exist before the start call.
- **Beyond the plan, needed by the above:** notification `PAYMENT_REFUNDED`, errors `ERROR_CHECKOUT_ALREADY_PAID` and `ERROR_CHECKOUT_CLOSED`, a "Order placed" badge in My Listings, `INSUFFICIENT_FUNDS` in the dev payment simulation.
- **Quality:** see the final report of the story (build, Checkstyle, SonarQube, coverage).

# US-022: Self-Pickup Payment Options — Implementation Plan

## 1. Header

| Field | Value |
|---|---|
| Story ID | US-022 |
| Title | Self-Pickup Payment Options |
| Sprint | Sprint 5 — Cart, Checkout & Payments |
| Story Points | 5 |
| Repos | `valuex-backend` and `valuex-mobile` (`valuex-ai`, `valuex-web`, `valuex-infra` not involved) |
| Dependency | US-021 (built 2026-11-30, merged to `main`). Also reused: US-020 (the line choice and `PAY_AT_PICKUP` terms), US-068 (the seller's Buy Now switch is the template for the new switch), US-090/US-091 (order and escrow lifecycle), US-029/US-030 (buyer status `PENDING_PICKUP_PAYMENT`, receipt hides the escrow line), US-112 (seller incoming orders already handle Pay at Pickup self-pickup cards) |
| Branches | `feature/US-022-pay-at-pickup` in both repos, cut from an up-to-date `main` (backend worktree `wt/US-022-backend`, as US-021 did) |
| Migration | `V55__pay_at_pickup.sql` **proposed**. `main` currently has two `V53` files (`V53__checkouts.sql`, `V53__buyer_receipt.sql`); `fix/flyway-v53-duplicate` renumbers the checkouts one to `V54`, and the US-031 plan also wants `V54`. Re-check the highest number on `main` and every open `origin/*` branch when the branch is cut (gap G1) |

**Scope in one line:** a seller can allow Pay at Pickup on a listing; a buyer who chose self-pickup can then check out a Pay at Pickup line with no online payment, which creates an order with no escrow and no fee (status shown as "Pending Pickup Payment"), tells the seller, and holds the item; a pickup that never happens is cancelled automatically after 48 hours.

**Out of scope (owner in brackets):** order details and the "Not protected by escrow" block on the order page (US-023) · seller Reject with penalty rules (US-059, Sprint 7) and no-show / refusal / quality disputes (Sprint 8 dispute stories) · the retry counter and attempt limit (US-075) · the platform fee preview and release (US-025, US-024; release already ignores orders without escrow, Sprint 6 K) · transactions list (US-071) · real pickup appointments or pickup hours (no data exists, Sprint 5 G6).

## 2. Story Recap

**As a** buyer using self-pickup **I want to** choose between advance payment or pay-at-pickup **so that** I have flexibility in payment.

**Acceptance Criteria** (`Documents/user-stories.md`, US-022):
1. Given I selected "Self-Pickup", when I proceed to payment, I see two options: **Pay Now** (amount held in escrow, released after in-app confirmation) and **Pay at Pickup** (no online payment, buyer pays seller directly).
2. When I select **Pay Now**, I complete payment through the gateway, the amount is held in escrow, and the seller is notified the item is sold.
3. When I select **Pay at Pickup**, no payment is processed, the seller is notified of the pickup appointment, and the order status is "Pending Pickup Payment".

**Edge cases:** buyer selects Pay at Pickup but does not show up · seller refuses to hand over the item despite Pay at Pickup · buyer pays at pickup but disputes quality · buyer changes mind and wants escrow after selecting direct payment.

**Validation rules:** Pay at Pickup requires buyer-seller agreement (the seller must enable it) · Pay Now follows the standard escrow rules · platform fees are charged only on Pay Now transactions · no refund mechanism for Pay at Pickup disputes.

**Error scenarios:** `ERROR_SELLER_DISABLED_PAY_AT_PICKUP` "Seller requires advance payment" · `WARNING_NO_PLATFORM_PROTECTION` "Pay at Pickup is not protected by escrow".

**Flutter notes:** a prominent warning banner for Pay at Pickup · the option is rendered only when the seller enabled it · seller enable/disable toggle in listing settings.

## 3. Design Reference

Primary: [Sprint-5 LLD, Part F](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#part-f---us-022-self-pickup-payment-options) (F.1 design, F.2 open question). Also used: [Part B](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#part-b---us-020-choose-delivery-or-self-pickup) (B.2 choice endpoint, B.6 as built), [Part C.3](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#part-c---us-090-lifecycle-state-order) (Pay at Pickup skips `PAYMENT_PENDING`, "Pending Pickup Payment" is a presentation, G8), [Part E](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#part-e---us-021-buyer-makes-payment-escrow) (E.2 tables, E.3 `CheckoutResponse.summary`, E.4 step 7, E.5 order creation, E.8 as built rows 1, 3, 8, 13, 14), N.4 (G8, G11, G19); [Sprint 6 LLD](../LLD/Sprint-6-Shipping-Delivery-LLD.md) A.1.1 (Pay at Pickup card, Reject without penalty), G.2 (`BuyerOrderStatus`), K (release ignores Pay at Pickup).

**Key decisions already made (LLD):**
- **Seller switch per listing:** `listings.pay_at_pickup_enabled BOOLEAN NOT NULL DEFAULT FALSE`, edited like `buy_now_enabled` (goods only, minor edit with no new review, part of the edit-history scalar values). Mobile: "Allow Pay at Pickup" next to "Allow Buy Now" (G19).
- **At line choice** `PAY_AT_PICKUP` is accepted only when the listing allows it (`ERROR_SELLER_DISABLED_PAY_AT_PICKUP`), the mode is `SELF_PICKUP`, and the warning `WARNING_NO_PLATFORM_PROTECTION` is shown (a warning, not an error).
- **All-Pay-at-Pickup checkout:** `POST /checkouts/{id}/confirm`, no payment is created. **Mixed checkout:** the Pay Now lines are paid online and the pickup orders are created in the same payment-success path (F.1); if nothing is paid online the confirm call is used.
- **Pickup order:** created in `SHIPPING_MODE_SELECTED` (the history replay skips payment), `payment_option = PAY_AT_PICKUP`, **no escrow account, no fee, no payment id**; the agreement is consumed, the listing becomes `ORDER_CREATED`, the seller gets `NEW_ORDER` plus a "pickup appointment" notice.
- **No refund mechanism** for Pay at Pickup disputes; the buyer's change of mind is allowed only **before the order exists** (change the line in the cart).
- **G11 (confirmed 2026-11-20):** automatic cancel after 48 hours if the seller does not mark the item handed over (`PAY_AT_PICKUP_HOLD_HOURS`, default 48), releasing the listing back to `PUBLISHED`.

**What already exists in the code (checked on `main`, 2026-11-30):**
- `PaymentOption.PAY_AT_PICKUP` and the cart's choice: `DeliveryChoiceService.selfPickup` stores it with terms `PICKUP_PAY_AT_PICKUP-1`; mobile `DeliveryScreen` already shows both options and the banner (`cartPayAtPickupBanner`).
- Checkout refuses such a line today: `CheckoutLinePlanner.requireReady` raises `ERROR_CHECKOUT_PICKUP_PAYMENT`, and `revalidated` hard-codes `PaymentOption.PAY_NOW` into the stored line. Mobile `CartLine.readyForCheckout` / `needsPayNow` and `checkout_review_view.dart` mirror this.
- Already prepared for it: `checkout_lines.payment_option` accepts both values; `CheckoutPaymentService.total` charges only `PAY_NOW` lines; `CheckoutResponseAssembler` already computes `payAtPickupTotal`; `CreateOrderCommand` carries `paymentOption`; `OrderStateMachine` already allows `CHECKOUT_STARTED → SHIPPING_MODE_SELECTED` (`MODE_SELECTED`); `BuyerOrderStatus.of` maps Pay at Pickup to `PENDING_PICKUP_PAYMENT`; `markHandedOver` and the incoming-orders card already treat self-pickup orders (Pay at Pickup included); `ReceiptService` exposes `paymentOption`.
- **Blocks on pickup-only checkouts:** `checkouts.grand_total > 0` (`chk_checkouts_amounts`) and `grand_total = items_total + shipping_total + buyer_fee_total` (`chk_checkouts_grand_total`) in V53/V54; `OrderCreationService.create` always creates escrow and charges a fee; `OrderHistoryReplay.plan` always replays `PAYMENT_INITIATED`; `CheckoutOutcomeService.settle` and the recovery queries need `PAYMENT_PENDING`; `CheckoutRefundService` refunds failed lines.
- **Does not exist yet:** the listing column and switch, `CartListing.payAtPickupEnabled`, `POST /checkouts/{id}/confirm`, the no-show job, a transition cancelling a paid or pickup order, a listing transition `ORDER_CREATED → PUBLISHED`.

## 4. Implementation Steps

### 0. Workflow (CLAUDE.md §5)
- [ ] `git fetch`; confirm `fix/flyway-v53-duplicate` (or its replacement) is merged to `main` first (G1); create the backend and mobile branches from an up-to-date `main` and rebase.
- [ ] Re-read `Documents/CODING_STANDARDS.md`; keep classes small (a confirm service, a no-show service, not more branches in the existing ones).

### 1. Database
- [ ] `V55__pay_at_pickup.sql` (number per G1):
  - [ ] `ALTER TABLE listings ADD COLUMN pay_at_pickup_enabled BOOLEAN NOT NULL DEFAULT FALSE` (existing listings stay off, G19).
  - [ ] `checkouts`: add `pay_at_pickup_total NUMERIC(12,2) NOT NULL DEFAULT 0`; replace `chk_checkouts_amounts` with `grand_total >= 0`; replace `chk_checkouts_grand_total` with `grand_total + pay_at_pickup_total = items_total + shipping_total + buyer_fee_total` (`grand_total` stays "what is charged online", E.2).
  - [ ] `checkout_lines`: extend `chk_checkout_lines_status` with `DROPPED` (a Pay at Pickup line that could not be ordered; no money involved, G6).
  - [ ] Seed `PAY_AT_PICKUP_HOLD_HOURS` = 48 in `platform_settings`.
  - [ ] Partial index on `orders (created_at) WHERE payment_option = 'PAY_AT_PICKUP' AND status = 'SHIPPING_MODE_SELECTED'` for the no-show job.

### 2. Backend — seller switch (`listing` module)
- [ ] `Listing`: `pay_at_pickup_enabled` mapped as `Boolean payAtPickupEnabled = FALSE` (same style as `buyNowEnabled`).
- [ ] `UpdateListingDetailsRequest`, `ListingDraftResponse`, the existing-listing response: add `payAtPickupEnabled`; the details service applies it for goods only (ignored and kept `false` where Buy Now's switch is not offered, G3).
- [ ] `ListingEditService.scalarValues`: add `payAtPickupEnabled`, so a change is a minor edit with no review and appears in the edit history.
- [ ] `CartListingPort.CartListing` gains `payAtPickupEnabled`; `CartListingAdapter` fills it (update the callers and tests that build the record).

### 3. Backend — line choice (`cart` module)
- [ ] `CartErrors`: `ERROR_SELLER_DISABLED_PAY_AT_PICKUP` (409, "Seller requires advance payment") and the constant `WARNING_NO_PLATFORM_PROTECTION` with its text.
- [ ] `DeliveryChoiceService.selfPickup`: for `PAY_AT_PICKUP` require `listing.payAtPickupEnabled()` else 409 `ERROR_SELLER_DISABLED_PAY_AT_PICKUP` (metric `cart.delivery.refused{reason=PAY_AT_PICKUP_DISABLED}`).
- [ ] `DeliveryOptions.SelfPickupOption` gains `payAtPickup { available, reason, warning }` (`reason = ERROR_SELLER_DISABLED_PAY_AT_PICKUP`, `warning = WARNING_NO_PLATFORM_PROTECTION` when available); `DeliveryOptionsService` fills it from the listing.
- [ ] A cart line already set to Pay at Pickup whose seller then switched it off: `CartItemViewAssembler` keeps the line but flags it (`problem = ERROR_SELLER_DISABLED_PAY_AT_PICKUP`, not payable until the buyer changes the choice) (G4).

### 4. Backend — checkout (`cart` module)
- [ ] `CheckoutLinePlanner`: delete the `ERROR_CHECKOUT_PICKUP_PAYMENT` refusal; store the line's real `PaymentOption` (not the hard-coded `PAY_NOW`); for a Pay at Pickup line re-check `payAtPickupEnabled` (409 `ERROR_SELLER_DISABLED_PAY_AT_PICKUP`) and require `SELF_PICKUP`. Retire `ERROR_CHECKOUT_PICKUP_PAYMENT` and its text from `CheckoutErrors` (G5).
- [ ] `CheckoutService.start`: `grand_total` = Σ Pay Now lines (price + shipping); `pay_at_pickup_total` = Σ pickup lines; `items_total` / `shipping_total` stay over all lines; `CheckoutRepository.insert` takes the new column.
- [ ] `CheckoutPaymentService.createPayment`: when `grand_total = 0` answer 409 `ERROR_CHECKOUT_NOTHING_TO_PAY` (G7) instead of calling the gateway.
- [ ] New `CheckoutConfirmService.confirm(buyerId, checkoutId)` (one transaction to commit, then ordering outside it, as the payment listener does):
  - [ ] locks the checkout (buyer only, 404 `ERROR_CHECKOUT_NOT_FOUND`); 409 `ERROR_PAYMENT_TIMEOUT` after the deadline, `ERROR_CHECKOUT_CLOSED` when ended;
  - [ ] refuses a checkout with any Pay Now line: 409 `ERROR_CHECKOUT_PAYMENT_REQUIRED` (G7);
  - [ ] idempotent: a confirmed checkout returns its current response;
  - [ ] sets `paid_at` (here meaning "committed", G2), moves the checkout through the machine, then `CheckoutOrderingService.createOrders(checkoutId)` creates one order per line in its own `REQUIRES_NEW` transaction;
  - [ ] returns `CheckoutResponse` with each line's outcome.
- [ ] `CheckoutController`: `POST /api/v1/checkouts/{checkoutId}/confirm` (200, OpenAPI text listing the codes).
- [ ] `CheckoutStateMachine`: add `CHECKOUT_STARTED → PAID` (`ORDERS_CREATED`) and `→ PARTIALLY_FULFILLED` (`ORDERS_PARTIAL`) for a confirmed pickup-only checkout; `CheckoutOutcomeService.settle` and the `paidAwaitingOutcome` / recovery queries accept a committed `CHECKOUT_STARTED` checkout.
- [ ] `CheckoutLineStatus.DROPPED` (final): `CheckoutRecoveryService` after 5 failures marks a Pay at Pickup line `DROPPED` (no refund, the line stays in the cart) instead of `CheckoutRefundService.refundLine`; `settle` counts `DROPPED` like `REFUNDED` for `PARTIALLY_FULFILLED`.
- [ ] Mixed checkout: no change to the payment-success path other than the order branch below; `CheckoutPaymentHandler` already orders every `PENDING` line.
- [ ] Late payment on a mixed checkout (D5): the whole online amount is refunded and **no** pickup order is created (the checkout is `EXPIRED`) — add a test, no code expected.

### 5. Backend — order creation (`order` module)
- [ ] `OrderCreationService.create`: when `paymentOption == PAY_AT_PICKUP`: skip `fees.fee`, `PAYMENT_CONFIRMED`, `escrow.create` and `ESCROW_HELD`; call `transitions.move(MODE_SELECTED, system)` from `CHECKOUT_STARTED`; `command.paymentId()` is null. Keep the price guard, shipment (`SHIPPING_NOT_REQUIRED` for self-pickup), `markConsumed`, `listings.markOrdered`, event. Split the pay-now and pickup paths into two small private methods.
- [ ] `OrderHistoryReplay.plan`: for Pay at Pickup replay `SELLER_PRICE_ACCEPTED`, `ORDER_INITIATED`, `CHECKOUT_STARTED` only (no `PAYMENT_INITIATED`); every step still checked by `OrderStateMachine`.
- [ ] `CreateOrderCommand`: `paymentId` and `paymentStartedAt` nullable (documented); `CheckoutLineOrderService.command` passes `checkout.paymentId()` as null for pickup lines.
- [ ] `OrderCreatedEvent` carries `paymentOption` so notifications can word themselves (the event is in `order.domain`).
- [ ] Metric `order.created{paymentOption}`.

### 6. Backend — no-show cancel (G11)
- [ ] `CheckoutSetting.PAY_AT_PICKUP_HOLD_HOURS` (default 48, range 1 to 168) and its admin range test.
- [ ] `OrderStateMachine`: `SHIPPING_MODE_SELECTED → CANCELLED` with the trigger `CANCEL_PICKUP_NO_SHOW` (system only; paid-order cancellation stays a Sprint 7 matter).
- [ ] `ListingStateMachine`: `ORDER_CREATED → PUBLISHED` (`RELEASE_ORDER`), applied through `ListingLifecycleService` by `OrderListingAdapter` (`OrderListingPort.release`), with the search index updated through the existing outbox (listing leaves `ORDER_CREATED`, becomes buyable again, keeps its remaining validity).
- [ ] `PayAtPickupNoShowJob` (`@Scheduled` every 10 minutes, `SKIP LOCKED`, like `CheckoutExpiryJob`) → `PayAtPickupNoShowService.cancelDue(limit)`: per order in its own transaction, lock the order, re-check it is still `SHIPPING_MODE_SELECTED`, `PAY_AT_PICKUP`, self-pickup and older than the setting; move `CANCEL_PICKUP_NO_SHOW`, release the listing, notify both. Races with `markHandedOver` are decided by the order row lock (`FOR UPDATE`).
- [ ] `OrderNotificationListener`/`OrderNotificationCopy`: new `ORDER_PICKUP_CANCELLED` for buyer and seller (in-app and push policy rows, `PushCopy`, English and Hindi).

### 7. Backend — notifications for the pickup order
- [ ] `OrderNotificationCopy.newOrder`: Pay at Pickup variant for the seller ("{buyer} will collect {item} and pay you at pickup", deep link to Incoming Orders); `orderPlaced` variant for the buyer ("Pay {amount} to the seller when you collect it. Not protected by escrow"). The "pickup appointment" notice is this seller message, since no appointment data exists (G8). English and Hindi in `PushCopy`.

### 8. Mobile (`valuex-mobile`)
- [ ] Listing: `listing_details.dart` (`payAtPickupEnabled`, default `false`, in `toJson` only where Buy Now is shown), `existing_listing.dart`, `item_details_controller.dart` (`setPayAtPickupEnabled`, a minor edit), `item_details_screen.dart` switch "Allow Pay at Pickup" under "Allow Buy Now" with a one-line hint that buyers pay you directly and escrow does not protect it.
- [ ] `cart/domain/delivery.dart`: `SelfPickupOffer` parses `payAtPickup { available, reason, warning }`; `DeliveryScreen` shows the Pay at Pickup card **only when available** (Pay Now alone otherwise, preselected), keeps the banner and terms; maps `ERROR_SELLER_DISABLED_PAY_AT_PICKUP` to its text if the server refuses.
- [ ] `cart/domain/cart.dart`: `readyForCheckout` no longer excludes Pay at Pickup; remove `needsPayNow`, its note in `cart_line_card.dart` and `cartPickupNeedsPayNow`; show the seller-disabled line problem with a "Change" action.
- [ ] `checkout/domain/checkout.dart`: line `payNow`, `payAtPickupTotal` already parsed; add `payNowTotal`, `isPickupOnly`, `confirm` result handling.
- [ ] `checkout_repository.dart`: `confirm(checkoutId)` → `POST /checkouts/{id}/confirm`.
- [ ] `checkout_notifier.dart`: `confirm()` for a pickup-only checkout (busy state `confirming`, then `CheckoutEnd.paid` once the orders exist); mixed checkouts keep `pay()`.
- [ ] `checkout_review_view.dart` / `checkout_pay_view.dart` / `checkout_totals.dart`: lines grouped as "Pay now" and "Pay at pickup" with the prominent "not protected by escrow" banner (`WARNING_NO_PLATFORM_PROTECTION`); totals show "Pay now ₹X" and "Pay at pickup ₹Y"; the primary button reads "Confirm order" for pickup-only and "Pay ₹X" otherwise; no gateway sheet and no screenshot-protection need for pickup-only.
- [ ] `order_confirmation_screen.dart`: for pickup lines say "Pay the seller when you collect it" and show the status chip "Pending Pickup Payment" (existing `BuyerOrderStatus` text).
- [ ] `checkout_error_messages.dart`: add `ERROR_SELLER_DISABLED_PAY_AT_PICKUP`, `ERROR_CHECKOUT_NOTHING_TO_PAY`, `ERROR_CHECKOUT_PAYMENT_REQUIRED`; remove `ERROR_CHECKOUT_PICKUP_PAYMENT` and `checkoutErrorPickupPayment`.
- [ ] `app_en.arb` and `app_hi.arb` for every new text; regenerate `flutter gen-l10n`.

### 9. Build, quality and documents (CLAUDE.md §5)
- [ ] Backend: build, Checkstyle, tests with Testcontainers, SonarQube scan; fix every finding before pushing. Mobile: `dart format`, `flutter analyze`, `flutter test`.
- [ ] Tally against Section 6; add missed edge cases.
- [ ] Docs: LLD Part F "As built" (F.3) with a deviation table, version 0.9 change-log row, Part E.8 note that row 13 is superseded, Part N G-list; `user-stories.md` built note; `Sprint-plan.md` row; HLD 02 section 4.8 to 4.11 (the confirm endpoint); US-020/US-021 testing guides (the "refused until US-022" lines); `Documents/Manual Testing Guides/US-022-Testing-Guide.md`.
- [ ] Ask before commit, push and PR.

## 5. Test Plan

Coverage target: above 90 % on new and changed code (CLAUDE.md §5.4).

| Level | Case | Maps to |
|---|---|---|
| Unit — `DeliveryChoiceServiceTest` | Pay at Pickup accepted when the listing allows it; refused with `ERROR_SELLER_DISABLED_PAY_AT_PICKUP` when not; Pay Now always accepted; delivery mode never carries a payment option | AC1, VR1, EC4 |
| Unit — `DeliveryOptionsServiceTest` | `payAtPickup.available` true with `WARNING_NO_PLATFORM_PROTECTION`; false with the reason; delivery options unchanged | AC1, error scenarios |
| Unit — `CheckoutLinePlannerTest` | Pickup line kept as `PAY_AT_PICKUP` (no longer refused); seller switched off after the choice → refused; Pay Now line unchanged; amounts: grand total excludes pickup lines | AC2, AC3, VR1, VR3 |
| Unit — `CheckoutServiceTest` | Totals for pay-now only, pickup only, mixed; `pay_at_pickup_total` stored | VR2, VR3 |
| Unit — `CheckoutPaymentServiceTest` | Pickup-only checkout → `ERROR_CHECKOUT_NOTHING_TO_PAY`; mixed charges only Pay Now lines | AC3 |
| Unit — `CheckoutConfirmServiceTest` | Confirm pickup-only → committed and ordered; repeat is idempotent; Pay Now line present → `ERROR_CHECKOUT_PAYMENT_REQUIRED`; after the deadline → `ERROR_PAYMENT_TIMEOUT`; closed / other buyer; one line failing is retried by recovery | AC3, EC1 |
| Unit — `OrderCreationServiceTest` | Pickup: no escrow, no fee call, no payment id, status `SHIPPING_MODE_SELECTED`, `payment_option = PAY_AT_PICKUP`, agreement consumed, listing ordered, shipment `SHIPPING_NOT_REQUIRED`; Pay Now unchanged | AC3, VR3, VR4 |
| Unit — `OrderHistoryReplayTest` | Pickup replay has no payment steps and every step passes the machine | AC3 |
| Unit — `CheckoutRecoveryServiceTest`, `CheckoutOutcomeServiceTest` | Pickup line failing 5 times → `DROPPED`, no refund call; checkout `PARTIALLY_FULFILLED`; confirmed pickup-only checkout closes `PAID` | EC edge flows |
| Unit — `PayAtPickupNoShowServiceTest` | Due order cancelled, listing back to `PUBLISHED`, both notified; not yet due, handed over, other payment option, delivery mode → untouched; hold-hours setting respected; race with hand-over | EC1 (G11) |
| Unit — state machines | `ORDER`: `CANCEL_PICKUP_NO_SHOW` only from `SHIPPING_MODE_SELECTED`; `LISTING`: `RELEASE_ORDER`; `CHECKOUT`: committed pickup checkout transitions | — |
| Unit — listing | Switch saved on create and edit, default false, minor edit with no review, in the edit history, ignored for non-goods | seller toggle, VR1 |
| Unit — notifications | Pickup `NEW_ORDER` / `ORDER_PLACED` wording, `ORDER_PICKUP_CANCELLED`, Hindi texts present, push policy rows | AC3 |
| Controller | `POST /checkouts/{id}/confirm` auth, 200, error mapping for each code; listing details with the new field | AC3 |
| Integration (Testcontainers) — `CheckoutFlowIntegrationTest` | Pickup-only checkout end to end: confirm → order without escrow or ledger rows, listing `ORDER_CREATED`, cart line removed, seller sees the card in Incoming Orders; mixed checkout: pay online → one escrow order and one pickup order, payment amount = Pay Now total; mixed with failed payment → no orders, cart intact; late payment on mixed → refund, no pickup order; seller switch off blocks the choice and the start; V55 migration against the existing data (no existing rows break the new checks) | AC1–AC3, VR1–VR3 |
| Integration — no-show | Order older than 48 hours cancelled by the job, listing buyable and searchable again | G11 |
| Mobile — providers and models | `SelfPickupOffer.payAtPickup` parsing; `readyForCheckout` with pickup lines; checkout totals and `isPickupOnly`; notifier `confirm()` success and each refusal | AC1, AC3 |
| Mobile — widgets | `DeliveryScreen` hides Pay at Pickup when not offered and shows banner when chosen; review view groups lines, banner, button label per case; confirmation text; listing switch on the details screen; English and Hindi texts; accessibility labels | AC1, AC3, Flutter notes |

## 6. Validation Checklist

Acceptance criteria
- [ ] AC1 After choosing self-pickup the buyer sees Pay Now and Pay at Pickup; Pay at Pickup only when the seller enabled it, with the "not protected by escrow" banner.
- [ ] AC2 Pay Now still pays through the gateway, is held in escrow and the seller is notified (regression of US-021 in a mixed checkout).
- [ ] AC3 Pay at Pickup: no payment created, order exists with no escrow, the seller is notified (pickup message), buyer status is "Pending Pickup Payment".

Edge cases
- [ ] Buyer does not show up: the order is cancelled after 48 hours and the item is for sale again (G11).
- [ ] Seller refuses to hand over / quality dispute: nothing refundable is promised; the order shows it is not protected; handled by Sprint 7 and 8 stories (documented, not built).
- [ ] Buyer changes mind to escrow: possible only before the order exists, by changing the cart line; a line changed to Pay Now checks out normally.

Validation rules
- [ ] The seller must enable Pay at Pickup (listing switch, default off); disabled → `ERROR_SELLER_DISABLED_PAY_AT_PICKUP` at the choice and at checkout start.
- [ ] Pay Now follows the escrow rules unchanged.
- [ ] No platform fee is calculated or stored for a Pay at Pickup order.
- [ ] No refund path is created for Pay at Pickup; a failed pickup line is `DROPPED`, never refunded.

Error scenarios
- [ ] `ERROR_SELLER_DISABLED_PAY_AT_PICKUP` "Seller requires advance payment" and `WARNING_NO_PLATFORM_PROTECTION` "Pay at Pickup is not protected by escrow" shown with the exact texts, English and Hindi.

Quality gates
- [ ] Build, Checkstyle and SonarQube clean; coverage above 90 % on new and changed code; `flutter analyze` and tests clean.
- [ ] Order creation stays atomic per line; the pickup order has no `escrow_accounts`, `escrow_ledger` or `payments` rows (asserted in an integration test).
- [ ] The migration runs on a database that already has V53 data and orders; no existing listing becomes Pay-at-Pickup-enabled.
- [ ] No money amounts or personal data in logs; only ids.
- [ ] LLD, `Sprint-plan.md`, `user-stories.md`, HLD, US-020 and US-021 testing guides updated; US-022 manual testing guide written.

## 7. Open Gaps / Questions

**Decision (2026-11-30, product owner): G1 to G12 are all agreed as proposed below.** Two follow-ups stay open for implementation: the wording of the new error and notification texts (G7, G8) and the Hindi review (G11). G1 is checked again when the branch is cut.

| # | Gap | Proposal |
|---|---|---|
| G1 | **Migration number and a broken `main`.** `main` has two `V53` files; `fix/flyway-v53-duplicate` (renumbers checkouts to `V54`) is not merged, and the US-031 plan also uses `V54`. | Merge that fix before cutting this branch; take the next free number at that moment (`V55` today, `V56` if US-031 lands first). |
| G2 | **What "paid" means for a pickup-only checkout.** Nearly every checkout rule (cancel, expire, line ordering, outcome) tests `paid_at`. | Reuse `paid_at` as "committed" (set when the money arrived **or** a pickup-only checkout was confirmed) and document it; the alternative is a new `confirmed_at` column and updating every `isPaid()` check. Proposal keeps the change small. |
| G3 | **Where the seller switch is offered.** LLD says "goods only, like Buy Now". Whole vehicles are self-pickup only (taxonomy update 2026-10-25) and Real Estate never reaches the cart. | Show the switch wherever "Allow Buy Now" is shown (priced goods and vehicles, not Real Estate); store `false` otherwise. |
| G4 | **Seller switches it off after buyers chose it.** | Existing orders are untouched. A cart line gets a problem flag and must be changed; a checkout already started stands (the price agreement is held for the window), so no re-check at confirm. |
| G5 | **`ERROR_CHECKOUT_PICKUP_PAYMENT` becomes dead** (US-021 G3 introduced it as a placeholder, E.8 row 13). | Remove it from backend and mobile (code, text, tests) and record it in the LLD as superseded. |
| G6 | **A Pay at Pickup line that cannot be ordered** (5 failed tries). Nothing was paid, so "refunded" is wrong, and `FAILED` is not final today. | New final line status `DROPPED` (migration), line stays in the cart, buyer gets a message "We could not place your order for {item}. It is still in your cart"; checkout `PARTIALLY_FULFILLED`. |
| G7 | **New error codes** the LLD does not list: `ERROR_CHECKOUT_NOTHING_TO_PAY` (409, payment asked for a pickup-only checkout) and `ERROR_CHECKOUT_PAYMENT_REQUIRED` (409, confirm asked for a checkout with a Pay Now line). | Add both with texts "Nothing to pay online. Confirm your order instead" and "This checkout needs an online payment". English and Hindi. **Texts need your approval.** |
| G8 | **"Seller is notified of the pickup appointment"** — there is no appointment, slot or pickup hours (G6 of Sprint 5). | The seller's `NEW_ORDER` message says the buyer will collect and pay at pickup; the order card already offers View Pickup Details and Mark Handed Over. No scheduling is built. Wording to be approved. |
| G9 | **Acknowledging the warning.** LLD: "the buyer acknowledged the warning". The line already stores the Pay at Pickup terms version (`PICKUP_PAY_AT_PICKUP-1`) through the terms checkbox. | No extra request field: the banner plus the existing terms checkbox are the acknowledgment; `WARNING_NO_PLATFORM_PROTECTION` is returned in the options and shown again in checkout. |
| G10 | **Cancelling after 48 hours reaches outside this story** (G11 is confirmed, but it needs a new order transition, a listing release `ORDER_CREATED → PUBLISHED` and a job). The consumed price agreement is not restored, so the buyer must negotiate again. | Build it here as designed in step 6; the seller's Reject (US-059) and disputes stay in Sprint 7 and 8. If you prefer, split step 6 into its own story and ship US-022 without the job (the item then stays held until someone acts). |
| G11 | **Hindi texts** for every new notification, error and screen need native review (same handling as US-020/US-021). | Drafted in the PR for review. |
| G12 | **US-031 (delivery confirmation) is on an unmerged branch** and assumes Pay at Pickup orders exist (`EscrowHoldPort` false when no escrow, "Confirm Item Received"). | Order of merge does not block US-022; run its integration test with a pickup order once both are on `main`. |

**Status:** Approved (G1 to G12 agreed and plan approved by the user 2026-11-30)

## 8. Implementation outcome (2026-12-01)

All steps of section 4 are implemented in backend (`feature/US-022-pay-at-pickup`, migration **`V56__pay_at_pickup.sql`**: `main` already had `V55__delivery_confirmation.sql` from US-031 once `fix/flyway-v53-duplicate` and US-031 were merged, so G1 resolved to `V56`) and mobile (same branch name), with the tests of section 5. The deviations from this plan are recorded in [Sprint-5 LLD F.3](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#f3-as-built-2026-12-01-us-022); the ones that change what the plan said:

- **Step 1:** the partial index is `idx_orders_pickup_no_show`; the existing `idx_checkout_lines_pending` already covers `PENDING` and `FAILED`, so it is not recreated.
- **Step 2:** `CartListingAdapter` reads `pay_at_pickup_enabled` from `ListingRepository` (the negotiation module's `ListingFactsPort` is left alone); `CartListing` keeps its 8-argument constructor.
- **Step 3:** a cart line whose seller switched Pay at Pickup off is shown **without** a delivery choice and with the problem `ERROR_SELLER_DISABLED_PAY_AT_PICKUP` (instead of a flag next to the old choice), so the app asks the buyer to choose again.
- **Step 4:** dropping a Pay at Pickup line after 5 failures is done in `CheckoutRefundService.refundLine` (which the recovery job already calls), not in `CheckoutRecoveryService`; `CheckoutLineStatus.isLost()` makes the checkout `PARTIALLY_FULFILLED`. A new metric pair `checkout.confirmed` and `checkout.line_dropped`.
- **Step 5:** `OrderCreatedEvent` carries `paymentOption` (`isPayAtPickup()`); `CreateOrderCommand` requires a payment id only for a Pay Now line.
- **Step 6:** `OrderRepository.findIdsWaitingForHandOver` finds the due orders; the job interval is `valuex.order.job.pickup-no-show-interval-ms`. `ListingEventNotificationListener` no longer sends "Your listing is published" when a listing goes `ORDER_CREATED -> PUBLISHED`.
- **Step 7:** `NEW_ORDER` and `ORDER_PLACED` keep their event types and add the param `paymentOption` (the app words them differently); only `ORDER_LINE_DROPPED` and `ORDER_PICKUP_CANCELLED` are new event types, with push policy rows and Hindi push copy.
- **Step 8 (mobile):** `Checkout` gains `isPickupOnly`, `hasPayAtPickup` and `droppedLines` (no separate `payNowTotal`: the summary's `grandTotal` already is what is paid online); `CheckoutTotals` shows "Pay now" and "Pay at pickup" rows when something is paid at pickup.
- **Tests:** the existing assertions of the US-020 and US-021 behaviour that changed (a Pay at Pickup line refused at checkout, `needsPayNow`, the single `Switch` on the listing form) were updated.
- **Known test-environment notes:** the Testcontainers tests need `-Duser.timezone=UTC` on Windows (`Asia/Calcutta` is not a PostgreSQL time zone); `ShiprocketDeliveryIntegrationTest.shouldStoreAWebhookEventOnceApplyItAndAnswerOkForAnUnknownAwb` failed once in the full run and passes alone (a pre-existing flaky test, not touched by this story); the mobile accessibility contrast tests fail on a clean `main` in this environment as well.

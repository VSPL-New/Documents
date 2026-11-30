# US-031 Implementation Plan: Delivery Confirmation via In-App Button

## 1. Header

| Field | Value |
|---|---|
| Story | US-031: Delivery Confirmation via In-App Button |
| Sprint | Sprint 6, Shipping & Delivery (goal: enable the fulfilment workflow) |
| Story points | 3 |
| Repos | valuex-backend, valuex-mobile |
| Dependency | US-030 (built 2026-11-30; PRs backend #108, mobile #95 and Documents #317 still open) |
| Blocks | US-024 (payment release listens to `OrderCompletedEvent`), then US-085 |
| LLD | [Sprint-6-Shipping-Delivery-LLD.md, Part J](../LLD/Sprint-6-Shipping-Delivery-LLD.md#part-j---us-031-delivery-confirmation-via-in-app-button), plus I.7 (US-030 as built), K.3 (boundary with US-024), 0.4 and 0.5 |
| Branches | `feature/US-031-delivery-confirmation` in valuex-backend and valuex-mobile, from `main` once US-030 is merged (or stacked on `feature/US-030-buyer-receipt-proof` if it is not, then rebased) |

## 2. Story Recap

**As a** buyer **I want to** confirm delivery via an in-app button **so that** the seller gets paid and the transaction completes.

**Acceptance criteria**
- AC1: Given I have received and inspected the item, when I tap "Item Received", then I see the prompt "Confirm item received in good condition?"
- AC2: When I confirm, the order status changes to "Completed".
- AC3: Escrow releases the payment to the seller. *(Started by this story through `OrderCompletedEvent`; the release itself is US-024, see G6.)*
- AC4: I can now rate the seller, and the seller can rate me. *(Ratings are Sprint 8; see G7.)*

**Edge cases:**
- EC1: Buyer taps by mistake.
- EC2: Buyer confirms but the item is damaged (realised late).
- EC3: Self-pickup buyer forgets to confirm.
- EC4: Auto-release triggers before manual confirmation.

**Validation rules:**
- VR1: One-time action (cannot undo).
- VR2: Confirmation triggers payment release within 24 hours.
- VR3: Auto-confirmation after 7 days if no action.
- VR4: Confirmation disables the dispute option for quality issues.

**Error scenarios:**
- `WARNING_CANNOT_UNDO`: "Once confirmed, you cannot dispute quality"
- `ERROR_ALREADY_CONFIRMED`: "Item already confirmed"

## 3. Design Reference

**LLD sections used:**
- **J.1 to J.6:** this story.
- **I.7:** US-030 as built. It provides `confirm_by`, `idx_orders_confirm_due`, the buyer proofs, `ReceiptService`/`ReceiptViewResponse`, the tracking action `CONFIRM_RECEIPT`, and its hand-offs to US-031.
- **K.3:** `EscrowReleaseService` listens to `OrderCompletedEvent` (US-024). It is not built here.
- **0.4, 0.5:** codes `WARNING_CANNOT_UNDO`, `ERROR_ALREADY_CONFIRMED` (409), `ERROR_DISPUTE_PENDING` (409); events `OrderCompletedEvent`; notifications `ORDER_AUTO_CONFIRMED`.

**Key design decisions:**

1. **Confirmation endpoint.** `POST /api/v1/orders/{orderId}/confirm-receipt`, with header `Idempotency-Key` and body `{ "confirmed": true }`. It calls `OrderConfirmationService.confirm(buyerId, orderId, key)` in one transaction, with the order row locked. The moves by current state (J.2):

   | Current state | Moves |
   |---|---|
   | `BUYER_PROOF_PENDING` | `UPLOAD_BUYER_PROOF` (note `no photos`), then `CONFIRM` → `COMPLETED` |
   | `BUYER_CONFIRMATION_PENDING` | `CONFIRM` → `COMPLETED` |
   | `SHIPPING_MODE_SELECTED` with `SELF_PICKUP` | `HANDED_OVER` (actor buyer), `REQUEST_BUYER_PROOF`, `UPLOAD_BUYER_PROOF`, `CONFIRM` |
   | `COMPLETED` | Same key: 200 with the same body. Otherwise `ERROR_ALREADY_CONFIRMED` 409 |
   | `DISPUTE_RAISED`, or escrow on `ADMIN_HOLD` | `ERROR_DISPUTE_PENDING` 409 |
   | Any other state | `ERROR_ORDER_ACTION_NOT_ALLOWED` 409 |

2. **On success:**
   - the buyer's draft proofs are submitted (frozen; `OrderProof.submit`);
   - `OrderCompletedEvent(orderId, paymentOption, confirmedBy=BUYER)` is published after commit;
   - the seller is notified "{buyer} confirmed receipt";
   - the response carries `actions: ["RATE_SELLER"]`. `RATE_SELLER` opens "coming soon" until Sprint 8.
3. **Auto-confirmation.** `OrderAutoConfirmJob` runs every 15 minutes, using `SKIP LOCKED` on `idx_orders_confirm_due`.
   - It picks orders in the two receipt states with `confirm_by < now`, excluding disputes and escrow `ADMIN_HOLD`.
   - It applies the same moves as the endpoint, with actor system and note `auto`.
   - It publishes `OrderCompletedEvent(confirmedBy=SYSTEM)` and sends `ORDER_AUTO_CONFIRMED` to both parties (`AUTO_RELEASE_NOTIFICATION`).
   - A reminder `RECEIPT_CONFIRM_REMINDER` goes to the buyer 48 hours before `confirm_by` (Proposed in the LLD; G4).
4. **Race between the job and the endpoint.** Both lock the same order row. The loser sees `COMPLETED`, so the endpoint answers `ERROR_ALREADY_CONFIRMED` and the job skips. There is only one completion and one event (J.4).
5. **Mobile.** `ConfirmReceiptDialog` has two steps:
   - step 1: "Confirm item received in good condition?";
   - step 2: the `WARNING_CANNOT_UNDO` text.

   It is opened from `ReceiptScreen`'s button, which replaces the US-030 "coming soon". Success shows "Thanks! The seller will be paid" and the rating card (coming soon).

## 4. Implementation Steps

### 4.0 Workflow (CLAUDE.md §5)
- [x] Create `feature/US-031-delivery-confirmation` in valuex-backend and valuex-mobile from up-to-date `main` after US-030 merges (rebase on `main`). Work in new worktrees, as for US-030.
- [x] Follow `Documents/CODING_STANDARDS.md`.

### 4.1 Database (valuex-backend)
- [x] `V54__delivery_confirmation.sql`:
  - `orders.completed_at TIMESTAMPTZ` and `orders.confirmed_by VARCHAR(10)` (`BUYER` | `SYSTEM`, CHECK), recorded on completion (G3);
  - `orders.confirm_idempotency_key VARCHAR(64)`: the key of the confirmation that completed the order (G1);
  - `orders.confirm_reminded_at TIMESTAMPTZ`: the reminder's "once" marker (G4).

### 4.2 Backend: order domain
- [x] `OrderStateMachine`: constant `CONFIRM`, replacing the string literal.
- [x] `Order`: fields above and `complete(Instant at, ConfirmedBy by, String key)`.
- [x] `order.domain.ConfirmedBy` enum (`BUYER`, `SYSTEM`).
- [x] `order.domain.OrderCompletedEvent(orderId, orderNumber, buyerId, sellerId, paymentOption, confirmedBy, completedAt)`, extending `DomainEvent` (HLD `OrderCompleted`).
- [x] `OrderErrors`: `ALREADY_CONFIRMED = "ERROR_ALREADY_CONFIRMED"`, `DISPUTE_PENDING = "ERROR_DISPUTE_PENDING"`.

### 4.3 Backend: escrow hold port
- [x] `order.application.port.EscrowHoldPort`: `boolean onHold(UUID orderId)`. It is true when the order's escrow account is `ADMIN_HOLD`, and false when there is no escrow (Pay at Pickup).
- [x] Implemented in `escrow.infrastructure.order.EscrowHoldAdapter` (reads `EscrowAccountRepository`), the same pattern as `ShipmentTrackingAdapter`.

### 4.4 Backend: confirmation service and API
- [x] `order.application.service.OrderConfirmationService`:
  - `confirm(UUID buyerId, UUID orderId, String idempotencyKey)`;
  - `autoConfirm(UUID orderId)`, used by the job.

  They share a private `completeLocked(order, actor, note)` that runs the J.2 moves per state, submits the buyer's draft proofs and calls `order.complete(...)`. The event is published inside the transaction and delivered after commit.
- [x] The service owns the rules table in 3.1:
  - a missing `Idempotency-Key` is accepted, but a repeat then answers `ERROR_ALREADY_CONFIRMED` (G1);
  - a key over 64 characters answers `ERROR_VALIDATION` 400.
- [x] Response: `ReceiptViewResponse` of US-030, re-read after commit, with `actions: ["RATE_SELLER"]` once completed (G2). `ReceiptService.view` returns that action for a completed order instead of `[]`.
- [x] `order.api.ReceiptController`: `POST /api/v1/orders/{orderId}/confirm-receipt`. It reads `@RequestHeader(value = "Idempotency-Key", required = false)` and validates the body `ConfirmReceiptRequest(@AssertTrue boolean confirmed)`. OpenAPI lists the refusals.
- [x] Metrics: `buyer.orders.confirm{result}` (`completed`, `repeat`, `already`, `dispute`, `refused`) and `order.auto_confirmed` (LLD M.2).

### 4.5 Backend: auto-confirmation job
- [x] `order.infrastructure.persistence.OrderConfirmDueQueryRepository`:
  - `lockDue(Instant now, int limit)`: native SQL on `idx_orders_confirm_due`, `FOR UPDATE SKIP LOCKED`;
  - `lockReminderDue(Instant now, int limit)`: `confirm_by` within 48 hours and `confirm_reminded_at IS NULL`.
- [x] `order.application.service.OrderAutoConfirmService`:
  - per due order, in its own transaction: skip if the escrow is on hold (`EscrowHoldPort`), else `autoConfirm`;
  - reminders: set `confirm_reminded_at` and publish `ReceiptReminderDueEvent`.
- [x] `order.application.service.OrderAutoConfirmJob`, following the `PickupSlaJob` pattern:
  - `@Scheduled(fixedDelayString = "${valuex.order.job.auto-confirm-interval-ms:900000}")`, batch of 100;
  - property in `ValuexProperties`.

### 4.6 Backend: notifications
- [x] `notification.application.listener.OrderConfirmationNotificationListener`, after commit, on `OrderCompletedEvent`. It follows the `TrackingNotificationListener` pattern:
  - `confirmedBy=BUYER`: `ORDER_CONFIRMED` to the seller, "Item received / {buyer} confirmed receipt of {orderNumber}" (G5);
  - `confirmedBy=SYSTEM`: `ORDER_AUTO_CONFIRMED` to buyer and seller with the `AUTO_RELEASE_NOTIFICATION` text (G6).
- [x] On `ReceiptReminderDueEvent`: `RECEIPT_CONFIRM_REMINDER` to the buyer, "Confirm your item / {hours} hours left to confirm or report a problem", deep link `/orders/{id}/receipt`.
- [x] `PushPolicy` and `PushCopy` rows for the three types (channel `orders`), in English and Hindi.

### 4.7 Backend: US-030 hand-offs (LLD I.7)
- [x] Freeze the buyer proofs on completion (4.4).
- [x] Retention (D.7 hand-off, G8):
  - add `OrderEvidencePort.retain(Collection<UUID> mediaIds, Instant until)`;
  - on completion, set `media_assets.retention_until` to completion + 2 years for both parties' proofs.
- [x] Tracking: `CONFIRM_RECEIPT` disappears after completion. This already happens, since the receipt states are left.

### 4.8 Mobile (valuex-mobile, `features/order`)
- [x] `ReceiptRepository.confirm(String orderId, String idempotencyKey)`, in the impl (header `Idempotency-Key`) and in the sample repository, which completes the sample order.
- [x] `ReceiptController.confirm()`:
  - keeps one key per attempt (`uuid` v4), created when the dialog opens and reused on a network retry;
  - maps errors: `ERROR_ALREADY_CONFIRMED` reloads and shows "Item already confirmed"; `ERROR_DISPUTE_PENDING` shows "Cannot release payment during active dispute".
- [x] `presentation/receipt/confirm_receipt_dialog.dart`, `ConfirmReceiptDialog`:
  - step 1, "Confirm item received in good condition?", with **Cancel** and **Yes, continue**;
  - step 2, the `WARNING_CANNOT_UNDO` text "Once confirmed, you cannot dispute quality", with **Back** and **Confirm**;
  - a loading state on Confirm.
- [x] `ReceiptScreen`:
  - **Confirm & Release Payment** (or **Confirm Item Received** for Pay at Pickup) opens the dialog instead of "coming soon";
  - on success, shows the completed view with "Thanks! The seller will be paid" (not for Pay at Pickup: "Thanks! The order is complete") and a rating card **Rate the seller** that shows "coming soon";
  - "Report a problem" disappears (already true when `actions` has no `REPORT_PROBLEM`).
- [x] Notifications: text in English and Hindi for `ORDER_CONFIRMED`, `ORDER_AUTO_CONFIRMED` and `RECEIPT_CONFIRM_REMINDER`.
  - Deep links: the reminder opens `/orders/{id}/receipt`; `ORDER_AUTO_CONFIRMED` opens it for the buyer.
  - The seller's two messages open Incoming Orders (no seller order details until US-023).
  - `RECEIPT_` and `ORDER_` are already Orders-tab prefixes.
- [x] l10n: all new strings in the English and Hindi ARB files. The dialog is accessible: focus order, 48 dp, 200% text.

### 4.9 Final steps (CLAUDE.md §5)
- [x] Backend: `mvn clean verify` (JaCoCo above 90% on new and changed code), Checkstyle, SonarQube; fix every issue.
- [x] Mobile: `flutter analyze --no-pub`, `dart format` **only after** `.dart_tool/package_config.json` is in place (US-030 lesson), `flutter test --coverage --dart-define=SKIP_PIXEL_CONTRAST=true`.
- [x] Tally against Section 6; fix any gaps.
- [x] Testing guide `Documents/Manual Testing Guides/US-031-Testing-Guide.md`.
- [x] Docs:
  - LLD "J.7 As built" and the Part 0 rows;
  - the `Sprint-plan.md` row and the `user-stories.md` built note;
  - the US-030 guide's "Not testable yet" rows;
  - HLD 03 (the new `orders` columns).
- [x] Ask the user before commit, push and pull requests.

## 5. Test Plan

### Backend unit (JUnit 5 and Mockito)
| Test class | Cases | Covers |
|---|---|---|
| `OrderConfirmationServiceTest` | each row of J.2's table:<br>• proof pending (with note `no photos`)<br>• confirmation pending<br>• self-pickup before the hand-over (Pay at Pickup too)<br>• completed with the same key, another key, and no key<br>• dispute raised<br>• escrow on hold<br>• any other state<br>• another buyer → 404<br><br>also: drafts submitted; `complete` fields; event payload; key over 64 → 400; metrics | AC1–AC3, VR1, EC1, EC4, errors |
| `OrderAutoConfirmServiceTest` | due order completed with actor system, note `auto`, `confirmedBy=SYSTEM`; escrow on hold skipped; order completed meanwhile skipped; reminder once, not after completion | VR3, EC3, EC4 |
| `OrderAutoConfirmJobTest` | batches until fewer than the batch size; one failure does not stop the batch | VR3 |
| `EscrowHoldAdapterTest` | `ADMIN_HOLD` true; held false; no escrow false | errors |
| `OrderConfirmationNotificationListenerTest` | seller message on a buyer confirmation; both on auto; reminder; dedupe keys; failure logged, not thrown | AC3, VR3 |
| `ReceiptControllerTest` (extended) | confirm with and without the header; `confirmed: false` → 400 | API |
| `ReceiptServiceTest` (extended) | a completed order's actions are `["RATE_SELLER"]` | AC4 |
| `OrderEvidenceAdapterTest` (extended) | `retain` sets `retention_until` on evidence only | G8 |
| Push policy and copy tests | the three new types | — |

### Backend integration (Testcontainers)
- **Delivery path:** delivered, one photo, confirm.
  - Order `COMPLETED`, `completed_at` and `confirmed_by` set.
  - History `UPLOAD_BUYER_PROOF:BUYER`, `CONFIRM:BUYER`.
  - Proofs submitted; the trigger refuses deleting them.
  - One `OrderCompletedEvent`; seller notified.
  - The same key again → 200 with the same body; a new key → 409 `ERROR_ALREADY_CONFIRMED`.
- **No photos:** confirming straight from `BUYER_PROOF_PENDING` writes the `no photos` note.
- **Self-pickup confirmed by the buyer** before the seller's hand-over: four history rows, `COMPLETED`.
- **Escrow `ADMIN_HOLD`:** 409 `ERROR_DISPUTE_PENDING`, and the job skips the order.
- **Auto-confirmation:** `confirm_by` in the past → the job completes it; both notified. The reminder is sent once.
- **Race:** the job and the endpoint in parallel give one completion, one event, and the loser answers 409.

### Mobile (flutter_test, mocktail)
- **Repository:** the request carries the `Idempotency-Key` header and body; errors are mapped.
- **Controller:** the key is reused on retry; success moves the view to completed; already-confirmed reloads.
- **`ConfirmReceiptDialog`:**
  - both steps and their texts;
  - Cancel and Back;
  - the Confirm loading state;
  - accessibility at 200% text in Hindi.
- **`ReceiptScreen`:**
  - the button opens the dialog;
  - success view (escrow and Pay at Pickup texts);
  - the rating card shows "coming soon";
  - `ERROR_DISPUTE_PENDING` message.
- **Notifications:** text in both languages and the deep links for the three new types.

## 6. Validation Checklist

| Item | Where handled | Done |
|---|---|---|
| AC1: prompt "Confirm item received in good condition?" | 4.8 dialog step 1 | [x] |
| AC2: order becomes Completed | 4.4 | [x] |
| AC3: escrow releases payment | `OrderCompletedEvent` (4.4); release in US-024 (G6) | [x] |
| AC4: rate seller / be rated | `RATE_SELLER` action + rating card "coming soon" (G7) | [x] |
| EC1: tap by mistake | two-step dialog; still irreversible | [x] |
| EC2: damage noticed later | no reverse endpoint; support case (Sprint 11), shown in dialog text | [x] |
| EC3: self-pickup buyer forgets | `confirm_by` from hand-over (US-030) + auto job | [x] |
| EC4: auto-release before manual | row lock; loser `ERROR_ALREADY_CONFIRMED` | [x] |
| VR1: one-time action | no reverse; idempotent repeat | [x] |
| VR2: release within 24 hours | US-024 (`PAYOUT_SLA_HOURS`) | n/a |
| VR3: auto-confirm after 7 days | 4.5 | [x] |
| VR4: confirmation disables quality dispute | `REPORT_PROBLEM` gone after completion; Sprint 8 refuses quality disputes on `COMPLETED` | [x] |
| `WARNING_CANNOT_UNDO` text | dialog step 2 | [x] |
| `ERROR_ALREADY_CONFIRMED` 409 | 4.4 | [x] |
| `ERROR_DISPUTE_PENDING` 409 | 4.3, 4.4 | [x] |
| US-030 hand-offs: freeze photos, retention | 4.7 | [x] |
| Coverage above 90%, Checkstyle and Sonar clean, testing guide, docs | 4.9 | [x] |

## 7. Open Gaps / Questions

| # | Gap | Proposal |
|---|---|---|
| G1 | **`Idempotency-Key` has no existing support** in the backend, and the LLD gives no storage for it. | Store the key of the completing confirmation in `orders.confirm_idempotency_key`. The same key on a completed order answers 200 with the current receipt view; any other key, or none, answers `ERROR_ALREADY_CONFIRMED`. The header is optional; the app always sends it. |
| G2 | **The response is "the order detail"** (J.2), but US-023's order details screen is not built. | Return US-030's `ReceiptViewResponse` for the completed order, with `actions: ["RATE_SELLER"]`. US-023 can reuse it. |
| G3 | **No completion fields in the data model.** Without them, reporting and US-024 must read the history to know when and by whom an order completed. | Add `orders.completed_at` and `orders.confirmed_by` (4.1). |
| G4 | **The 48-hour reminder `RECEIPT_CONFIRM_REMINDER` is "Proposed"** in J.3, with no marker column. | Build it, with `orders.confirm_reminded_at` as the once-marker. |
| G5 | **The seller's "{buyer} confirmed receipt" message has no type name or full text** in the LLD (0.5 lists none). | Type `ORDER_CONFIRMED` (Orders tab by the `ORDER_` prefix), "Item received / {buyer} confirmed receipt of {orderNumber}". It opens Incoming Orders. |
| G6 | **The payment release is US-024, not yet built.** Until then a completed order's escrow stays `ESCROW_HELD`, so `ORDER_AUTO_CONFIRMED`'s story text "Payment auto-released due to no response" would be early. The button label "Confirm & Release Payment" says the same. | Keep the story texts (the release follows as soon as US-024 ships, through the event). Note it in the testing guide. |
| G7 | **Ratings are Sprint 8.** | `RATE_SELLER` action and a "Rate the seller" card that shows "coming soon". There is no seller-side rating entry in Sprint 6. |
| G8 | **Photo retention** (D.7 hand-off to "US-031 / US-024"): `media_assets.retention_until` = completion + 2 years, proposed and pending legal confirmation (LLD G16). | Set it here, on completion, for both parties' proofs, through a new `OrderEvidencePort.retain`. |
| G9 | **Seller seeing the buyer's photos after confirmation** (US-030 G6 hand-off) has no endpoint or screen: seller order details are US-023. | Defer to US-023 (and Sprint 8 disputes). US-031 only freezes the photos. |
| G10 | **Design:** the Make file may have the confirmation dialog and success screen. The US-030 screenshot showed only the main screen. | Use a standard `AlertDialog` in two steps, and the completed view of US-030 with the thank-you line and rating card. |
| G11 | **The dispute check** (J.2 "`DISPUTE_RAISED`"): the state exists, but nothing reaches it until Sprint 8. | Check the state anyway (cheap, and covered by a unit test). The escrow `ADMIN_HOLD` check is real now (US-091). |

**Decisions (2026-11-30):** G1–G11 agreed as proposed: the reminder is built (G4), the story texts stay (G6), and the confirmation uses a standard two-step `AlertDialog` (G10).

## 8. As Built (2026-11-30)

Branches `feature/US-031-delivery-confirmation` in valuex-backend, valuex-mobile and Documents. The details are in LLD J.7.

**Deviations from this plan, and why:**

| Plan | As built | Why |
|---|---|---|
| 4.1 `V54__delivery_confirmation.sql` | `V55__delivery_confirmation.sql` | `main` had two V53 migrations (US-030 receipt, US-021 checkouts). The fix renames checkouts to V54 in its own PR (valuex-backend #110, approved 2026-11-30), which also gives `BuyerReceiptIntegrationTest` orders a real checkout for US-021's foreign key. |
| 4.2 `OrderCompletedEvent` fields | `buyerName` added | The seller's `ORDER_CONFIRMED` text needs the buyer's name (G5). The service reads it through `OrderPartyDirectoryPort`. |
| 4.4 `ReceiptController` | Base path changed to `/api/v1/orders/{orderId}`; US-030 routes unchanged | `confirm-receipt` is not under `/receipt`. |
| 4.4 order of checks | `COMPLETED`, `DISPUTE_RAISED`, state allowed, then escrow hold | An order in transit with a hold answers "not allowed", not "dispute". |
| 4.5 `lockDue` with `SKIP LOCKED` per batch | Pages read without locks in `(confirm_by, id)` order, then each order locked with `FOR UPDATE SKIP LOCKED` in its own transaction | A held order never blocks the pages after it, and one failure never rolls back the others. |
| 4.5 reminder | Also skipped while the escrow is on hold | Asking the buyer to confirm an order they cannot confirm would mislead them. |
| J.2 self-pickup moves | `REQUEST_BUYER_PROOF` also by the buyer; `TrackingNotificationListener` skips the "Your item is delivered" message for a buyer-made move | The buyer is completing the order at that moment, so the message would be wrong. |
| 4.8 `ApiClient` | `post` gained a `headers` parameter | The `Idempotency-Key` header. |
| 4.8 controller key | `beginConfirm()` makes a new key per dialog, kept only after a network failure | "Reused on a network retry", while a fresh attempt after a refusal gets a new key. |

**Results:** see the US-031 testing guide (TC-016) and the pull requests.

---

**Status:** Approved (2026-11-30) · Built (2026-11-30)

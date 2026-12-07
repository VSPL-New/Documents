# US-024 Implementation Plan: Payment Release After Buyer Confirmation

## 1. Header

| Field | Value |
|---|---|
| Story | US-024: Payment Release After Buyer Confirmation |
| Sprint | Sprint 6, Shipping & Delivery (goal: enable the fulfilment workflow; exit criterion "Payment release mechanism working") |
| Story points | 5 |
| Repos | valuex-backend only (the Sprint 6 LLD lists no mobile work; the seller message and screens are US-085) |
| Dependency | US-031 (built 2026-11-30, merged: `OrderCompletedEvent`). LLD also names Sprint 5 escrow (US-091), fees (US-025) and payout methods (US-072); see Open Gaps G1 and G2 |
| Blocks | US-085 (seller payment release notification) |
| LLD | [Sprint-6-Shipping-Delivery-LLD.md, Part K](../LLD/Sprint-6-Shipping-Delivery-LLD.md#part-k---us-024-payment-release-after-buyer-confirmation); also Part J (J.2, J.3: the event and auto-confirmation), 0.4 to 0.5 (settings, errors, events); [Sprint-5-Cart-Checkout-Payments-LLD.md](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md) D.2a, D.4, D.5 (escrow as built), J.1 (fee), K.3 (payout methods) |
| Documents worktree | `C:\ValueX-Code\worktrees\US-024\Documents`, branch `docs/US-024-payment-release` (from `origin/main` 475a10c) |
| valuex-backend worktree | `C:\ValueX-Code\worktrees\US-024\valuex-backend`, branch `feature/US-024-payment-release` (from `origin/main` 41293c3) |

## 2. Story Recap

**As a** seller **I want** payment released after buyer confirms receipt **so that** I receive my money once the transaction completes.

**Acceptance criteria**
- AC1: Given the buyer received the item, when the buyer taps "Item Received" (delivery) or after self-pickup, then the buyer is prompted to upload proof images (optional). *(Built by US-030 and US-031.)*
- AC2: The buyer confirms item quality. *(US-031.)*
- AC3: When the buyer confirms, escrow releases payment to the seller. **(This story.)**
- AC4: The platform deducts fees. **(This story.)**
- AC5: The seller receives the net amount. **(This story.)**
- AC6: Both parties can rate each other. *(Sprint 8; US-031 shows "coming soon".)*

**Edge cases:** buyer does not confirm (delayed or forgot); buyer disputes quality before confirming; item damaged in transit; buyer confirms by mistake; auto-release timeout triggers.

**Validation rules:** manual confirmation within 7 days, auto-release after 7 days; buyer can upload proof images; seller cannot request early release; platform fee deducted before release; payment released within 24 hours of confirmation.

**Error scenarios:**
- `ERROR_DISPUTE_PENDING`: "Cannot release payment during active dispute"
- `ERROR_BANK_TRANSFER_FAILED`: "Payment release failed. Contact support"
- `AUTO_RELEASE_NOTIFICATION`: "Payment auto-released due to no response"

## 3. Design Reference

Key decisions from LLD Part K (and the Sprint 5 escrow as built, D.5):

- **Trigger:** `EscrowReleaseService` listens to `OrderCompletedEvent` after commit and works in its own transaction (K.3). Pay at Pickup orders have no escrow: nothing to do. A second event for the same order does nothing (idempotent).
- **No public release API:** release is internal. No seller endpoint (rule "seller cannot request early release"). The HLD `POST /api/v1/escrow/{id}/release` is not built; the deviation is recorded in HLD 02 section 4.11 and HLD 07 section 11.
- **Release flow (K.3):** lock the escrow account; `ADMIN_HOLD` stops it (`ERROR_DISPUTE_PENDING` logged plus a metric; it runs again when the hold is lifted, Sprint 8). Then `ESCROW_HELD` to `RELEASE_PENDING` (`REQUEST_RELEASE`); ledger `FEE`, `FEE_TAX`, `SHIPPING_CHARGE` and `RELEASE` (net). The fee is the one fixed at escrow creation (Sprint 5 J.1), never recalculated.
- **Payout row (K.2, K.3):** the seller's primary payout method with `effective_from <= now`. None: payout `ON_HOLD` (`hold_reason = NO_PAYOUT_METHOD`), notification `PAYOUT_METHOD_REQUIRED`, escrow stays `RELEASE_PENDING`. Otherwise `PENDING`, `next_try_at = now`. Then `EscrowProviderPort.release(...)` (the `internal` adapter records it), `RELEASE_PENDING` to `RELEASED_TO_SELLER`, and `EscrowReleasedEvent` (consumed by US-085 and US-071).
- **Payout transfer (K.4):** `PayoutJob` every 5 minutes with `SKIP LOCKED`: `PENDING` to `PROCESSING` through `PayoutTransferPort` (a `mock` adapter completes after a configured delay), then `PAID` (`PayoutCompletedEvent`). Failure: 3 retries after 1, 6 and 24 hours, then `FAILED`, `PayoutFailedEvent` (seller notification `ERROR_BANK_TRANSFER_FAILED`, admin alert, metric `payout.failed`). `expected_by` = initiation + 3 business days (Monday to Friday, no holidays, G17).
- **Data (K.2):** new table `payouts` (one per escrow, `escrow_id UNIQUE`; check `net = gross - fee - fee_tax`); `escrow_ledger.entry_type` gains `FEE_TAX` and `SHIPPING_CHARGE`. For a released order `DEPOSIT = FEE + FEE_TAX + SHIPPING_CHARGE + RELEASE`, monitored by `escrow.ledger_mismatch`.
- **24-hour rule (K.5):** release is immediate; the transfer starts at the next `PayoutJob` run; metric `payout.initiation_delay` with an alert above `PAYOUT_SLA_HOURS` (default 24, range 1 to 72).
- **`PendingPayoutPort`** (Sprint 5 K.3, G14) now answers from `payouts` (`ON_HOLD`, `PENDING`, `PROCESSING`).
- **Auto-release:** the 7-day auto-confirmation is US-031 (J.3); it publishes the same `OrderCompletedEvent`, so this story only needs the release. The auto message `AUTO_RELEASE_NOTIFICATION` is already sent by US-031 (`ORDER_AUTO_CONFIRMED`).

## 4. Implementation Steps

Layers: DB migration, backend (escrow module, with small ports in `order`/`notification`). Class names are from the LLD; packages follow the existing `com.valuex.escrow` layout (`application/port`, `application/service`, `domain`, `infrastructure/...`) and `Documents/CODING_STANDARDS.md`.

### 4.0 Setup
- [ ] Branch `feature/US-024-payment-release` is created from `origin/main` (done); re-check it is rebased on `origin/main` before coding.
- [ ] Resolve Open Gaps G1 to G4 with the user before step 4.2 (they change the design).

### 4.1 Database migration
- [ ] `V57__payouts.sql` (check the next free version at coding time, G9): table `payouts` and indexes `idx_payouts_due`, `idx_payouts_seller` exactly as LLD K.2 (including `chk_payouts_status`, `chk_payouts_net`).
- [ ] Same migration: replace `chk_escrow_ledger_type` so the entry types also include `FEE_TAX` and `SHIPPING_CHARGE`.
- [ ] Settings rows for `PAYOUT_SLA_HOURS` (24, range 1 to 72) in the existing settings table, following how `BUYER_CONFIRM_DAYS` was added (V53).
- [ ] Insert-only guard is not needed on `payouts` (it is updated); do not attach `forbid_ledger_change()`.

### 4.2 Backend: escrow domain and ledger
- [ ] `EscrowEntryType`: add `FEE_TAX` and `SHIPPING_CHARGE`.
- [ ] `EscrowLedgerRepository.balanceOf`: treat `FEE_TAX` and `SHIPPING_CHARGE` as outgoing (like `FEE`); keep `EscrowLedgerReconciliationService` expectations in step (released account balance 0).
- [ ] `EscrowService.transition` (`EscrowMove` line rules, D.5): accept `FEE_TAX` and `SHIPPING_CHARGE` lines on the `RELEASE` move and keep the rule that the lines add up exactly to the amount still held; otherwise `ERROR_ESCROW_AMOUNT`.
- [ ] `payouts` domain: `Payout` entity, `PayoutStatus` (`ON_HOLD`, `PENDING`, `PROCESSING`, `PAID`, `FAILED`), `PayoutRepository` (due query with `FOR UPDATE SKIP LOCKED`, by escrow id, by seller).

### 4.3 Backend: ports and adapters
- [ ] `EscrowProviderPort.release(ReleaseRequest)` returning `EscrowRelease` (provider, reference); implement in `InternalEscrowAdapter` (records only; no money moves outside the database).
- [ ] `PayoutTransferPort` with `transfer(PayoutInstruction(payoutId, method, netAmount, reference))` and a status check; `MockPayoutTransferAdapter` selected by configuration, completion delay configurable (`valuex.payout.provider=mock`, delay property).
- [ ] `PendingPayoutPort` implementation reading `payouts` (`ON_HOLD`, `PENDING`, `PROCESSING`); see G1 for where the port interface lives.
- [ ] `PrimaryPayoutMethodPort` (or the equivalent read of US-072's method) returning the primary active method with `effective_from <= now` and a masked snapshot (type and masked account, never the full number); see G1.

### 4.4 Backend: release service and events
- [ ] `EscrowReleaseService.release(orderId)` per K.3: Pay at Pickup returns; lock account; `ADMIN_HOLD` stops with log, metric and no state change; already released or not `ESCROW_HELD`/`RELEASE_PENDING` does nothing (idempotent); `REQUEST_RELEASE`; compute the lines from the escrow row (fee, fee tax) and `orders.shipping_amount`, net as the rest; create the payout row (`ON_HOLD` or `PENDING`); on `ON_HOLD` publish the `PAYOUT_METHOD_REQUIRED` notification event and stop; otherwise `release(...)` on the provider and the `RELEASE` move with all ledger lines in one move (G3).
- [ ] `OrderCompletedReleaseListener` (`@TransactionalEventListener(AFTER_COMMIT)`, `REQUIRES_NEW`) calling the service; log and count failures (`escrow.release{result}`: `released`, `on_hold_no_method`, `admin_hold`, `repeat`, `skipped_pay_at_pickup`, `failed`).
- [ ] Recovery for a lost event (G5): a sweep for completed orders whose escrow is still `ESCROW_HELD`, if approved.
- [ ] `EscrowReleasedEvent` (escrow id, order id, seller id, gross, fee, fee tax, shipping, net, payout id) for US-085 and US-071.
- [ ] Listener for `PayoutMethodActivatedEvent` (US-072): move that seller's `ON_HOLD` payouts to `PENDING` and complete their escrows (step 5), see G1.

### 4.5 Backend: payout transfer
- [ ] `PayoutJob` (`@Scheduled`, every 5 minutes, property `valuex.payout.job.interval-ms`, batch size property) calling `PayoutTransferService`: `PENDING` to `PROCESSING` (set `initiated_at`, `expected_by` = 3 business days by Monday to Friday, `provider_reference`); `PROCESSING` status check to `PAID` (`paid_at`, `PayoutCompletedEvent`) or failure.
- [ ] Failure handling: `attempts`, `next_try_at` at +1h, +6h, +24h; after the third retry `FAILED`, `failure_code`, `PayoutFailedEvent`, notification `ERROR_BANK_TRANSFER_FAILED` to the seller (English and Hindi `PushCopy`, `PushPolicy` row), admin alert as a log line and metric `payout.failed` (admin console is Sprint 10).
- [ ] Metric `payout.initiation_delay` (confirmation to initiation) with an alert threshold from `PAYOUT_SLA_HOURS`.
- [ ] One failed payout is logged and the run goes on (as in `OrderAutoConfirmJob`).

### 4.6 Backend: notifications
- [ ] `PAYOUT_METHOD_REQUIRED` (message from the LLD error table / US-072; `ERROR_NO_PAYOUT_METHOD`) and `ERROR_BANK_TRANSFER_FAILED` ("Payment release failed. Contact support") in `NotificationType`, `PushPolicy` (normal priority), `PushCopy` (English and Hindi), with per-order dedupe keys. Check what US-072/US-031 already added before creating them.
- [ ] No "payment released" message: that is US-085.

### 4.7 Docs (same branch set)
- [ ] LLD Sprint 6, Part K: add "K.7 As built" with deviations (migration number, ledger timing G3, ports).
- [ ] HLD 02 section 4.11 and HLD 07 section 11: record that there is no public release endpoint.
- [ ] `user-stories.md` built note for US-024 and `Sprint-plan.md` row; Sprint 5 LLD K.3/G14 note that `PendingPayoutPort` is now real; Sprint 6 LLD J hand-off "US-024" closed.
- [ ] `US-024-Testing-Guide.md` (manual testing, in `Documents/Manual Testing Guides/`).

## 5. Test Plan

Target: more than 90% line coverage on new and changed classes. Follow the layout of `EscrowServiceTest` and `EscrowLifecycleIntegrationTest`.

| Test | Covers |
|---|---|
| `EscrowReleaseServiceTest`: delivery order released; lines `FEE`, `FEE_TAX`, `SHIPPING_CHARGE`, `RELEASE` add up to the deposit (ledger sum rule) | AC3, AC4, AC5, VR "fee before release" |
| Fee taken from the escrow row, not recalculated after a fee-setting change | AC4 |
| Pay at Pickup order ignored | edge: no escrow |
| `ADMIN_HOLD` stops release, logs and counts `admin_hold`, state unchanged; release works after `RELEASE_HOLD` | `ERROR_DISPUTE_PENDING`, edge: dispute before confirming |
| Second `OrderCompletedEvent` does nothing (no second payout, no extra ledger rows) | idempotency |
| No payout method: payout `ON_HOLD`, escrow `RELEASE_PENDING`, `PAYOUT_METHOD_REQUIRED` sent; method activated later: payout `PENDING` and escrow `RELEASED_TO_SELLER` | no-method edge |
| Method with `effective_from` in the future is not used | Sprint 5 K.3 |
| `PayoutTransferServiceTest`: `PENDING` to `PROCESSING` to `PAID`; `expected_by` skips weekends | K.4 |
| Retry schedule 1h, 6h, 24h then `FAILED`; `PayoutFailedEvent`, `ERROR_BANK_TRANSFER_FAILED` notification, `payout.failed` metric | `ERROR_BANK_TRANSFER_FAILED` |
| `PayoutJob`: batch, `SKIP LOCKED`, one failure does not stop the run | robustness |
| `payout.initiation_delay` recorded; alert above `PAYOUT_SLA_HOURS` | VR 24 hours |
| `PendingPayoutPort` true for `ON_HOLD`, `PENDING`, `PROCESSING`; false for `PAID`, `FAILED` | Sprint 5 G14 |
| Reconciliation: released account balance 0, `escrow.ledger_mismatch` stays 0; `EscrowService` rejects release lines that do not add up | ledger integrity |
| Migration test: `chk_payouts_net`, unique `escrow_id`, new ledger types accepted | K.2 |
| No public release route exists (security/route test; seller token gets 404) | VR "seller cannot request early release" |
| Auto-release: `OrderAutoConfirmService` completion triggers the same release path (integration) | edge: auto-release timeout |
| Testcontainers `EscrowReleaseIntegrationTest`: confirmation to release to payout `PAID` with mock adapters, plus a failing-transfer variant | whole path |
| Listener runs after commit in its own transaction; a failure does not roll back the order completion | K.3 |

## 6. Validation Checklist

Tally before marking the story done:

- [ ] AC3: confirming (or auto-confirming) a delivery order moves escrow to `RELEASED_TO_SELLER`.
- [ ] AC4: fee and fee tax come from the escrow row; ledger `FEE`, `FEE_TAX`, `SHIPPING_CHARGE` written; no recalculation.
- [ ] AC5: net amount = item amount - fee - fee tax, stored on the payout and sent to the primary method.
- [ ] AC6 / AC1 / AC2: confirm they remain the US-030/US-031/Sprint 8 scope (nothing to build here).
- [ ] VR manual confirmation within 7 days and auto-release after 7 days: only US-031's job triggers release; no change to the 7 days.
- [ ] VR seller cannot request early release: no seller endpoint, route test passes.
- [ ] VR fee before release: lines written in the same move as the release.
- [ ] VR release within 24 hours: payout starts at the next 5-minute job; `payout.initiation_delay` metric and alert exist.
- [ ] Edge: buyer does not confirm (J.3), dispute before confirming (admin hold blocks), damaged item (reported before confirming), confirm by mistake (irreversible), auto-release timeout: each has a test or a documented reference.
- [ ] `ERROR_DISPUTE_PENDING`, `ERROR_BANK_TRANSFER_FAILED`, `AUTO_RELEASE_NOTIFICATION` all reachable and tested.
- [ ] Missing payout method: funds wait, seller warned, released after activation.
- [ ] Idempotent on repeated event; safe under concurrent job instances.
- [ ] `escrow.ledger_mismatch` is 0 after every test path.
- [ ] Full account numbers never stored in `method_snapshot`, never logged.
- [ ] Build, checkstyle and SonarQube clean; coverage above 90%.
- [ ] LLD, HLD, `user-stories.md`, `Sprint-plan.md` and the testing guide updated.

## 7. Open Gaps / Questions

- **G1 (blocking, dependency not built):** the LLD assumes US-072 (payout methods) exists: table `payout_methods`, `PendingPayoutPort`, `PayoutMethodActivatedEvent`, the primary method with `effective_from`. None of these exists in `valuex-backend` (`origin/main`), and Sprint-plan shows US-072 without a built note. Options: (a) build US-072 first (recommended: Sprint 5, 5 SP, then this plan is as written); (b) in this story, add the ports plus a stub adapter that returns "no method" and a minimal `payouts` path, so every release sits `ON_HOLD` until US-072 lands. Needs a decision.
- **G2:** US-071 (`user_transactions` `SALE` and `FEE` rows) is also not built. Plan: publish `EscrowReleasedEvent` only; US-071 consumes it. Confirm.
- **G3 (LLD conflict):** K.3 step 3 writes the `FEE`, `FEE_TAX`, `SHIPPING_CHARGE` and `RELEASE` ledger lines at `REQUEST_RELEASE`, but Sprint 5 D.5 says the reconciliation expects the full amount while the state is `RELEASE_PENDING` and that a release's lines must be written in one move. With a payout `ON_HOLD` (escrow stays `RELEASE_PENDING`) the two do not fit. Proposed: `REQUEST_RELEASE` writes no lines; all lines are written by the `RELEASE` move (step 5), so no committed state has a wrong balance. Confirm.
- **G4:** "open dispute" in K.3 step 2: there is no dispute module before Sprint 8, so only `ADMIN_HOLD` and the order's `DISPUTE_RAISED` state are checked (the latter is already refused by US-031). Confirm that is enough for now.
- **G5:** the listener runs after commit; if the application stops between commit and release, the escrow stays `ESCROW_HELD` for a completed order and nothing retries. The LLD has no recovery. Proposed: a small sweep (in `PayoutJob` or its own job) that releases completed orders still `ESCROW_HELD`. Needs approval as an addition.
- **G6:** the `escrow.ledger` new types require changing the `EscrowService` line rules and reconciliation (Sprint 5 code, built 2026-11-30); this is in scope but touches existing code. Confirm.
- **G7:** `PayoutTransferPort` details (status check versus callback, mock delay default) are not specified. Proposed: polling status check, delay default 1 minute. Confirm.
- **G8:** retention of `payouts.method_snapshot` and the masked account format are not specified; proposed: same masking as US-072 (last 4 digits or masked UPI id). Confirm once US-072's format is known.
- **G9:** migration version `V57` may collide with other open branches; check `origin/main` before creating it.
- **G10:** `PAYOUT_METHOD_REQUIRED` text and `ERROR_NO_PAYOUT_METHOD` HTTP behaviour: the LLD names them but gives no copy; reuse US-072/US-072-era text if it exists, otherwise a product decision.

**Status:** Draft

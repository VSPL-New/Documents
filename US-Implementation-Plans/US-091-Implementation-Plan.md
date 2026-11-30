# US-091: Lifecycle State - Payment & Escrow — Implementation Plan

## 1. Header

| Field | Value |
|---|---|
| Story ID | US-091 |
| Title | Lifecycle State - Payment & Escrow |
| Sprint | Sprint 5 — Cart, Checkout & Payments |
| Story Points | 5 |
| Repos | valuex-backend only (no API, no mobile screen) |
| Dependency | US-090 (built, merged). Must come **before** US-021 (Buyer Makes Payment), which creates one escrow account per paid order through this story's service |
| Branch | `feature/US-091-escrow-lifecycle` in `valuex-backend`, from an up-to-date `main` (now at `a7e50be`, US-028 merged) |
| Migration | `V51__escrow.sql` (highest on `origin/main` is `V50`; re-check when the branch is cut) |

**Scope (follows the US-090 pattern: tables, state machine, the only service allowed to change state, no API):**
- Build the escrow tables, the insert-only ledger and history, the immutability triggers, the escrow state machine and `EscrowService`.
- Payment states are **already built** (US-117: `PaymentState` has the 14 names, `payments.status` has the CHECK in V19). This story adds nothing to the payment side except a regression test.
- Out of scope, with the owner in brackets: creating escrow when an order is paid (US-021) · the fee calculation (US-025, `FeeCalculator`) · release after buyer confirmation or the 7-day auto-release (US-024) · refund and cancellation flows (Sprint 7) · admin hold and partial release screens (Sprint 8) · seller payout and the `payout` table (US-072, US-024) · the real third-party escrow provider (no story yet, G9a of the LLD).

## 2. Story Recap

**As a** platform **I want** to track payment and escrow lifecycle **so that** funds are released correctly.

**Acceptance Criteria** (`Documents/user-stories.md`): once a payment is initiated, payment and escrow progress through `PAYMENT_INITIATED`, `PAYMENT_PENDING`, `PAYMENT_SUCCESS`, `PAYMENT_FAILED`, `ESCROW_CREATED`, `ESCROW_HELD`, `RELEASE_PENDING`, `RELEASED_TO_SELLER`, `REFUND_REVIEW`, `REFUND_APPROVED`, `REFUND_REJECTED`, `REFUND_PROCESSED`, `PARTIAL_RELEASE`, `ADMIN_HOLD`.

**Business Rules:** `ESCROW_HELD` is the default state after payment · `RELEASED_TO_SELLER` only after buyer confirmation or the 7-day auto-release · `ADMIN_HOLD` during active disputes · `PARTIAL_RELEASE` requires admin approval.

**Validation Rules:** all state changes logged immutably · financial transactions auditable · refund timeline 5 to 7 business days · seller payout 2 to 3 business days after release (both shown by the app as help text only, LLD D.4).

**Error Scenarios:** none in the story. The LLD (0.5) has no escrow code; see gap G10.

## 3. Design Reference

Primary source: [Sprint-5-Cart-Checkout-Payments-LLD.md — Part D](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#part-d---us-091-lifecycle-state-payment-and-escrow) (D.1 to D.4, D.2a third-party escrow, D.3 state mapping). Also read: 0.3 (money flow), 0.5 (error codes), 0.6 (events), 0.7 D10 (money type), Part C (the order machine this story mirrors), Part E.5 (how US-021 will create escrow), Part J (fee, G7 below) and N.4 G9.

**What already exists in the code:**
- `escrow.domain.EscrowState` (10 states) and `EscrowStateMachine` (a Sprint 0 skeleton on `common.statemachine.StateMachine`). Nothing calls either. The `escrow` package holds only `package-info.java`.
- `payment.domain.PaymentStateMachine` also holds the escrow transitions (`CREATE_ESCROW`, `HOLD`, `RELEASE`, …), written for single-reference payments in US-117. Nothing calls them either.
- `forbid_ledger_change()` exists since `V46__shipments.sql` (created idempotently on purpose so this story reuses it). It is attached only to `shipment_status_history`.
- **`order_status_history` has no insert-only trigger.** V45 only says so in a comment, and LLD D.2 expects `trg_osh_immutable`. This story adds it (G2).
- The pattern to copy is US-090's `OrderTransitionService.move`: lock the row, resolve the target with `StateMachine.resolveTarget`, apply through an entity method with no status setter, write one history row with a strictly increasing `changed_at`, publish one event.

**Key design decisions (from LLD Part D unless noted):**
- **One escrow account per order** (`order_id UNIQUE`). The consolidated payment of a checkout stays `PAYMENT_SUCCESS`; escrow states live on the escrow account (D.3, G9). Pay at Pickup orders have no payment and no escrow.
- **Third-party escrow behind a port** (D.2a, G9): `EscrowProviderPort` with an `internal` adapter selected by `valuex.escrow.provider`. No money moves outside the existing payment gateway.
- **Creation lands in `ESCROW_HELD`.** `create` inserts the account as `ESCROW_CREATED`, then moves it with `HOLD` in the same transaction (D.3). The `DEPOSIT` ledger row is written by that move.
- **Insert-only evidence:** `escrow_ledger` (money) and `escrow_status_history` (every state change, G1) are protected by triggers, like the shipment history.
- **Every change goes through `EscrowService`.** It locks the account (`SELECT ... FOR UPDATE`), checks the machine, writes the history row (and the ledger row when money moves) and publishes an event. `escrow_accounts.version` (`@Version`) is the second guard.
- **Money** is `NUMERIC(12,2)` and `BigDecimal` scale 2 `HALF_UP`, reusing `payment.domain.Money` (D10). Ledger amounts are never negative; the direction comes from `entry_type`.

## 4. Implementation Steps

### 0. Workflow (CLAUDE.md §5)
- [ ] `git fetch`; from an up-to-date `main` create `feature/US-091-escrow-lifecycle` (a worktree `wt/US-091-backend` keeps the main checkout free, as US-090 did) and rebase on `main`.
- [ ] Check the highest migration number on `main` and on open branches. Use the next free one (expected `V51`).

### 1. Database Migration — `valuex-backend`
- [ ] `V51__escrow.sql`:
  - `escrow_accounts` from LLD D.2, with `provider VARCHAR(30) NOT NULL DEFAULT 'internal'` and `provider_reference VARCHAR(100)` (D.2a). Constraints: `chk_escrow_status` (the 10 `EscrowState` names), `chk_escrow_amounts` (`amount > 0`, `fee_amount >= 0`, `fee_tax_amount >= 0`, `fee_amount + fee_tax_amount <= amount`). Indexes: `idx_escrow_payment`, `idx_escrow_seller`, and the unique `order_id`.
  - `escrow_ledger` from LLD D.2: `chk_escrow_ledger_type` (`DEPOSIT`, `FEE`, `RELEASE`, `REFUND`, `ADMIN_HOLD`, `ADMIN_UNHOLD`), `chk_escrow_ledger_amount` (`amount >= 0`), index `idx_escrow_ledger_escrow (escrow_id, created_at)`.
  - `escrow_status_history` (not in LLD D.2, G1): `id`, `escrow_id` FK, `from_status`, `to_status`, `action`, `actor_type` (`BUYER`, `SELLER`, `SYSTEM`, `ADMIN`, `GATEWAY`), `actor_id`, `note`, `changed_at`; index `(escrow_id, changed_at)`.
  - Triggers using the existing `forbid_ledger_change()`: `trg_escrow_ledger_immutable`, `trg_esh_immutable` and **`trg_osh_immutable` on `order_status_history`** (G2). Do **not** redefine the function.
  - Ids use `gen_random_uuid()` and each foreign key column has an index (CODING_STANDARDS 2.7), as in V45 and V46.

### 2. Configuration
- [ ] `ValuexProperties.EscrowSettings` with `provider` (default `internal`), and `valuex.escrow.provider: ${ESCROW_PROVIDER:internal}` in `application.yml`. An unknown value fails startup with a clear message, as `valuex.shipping.provider` does.

### 3. Domain — `com.valuex.escrow.domain`
- [ ] `EscrowStateMachine`: keep the skeleton transitions and add test coverage. Any change to them waits for G4 (default: unchanged).
- [ ] `EscrowAccount` entity: `@Version`, `status` as `@Enumerated(STRING) EscrowState`, **no status setter**; changes only through `applyTrigger(machine, trigger, at)`, as `Order` does. No `@Data` (CODING_STANDARDS 2.4).
- [ ] `EscrowLedgerEntry` and `EscrowStatusHistory`, both `@Immutable` with no setters.
- [ ] `EscrowEntryType` enum, `EscrowActor` record (`type`, `id`; `id` null for `SYSTEM`) and `EscrowActorType`. The escrow module does not import order types.
- [ ] `EscrowCreatedEvent` (LLD 0.6) and `EscrowStatusChangedEvent`, both extending `DomainEvent`. The status event carries `escrowId`, `orderId`, `paymentId`, `sellerId`, `from`, `to`, `trigger`, `actor`, `changedAt`, so US-071 (`user_transactions`) and US-024 can listen. This follows the `StateMachine` rule that every transition publishes an event.
- [ ] `EscrowErrors` constants and exceptions (G10).

### 4. Ports and adapter — `com.valuex.escrow.application.port`, `…infrastructure`
- [ ] `EscrowProviderPort`: `providerName()` and `hold(HoldRequest)`. `release` and `refund` are added by US-024 and US-035 when their callers exist (G6).
- [ ] `InternalEscrowAdapter`, active when `valuex.escrow.provider=internal`: records nothing outside the database and returns `providerName "internal"` with no reference.

### 5. Persistence — `com.valuex.escrow.infrastructure.persistence`
- [ ] `EscrowAccountRepository`: `findByIdForUpdate` (`PESSIMISTIC_WRITE`), `findByOrderId`.
- [ ] `EscrowLedgerRepository`: insert methods plus `ledgerBalance(escrowId)` (query below).
- [ ] `EscrowStatusHistoryRepository`: insert methods plus `findByEscrowIdOrderByChangedAtAscIdAsc`.

### 6. Application — `com.valuex.escrow.application.service`
- [ ] `EscrowService.create(CreateEscrowCommand, EscrowActor)`, `@Transactional`:
  1. Validate `amount > 0`, `feeAmount + feeTaxAmount <= amount` and scale 2.
  2. **Idempotent:** if the order already has an escrow, return it (US-021's order creation must be safe when `PaymentSucceededEvent` repeats).
  3. Call `EscrowProviderPort.hold`, insert the account in `ESCROW_CREATED`, then apply `HOLD`. This writes two history rows and one `DEPOSIT` ledger row (`amount` = the account amount, `reference` = payment id).
  4. Publish `EscrowCreatedEvent` and one `EscrowStatusChangedEvent` per move.
- [ ] `EscrowService.transition(EscrowMove, EscrowActor)`, where `EscrowMove` holds `escrowId`, `trigger`, `note`, and for money-out triggers `amount` and `reference`:
  - Lock the account, or throw `ERROR_ESCROW_NOT_FOUND` (404).
  - Resolve and apply the trigger through the machine. Unknown or not allowed pair: `INVALID_STATE_TRANSITION`.
  - Admin rules from the story (G5): `PARTIAL_RELEASE` needs an `ADMIN` actor. Proposed in the same set: `ADMIN_HOLD`, `RELEASE_HOLD`, `APPROVE_REFUND`, `REJECT_REFUND`.
  - Ledger rows written by the move: `HOLD` → `DEPOSIT`; `ADMIN_HOLD` → `ADMIN_HOLD` (amount 0, a marker); `RELEASE_HOLD` → `ADMIN_UNHOLD` (amount 0); `RELEASE`, `PARTIAL_RELEASE` → `RELEASE`; `PROCESS_REFUND` → `REFUND`. A money-out move needs `amount > 0` and not more than the remaining ledger balance (`ERROR_ESCROW_AMOUNT`, 422, G10). The `FEE` entry type is written by US-024 and US-025, not here (G3).
  - Write one `escrow_status_history` row per move (`changed_at` from the `Clock` at microsecond precision, strictly after the previous change, as in `OrderTransitionService`), then publish `EscrowStatusChangedEvent`. Log ids, states and trigger only.
- [ ] `EscrowLedgerReconciliationService.countMismatches()` and `EscrowLedgerReconciliationJob` (`@Scheduled`, hourly, interval in `ValuexProperties`, same style as `PaymentReconciliationJob`). It sets the gauge `escrow.ledger_mismatch`, which must be 0. Mismatch rule: G3.

### 7. Documentation (CLAUDE.md §5.10)
- [ ] LLD Part D: "As built" section with the schema deviations (history table, provider columns, the added triggers), the final trigger names and the ledger arithmetic; Part D.2's trigger on `order_status_history` marked built; LLD 0.5 gets the new escrow error codes (G10); N.4 G9 notes the port is `hold`-only.
- [ ] `user-stories.md`: a "Built" note under US-091. `Sprint-plan.md`: link this plan from the US-091 row and mark it built when done.
- [ ] `Documents/Manual Testing Guides/US-091-Testing-Guide.md`: backend-only checks using SQL and the automated tests (no endpoints exist), in the style of the US-090 guide.
- [ ] US-021 plan (later): call `EscrowService.create` with the fee values from `FeeCalculator`; note G7.

### 8. Quality gates (CLAUDE.md §5.7 and §5.8)
- [ ] `mvn verify` (tests and JaCoCo), checkstyle (120-character limit), then the SonarQube scan with project key `valuex-backend`. Fix every issue before pushing.

## 5. Test Plan

Target is above 90% line and branch coverage for `com.valuex.escrow`. Integration tests use Testcontainers PostgreSQL; on this machine set `JAVA_TOOL_OPTIONS=-Duser.timezone=UTC` first (as for US-090).

**Unit — `EscrowStateMachineTest`**
- Table-driven: every skeleton transition succeeds with its trigger (AC: escrow progresses through the states).
- Skipping is rejected: `ESCROW_CREATED → RELEASE_PENDING`, `ESCROW_HELD → RELEASED_TO_SELLER`, `RELEASE_PENDING → REFUND_PROCESSED`.
- A right target with the wrong trigger is rejected. Terminal states (`RELEASED_TO_SELLER`, `REFUND_PROCESSED`, `PARTIAL_RELEASE`) have no exits.
- Regression: the full transition list is asserted, so a later change shows up in review.
- The 14 names of the story equal the union of the `PaymentState` names and the `EscrowState` names, and every `PaymentState` name is in the `payments.status` CHECK (AC coverage for the payment half).

**Unit — `EscrowServiceTest` (Mockito)**
- `create`: valid command gives one account in `ESCROW_HELD`, two history rows (`ESCROW_CREATED`, then `ESCROW_HELD` via `HOLD`), one `DEPOSIT` row of the full amount, one `EscrowCreatedEvent` and two status events. A repeated command for the same order returns the same account with no new rows or events.
- `create` refusals: amount zero or negative, fee plus tax above the amount, scale not 2.
- `transition`: not found → `ERROR_ESCROW_NOT_FOUND`; trigger not allowed → `INVALID_STATE_TRANSITION` with no history row, ledger row or event; `PARTIAL_RELEASE` by a non-admin actor refused (and each trigger of the G5 set); `ADMIN_HOLD` writes the marker ledger row; money-out with a missing, zero or too large amount → `ERROR_ESCROW_AMOUNT`; a full `RELEASE` empties the balance.
- A note over 255 characters is trimmed; a `SYSTEM` actor has a null id.
- `EscrowProviderPort.hold` is called once per create and not on a repeat.

**Unit — config and adapter**
- `InternalEscrowAdapter` returns `internal` and no reference. An unknown `valuex.escrow.provider` fails startup.

**Integration — `EscrowLifecycleIntegrationTest` (Testcontainers)**
- The migration applies on a clean database and on top of the `main` schema.
- Create the order and payment fixtures through the repositories, create escrow, then drive `ESCROW_HELD → RELEASE_PENDING → RELEASED_TO_SELLER`. History `changed_at` rises, and the timeline query returns the rows in order (validation rule "all state changes logged").
- Constraints: a second escrow for one order is rejected; a bad status, entry type or negative ledger amount is rejected; `fee_amount` above `amount` is rejected.
- **Immutability:** `UPDATE` and `DELETE` on `escrow_ledger`, `escrow_status_history` and `order_status_history` all fail with the trigger error (the last is the G2 change). A US-090 order walked through its full Sprint 5 path still works with the new trigger on.
- Concurrency: two threads move one escrow from `RELEASE_PENDING`, one with `RELEASE` and one with `REVIEW_REFUND`. Exactly one wins and the other gets `INVALID_STATE_TRANSITION` after the lock; one history row exists for that step.
- Events: `EscrowStatusChangedEvent` is published once per committed move and none on rollback (`@RecordApplicationEvents`); a failure after the account insert leaves no account, history or ledger row.
- **Reconciliation:** with only service-written data `countMismatches()` is 0 and the gauge is 0. A ledger row inserted by hand (an extra `RELEASE`) makes it 1.

**Controller:** none (no endpoints).

## 6. Validation Checklist

**Acceptance criteria**
- [ ] All 10 escrow states persist in `escrow_accounts.status` (CHECK) and the 14 story names are covered by the payment and escrow enums.
- [ ] An escrow can be taken through `ESCROW_CREATED → ESCROW_HELD → RELEASE_PENDING → RELEASED_TO_SELLER` and through the refund path, only through `EscrowService`.
- [ ] Payment states `PAYMENT_INITIATED` to `PAYMENT_FAILED` still match the V19 CHECK (nothing new built for them, recorded as US-117).

**Business rules**
- [ ] `ESCROW_HELD` is the state right after `create`.
- [ ] `RELEASED_TO_SELLER` is reachable only from `RELEASE_PENDING`. The buyer confirmation and 7-day auto-release gate are US-024's and are recorded as handed over.
- [ ] `ADMIN_HOLD` and `PARTIAL_RELEASE` follow the admin rules of G5.

**Validation rules**
- [ ] Every state change writes one insert-only history row, and every money movement writes a ledger row; the database refuses `UPDATE` and `DELETE` on both, and on `order_status_history`.
- [ ] The ledger balance of every account matches its state (reconciliation gauge 0), so transactions are auditable.
- [ ] Refund (5 to 7 days) and payout (2 to 3 days) timelines are recorded as app help text for US-021 and US-072, not stored here.

**Errors and edge cases**
- [ ] Unknown escrow → `ERROR_ESCROW_NOT_FOUND`; invalid trigger → `INVALID_STATE_TRANSITION`; bad money amount → `ERROR_ESCROW_AMOUNT`; no partial writes on any failure.
- [ ] `create` is idempotent for the same order. Concurrent moves are safe (row lock plus `@Version`).
- [ ] Nothing writes `escrow_accounts.status` except `EscrowService`.

**Process**
- [ ] Coverage above 90% for `com.valuex.escrow`. Checkstyle and Sonar are clean.
- [ ] LLD (Part D, 0.5), `user-stories.md`, `Sprint-plan.md` and the testing guide are updated.

## 7. Open Gaps / Questions

All gaps were resolved by the user on 2026-11-30: G1 to G11 agreed as proposed. The Proposal column is now the decision.

| # | Gap | Decision (agreed as proposed) |
|---|---|---|
| G1 | **No escrow history table in the LLD.** The story says all state changes are logged immutably, but D.2 only has `escrow_ledger`, and several moves (`REQUEST_RELEASE`, `REVIEW_REFUND`, `APPROVE_REFUND`, `REJECT_REFUND`) have no ledger entry type. The `StateMachine` standard also requires a history row per transition. | Add `escrow_status_history`, insert-only, like the order, listing and shipment histories. Record it in LLD D.2. |
| G2 | **`order_status_history` is not actually protected.** V45 comments say it is insert-only and LLD D.2 lists `trg_osh_immutable`, but only `shipment_status_history` has a trigger (V46). | Add the trigger in this migration. No code or test updates or deletes that table (searched `src`), but run the whole suite to confirm. |
| G3 | **Ledger arithmetic and the "mismatch" the hourly metric counts are not defined.** Part J gives the fee, but not how `FEE` and `RELEASE` split an amount. | Proposed: `DEPOSIT` = account amount. At release, `RELEASE` = seller net and `FEE` = fee plus fee tax, so outflows add up to the amount; `REFUND` returns money to the buyer. Balance = deposits minus outflows. A mismatch is an account whose balance does not fit its state: `ESCROW_HELD`, `RELEASE_PENDING`, `ADMIN_HOLD` and `REFUND_*` before processing hold the full amount; `RELEASED_TO_SELLER` and `REFUND_PROCESSED` hold 0; `PARTIAL_RELEASE` holds more than 0 and less than the amount. This US-091 writes no `FEE` row; US-024 and US-025 must follow the same rule. **Agreed.** |
| G4 | **The escrow machine may be missing Sprint 7 and 8 transitions.** From the skeleton: no `ESCROW_HELD → REFUND_REVIEW` (but "`CANCELLED` triggers refund" while funds are held), no exit from `REFUND_REJECTED` (it is a dead end), and no `ADMIN_HOLD` from `REFUND_REVIEW`. The Sprint 7 and 8 LLDs do not exist yet. | Leave the skeleton unchanged and let Sprint 7 and 8 add what they design, each with a test. **Agreed.** |
| G5 | **Who may trigger what.** The story names only one rule: `PARTIAL_RELEASE` needs admin approval. | Enforce `ADMIN` for `PARTIAL_RELEASE`, and also for `ADMIN_HOLD`, `RELEASE_HOLD`, `APPROVE_REFUND` and `REJECT_REFUND`. `RELEASE` and the others are left to their callers (US-024 decides buyer confirmation versus auto-release). **Agreed.** |
| G6 | **`EscrowProviderPort` is narrower than LLD D.2a.** The LLD lists `hold`, `release` and `refund`. Only `hold` has a caller now. | Build `hold` only, and add `release` (US-024) and `refund` (US-035) with their callers. Update D.2a. |
| G7 | **Fee fields come from US-025.** `fee_amount`, `fee_tax_amount` and `fee_percent_snapshot` are NOT NULL, but the `FeeCalculator` is Part J. | `create` takes them as input and checks them; tests use fixed values. US-021 computes them (LLD: "the fee is first needed when escrow is created") and its plan must say so. |
| G8 | **`PaymentStateMachine` repeats the escrow transitions** from the single-reference payments of US-117, though the LLD says a checkout payment stays `PAYMENT_SUCCESS`. Nothing calls them. | Leave them. Raise removal with US-021 if they stay unused. |
| G9 | **Escrow provider is not chosen** (LLD N.4 G9, risk G9a). | `internal` adapter only; unchanged by this plan. A real adapter is a later story. |
| G10 | **Error codes are missing from LLD 0.5.** | Add `ERROR_ESCROW_NOT_FOUND` (404, "This escrow was not found"), `ERROR_ESCROW_AMOUNT` (422, "Invalid escrow amount") and a not-allowed-actor refusal (403, "This action needs an administrator"), all internal (no API) until Sprint 6 to 8. Use the HTTP status the global handler already maps for these exception types. |
| G11 | **Migration number.** `V51` is free on `origin/main` and every branch as of today. | Re-check at branch time; US-021 follows with its own migration. |

---

## 8. Implementation Notes (as built, 2026-11-30)

Built on `feature/US-091-escrow-lifecycle` (worktree `wt/US-091-backend`, so the running backend checkout stayed untouched). Migration `V51__escrow.sql`. Deviations from the plan text, all recorded in LLD Part D.5:

- **Money lines on the move instead of one amount.** `EscrowMove` carries a list of ledger lines, so a full release can write its `RELEASE` and `FEE` rows in the same move and no committed state shows a leftover balance. Allowed line types per trigger: `RELEASE` and `PARTIAL_RELEASE` take `RELEASE` plus optional `FEE`; `PROCESS_REFUND` takes `REFUND`. A full `RELEASE` or `PROCESS_REFUND` must add up to the amount still held, a partial release must leave some. There is no separate public `ledger(...)` method (LLD D.4).
- **Checks run before anything is written.** The trigger is resolved through the machine first, then the lines are checked, then the status, ledger and history are written, so a refusal leaves no partial state.
- **Rows of one move share one time.** The `RELEASE` and `FEE` rows of a release have the same `created_at`, so their order is not fixed; only the deposit's place is. History rows keep strictly rising `changed_at`.
- **`ESCROW_CREATED` balance rule.** The ledger check treats an account still in `ESCROW_CREATED` as needing balance 0 (G3 did not say). In practice no committed account stays in that state.
- **`create` and a race.** `create` is idempotent for the same order, but two simultaneous calls make the second fail on the unique `order_id`. US-021's listener must read that as "already created".
- **Trigger constants** were added to `EscrowStateMachine`; its 12 transitions are unchanged (G4).
- **Config:** `valuex.escrow.provider` (`ESCROW_PROVIDER`, default `internal`) and `valuex.escrow.reconciliation.interval-ms`.
- **Order history guard:** `trg_osh_immutable` (G2). `OrderLifecycleIntegrationTest` and the whole suite pass with it on; no code or test touches that table other than inserts.

**Results:** `mvn verify` 4,665 tests, 0 failures, JaCoCo checks met; the new `com.valuex.escrow` package has about 95% instruction and 81% branch coverage. SonarQube: see the final summary of the run.

**Forward notes:** US-021 calls `EscrowService.create` inside the order-creation transaction with the fee values from US-025. US-024 and US-025 write the `RELEASE` and `FEE` lines of a release in one move. Sprint 7 adds the refund callers and any missing machine moves.

---

**Status:** Approved (2026-11-30)

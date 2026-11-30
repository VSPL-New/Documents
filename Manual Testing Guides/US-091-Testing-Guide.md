# US-091 — Lifecycle State - Payment & Escrow: QA Testing Guide

**Sprint 5 · Cart, Checkout & Payments**

Manual checks of the escrow tables, their database rules, the insert-only guards and the escrow ledger check, using SQL
against a local dev database and the automated test suite.

> **What this story ships:** the `escrow_accounts`, `escrow_ledger` and `escrow_status_history` tables (Flyway
> `V51__escrow.sql`), the insert-only guards on the ledger and both histories (and on `order_status_history`), the
> escrow state machine, `EscrowService` (the only code that creates an escrow account or changes its state), the
> `internal` escrow provider and an hourly ledger check with the gauge `escrow.ledger_mismatch`. **There is no API and
> no app screen, and no escrow is created by the app yet.** Escrow is created when an order is paid, by US-021
> (checkout). Release is US-024, refunds are Sprint 7. The payment states were built with US-117. See
> `Documents/LLD/Sprint-5-Cart-Checkout-Payments-LLD.md` Part D (D.5 for what was built), and the **Not Testable Yet**
> section below before filing anything as a bug.

| Setting | Value |
|---|---|
| DB | PostgreSQL: `escrow_accounts`, `escrow_ledger`, `escrow_status_history` |
| Migration | `V51__escrow.sql` |
| Config | `valuex.escrow.provider` (env `ESCROW_PROVIDER`, default `internal`), `valuex.escrow.reconciliation.interval-ms` (default 3,600,000) |
| Automated coverage | `EscrowStateMachineTest`, `EscrowAccountTest`, `EscrowServiceTest`, `EscrowLedgerReconciliationTest`, `EscrowProviderConfigTest`, `EscrowLifecycleIntegrationTest`; `OrderLifecycleIntegrationTest` as regression for the new order history guard |
| Run them | `mvn test "-Dtest=Escrow*Test,EscrowLifecycleIntegrationTest,OrderLifecycleIntegrationTest"` (Docker must be running for the integration tests; on this machine set `JAVA_TOOL_OPTIONS="-Duser.timezone=UTC"` first) |

---

## Test Scenarios Overview

| TC | Scenario | Expected Result |
|---|---|---|
| TC-001 | The backend starts on an existing dev database | Flyway applies V51; the app starts; nothing else changes |
| TC-002 | The three tables and their rules exist | Columns, CHECK constraints, unique key and indexes as listed |
| TC-003 | One escrow per order, amounts and fee rules | A second escrow for the order, a fee above the amount and a bad percent are rejected |
| TC-004 | Only known statuses, entry types and actors | Unknown values and a negative ledger amount are rejected |
| TC-005 | Ledger and histories are insert-only | Updates and deletes fail with "is insert-only", also on `order_status_history` |
| TC-006 | The escrow lifecycle through `EscrowService` | The automated tests pass: create and hold, release, refund, admin hold, who may do what, money rules |
| TC-007 | The ledger check | Zero mismatches on healthy data; a stray ledger row is counted |
| TC-008 | Unknown escrow provider | The backend refuses to start |
| TC-009 | Regression: orders, payments, cart, delivery | Unchanged (US-090, US-117, US-019 and US-020 guides) |

---

## TC-001 — Migration Applies

1. Start the backend against your normal dev database (it has V1 to V50 after the US-027 and US-028 work).
2. Check:
   ```sql
   SELECT version, description, success FROM flyway_schema_history WHERE version = '51';
   ```
   **Expect** one row, `escrow`, `success = true`. The app log shows no Flyway error.

> If your dev database already has a V51 from another branch, Flyway refuses to start. Use a fresh database, or remove
> that branch's V51 row and tables first.

## TC-002 — Tables and Rules

```sql
SELECT conname, pg_get_constraintdef(oid)
FROM pg_constraint
WHERE conrelid IN ('escrow_accounts'::regclass, 'escrow_ledger'::regclass, 'escrow_status_history'::regclass)
ORDER BY conname;
```
**Expect** among others: `chk_escrow_status` (10 states), `chk_escrow_amounts`, `chk_escrow_fee_percent`,
`chk_escrow_ledger_type` (`DEPOSIT`, `FEE`, `RELEASE`, `REFUND`, `ADMIN_HOLD`, `ADMIN_UNHOLD`),
`chk_escrow_ledger_amount`, `chk_esh_actor_type`, the unique key on `escrow_accounts.order_id`, and foreign keys to
`orders`, `payments` and `users`.

```sql
SELECT indexname FROM pg_indexes WHERE tablename IN ('escrow_accounts', 'escrow_ledger', 'escrow_status_history')
ORDER BY 1;
```
**Expect** `idx_escrow_payment`, `idx_escrow_seller`, `idx_escrow_ledger_escrow` and `idx_esh_escrow`, besides the
primary and unique keys.

```sql
SELECT tgname, tgrelid::regclass FROM pg_trigger
WHERE tgname IN ('trg_escrow_ledger_immutable', 'trg_esh_immutable', 'trg_osh_immutable');
```
**Expect** three rows: the ledger, `escrow_status_history` and `order_status_history`.

## TC-003 and TC-004 — Database Rules

Use any order, its payment and the seller of the order (a dummy order from `scripts/dev-seed-dummy-orders.sql` works;
it needs a payment row, which the SQL below makes). Run each step in a transaction and roll it back so nothing stays
behind:

```sql
BEGIN;
INSERT INTO payments (reference_type, reference_id, payer_user_id, amount, status)
VALUES ('CHECKOUT', gen_random_uuid(), '<buyer id>', 1580.00, 'PAYMENT_SUCCESS') RETURNING id;   -- <payment id>

INSERT INTO escrow_accounts (order_id, payment_id, seller_id, amount, fee_amount, fee_tax_amount,
                             fee_percent_snapshot, status)
VALUES ('<order id>', '<payment id>', '<seller id>', 1580.00, 79.00, 14.22, 5.00, 'ESCROW_HELD'); -- succeeds
INSERT INTO escrow_accounts (order_id, payment_id, seller_id, amount, fee_amount, fee_tax_amount,
                             fee_percent_snapshot, status)
VALUES ('<order id>', '<payment id>', '<seller id>', 10.00, 1.00, 0, 5.00, 'ESCROW_HELD');       -- TC-003: fails, unique order_id
ROLLBACK;
```

| Step (in a new `BEGIN … ROLLBACK`, after inserting the first account) | Expected |
|---|---|
| Insert an account with `fee_amount = 1600.00` on an amount of 1580.00 | TC-003: fails, `chk_escrow_amounts` |
| Insert with `fee_percent_snapshot = 101` | TC-003: fails, `chk_escrow_fee_percent` |
| Insert with `amount = 0` | TC-003: fails, `chk_escrow_amounts` |
| Insert with `status = 'SETTLED'` | TC-004: fails, `chk_escrow_status` |
| Insert a ledger row with `entry_type = 'TIP'` | TC-004: fails, `chk_escrow_ledger_type` |
| Insert a ledger row with `amount = -1` | TC-004: fails, `chk_escrow_ledger_amount` |
| Insert a history row with `actor_type = 'ROBOT'` | TC-004: fails, `chk_esh_actor_type` |

## TC-005 — Insert-Only

Run each statement inside `BEGIN … ROLLBACK` on a row that exists (insert one first as above):

```sql
UPDATE escrow_ledger SET amount = 1;                       -- fails
DELETE FROM escrow_ledger;                                 -- fails
UPDATE escrow_status_history SET note = 'x';               -- fails
DELETE FROM escrow_status_history;                         -- fails
UPDATE order_status_history SET note = 'x';                -- fails (new in V51)
DELETE FROM order_status_history;                          -- fails (new in V51)
```
**Expect** every statement to fail with `<table> is insert-only`. Inserting new rows still works.

> `order_status_history` was only documented as insert-only before V51. If a script of yours deletes order history rows
> (for example to clean up dummy orders), it now fails. `scripts/dev-remove-dummy-orders.sql` removes only orders with
> no history, so it is not affected.

## TC-006 — The Lifecycle

Escrow moves have no endpoint (US-021 and later stories call `EscrowService`), so they are checked by the automated
suite:

```
mvn test "-Dtest=Escrow*Test,EscrowLifecycleIntegrationTest,OrderLifecycleIntegrationTest"
```
**Expect** 0 failures and 0 skipped (the integration tests are skipped only when Docker is not running, so check that
they actually ran). These tests cover:

- creating an escrow: the account is `ESCROW_HELD`, two history rows (`ESCROW_CREATED`, `ESCROW_HELD`), one `DEPOSIT`
  ledger row of the full amount, one created event and two status events, with rising `changed_at`
- creating it twice for the same order: the same account comes back and nothing new is written
- the release path `ESCROW_HELD → RELEASE_PENDING → RELEASED_TO_SELLER`, with `RELEASE` and `FEE` lines that add up to
  the held amount; the balance is then 0
- the refund path through review, approval and processing, ending at balance 0
- an admin hold and its lifting write markers of amount 0 and keep the funds held
- a partial release or any admin-only move by a non-admin is refused with `ERROR_ESCROW_ADMIN_REQUIRED`
- skipped states and wrong triggers are refused with `INVALID_STATE_TRANSITION`, with nothing written
- money lines that do not fit (missing, zero, too precise, wrong type, not adding up to the held amount) are refused with
  `ERROR_ESCROW_AMOUNT`, with nothing written
- an unknown escrow gives `ERROR_ESCROW_NOT_FOUND`
- two moves at the same moment from `RELEASE_PENDING`: exactly one wins
- a failure after the escrow is created rolls back the account, the history and the ledger
- the 14 states of the story are covered by the payment and escrow states, and the payment status CHECK accepts all of
  them

## TC-007 — The Ledger Check

On a database with escrow data, this query returns the number of accounts whose ledger balance does not fit their state:

```sql
SELECT COUNT(*) FROM (
    SELECT a.status, a.amount, COALESCE(SUM(CASE
        WHEN l.entry_type = 'DEPOSIT' THEN l.amount
        WHEN l.entry_type IN ('RELEASE', 'FEE', 'REFUND') THEN -l.amount
        ELSE 0 END), 0) AS balance
    FROM escrow_accounts a LEFT JOIN escrow_ledger l ON l.escrow_id = a.id
    GROUP BY a.id, a.status, a.amount) t
WHERE (t.status IN ('ESCROW_HELD', 'RELEASE_PENDING', 'ADMIN_HOLD', 'REFUND_REVIEW', 'REFUND_APPROVED',
                    'REFUND_REJECTED') AND t.balance <> t.amount)
   OR (t.status IN ('ESCROW_CREATED', 'RELEASED_TO_SELLER', 'REFUND_PROCESSED') AND t.balance <> 0)
   OR (t.status = 'PARTIAL_RELEASE' AND (t.balance <= 0 OR t.balance >= t.amount));
```
**Expect** 0. The backend runs the same check every hour and shows the result as the gauge `escrow.ledger_mismatch`
(`GET /actuator/metrics/escrow.ledger_mismatch`, once the first run has happened: set
`valuex.escrow.reconciliation.interval-ms` to a small value such as 60000 to see it sooner). A value above 0 also writes
an error line to the log. The automated tests check that a wrong balance for each rule is counted.

## TC-008 — Unknown Provider

Start the backend with `ESCROW_PROVIDER=acme`. **Expect** startup fails with `Unknown escrow provider: acme`. With
no value, or `internal`, the backend starts normally.

## TC-009 — Regression

Run the US-090 guide's checks on the order tables and the US-117 payment checks. **Expect** no change, except that
order history rows can no longer be changed or deleted (TC-005). The cart, delivery choice, listing and checkout-hand-off
flows are untouched.

---

## Not Testable Yet

| Item | Comes with |
|---|---|
| Creating an escrow when an order is paid | US-021 |
| The fee amount and the tax on it | US-025 |
| Release after buyer confirmation or the 7-day auto-release; payout to the seller | US-024 (Sprint 6) |
| Refund and cancellation of a paid order; refund review screens | Sprint 7 |
| Admin hold during a dispute, partial release approval screens | Sprint 8 |
| Transactions list showing escrow movements | US-071 |
| A real third-party escrow provider | A later story, once a provider is chosen |
| Moves the state machine does not have yet (a refund review straight from `ESCROW_HELD`, a way out of `REFUND_REJECTED`) | Sprint 7 and 8 designs |

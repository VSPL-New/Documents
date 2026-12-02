# US-070 — View Order History: QA Testing Guide

**Sprint 5 · Cart, Checkout & Payments**

Manual checks of the order history:
- **My Orders** (Profile → My Orders): the buyer's orders with the status chips All, Active, Completed, Cancelled and Returned;
- **Sold Orders** (Profile → Selling → Sold Orders): the orders on the seller's items, with the same chips;
- the 2-year window, paging, deleted orders and the error and empty texts.

> **What this story ships:**
> - **API:**
>   ```http
>   GET /api/v1/orders?role=BUYER|SELLER&filter=ACTIVE|COMPLETED|CANCELLED|RETURNED&page=0&size=20
>   ```
>   `role` defaults to `BUYER`; `filter` defaults to every order; `size` defaults to the `ORDER_PAGE_SIZE` setting (20) and
>   is capped at 50. An unknown `filter` or `role` is `ERROR_VALIDATION` (400). A failed read is `ERROR_LOADING_ORDERS` (500,
>   "Unable to load orders. Refresh").
> - **Filters:** Completed = completed; Cancelled = cancelled and payment failed; Returned = return requested and
>   returning to the seller; Active = every other state (including disputes, a lost shipment and a failed delivery
>   attempt).
> - **Rules:** newest first; only the last 2 years (older orders still open by their id); an admin-deleted order is
>   hidden but its row is kept; a suspended or renamed seller still shows with the name stored on the order.
> - **Seller list:** each row shows "Bought by {buyer}", the status and the total; no Track, Confirm Delivery or Rate
>   buttons; a tap opens the order details in the seller view.
> - **App:** the chips on My Orders; **Sold Orders** (`/seller/orders/history`); empty and error texts in English and Hindi.
>
> **No migration.**
>
> Design: `Documents/LLD/Sprint-5-Cart-Checkout-Payments-LLD.md` Part I (I.3 for what was built) and
> `US-Implementation-Plans/US-070-Implementation-Plan.md`.

| Setting | Value |
|---|---|
| Backend | Branch `feature/US-070-order-history`; `SHIPPING_PROVIDER=mock` (dev profile default) |
| App | Branch `feature/US-070-order-history`. With `SELLER_ORDERS=mock`, My Orders shows five sample orders (one in each of in transit, delivered, completed, cancelled and returned) and Sold Orders shows three, without a backend; the chips filter them |
| Settings (`platform_settings`) | `ORDER_PAGE_SIZE` 20 (range 10 to 50; no row is needed, a missing value uses 20) |
| Automated tests (backend) | `mvn test "-Dtest=OrderHistoryServiceTest,OrderHistoryFilterTest,OrderListRoleTest,OrderDetailServiceTest,OrderDetailControllerTest,CheckoutSettingTest,GlobalExceptionHandlerTest"`; with Docker also `OrderDetailIntegrationTest` (set `JAVA_TOOL_OPTIONS='-Dapi.version=1.44 -Duser.timezone=UTC'` on Windows) |
| Automated tests (app) | `flutter test --dart-define=SKIP_PIXEL_CONTRAST=true test/features/order/my_orders_screen_test.dart test/features/order/my_orders_controller_test.dart test/features/order/order_detail_repository_test.dart test/features/profile/profile_test.dart` |

---

## Test Scenarios Overview

| TC | Scenario | Expected |
|---|---|---|
| TC-001 | The five chips | All is selected; the others are shown; the row scrolls sideways on a narrow screen |
| TC-002 | Filter the buyer's orders | Each chip shows only its orders (AC2) |
| TC-003 | A chip with no orders | "No {status} orders"; All with none says "You haven't placed any orders yet" |
| TC-004 | Newest first and paging | Newest first; 20 a page; next page on scroll (EC1, VR1, VR2) |
| TC-005 | Open an order | A tap opens Order Details with Track, Confirm Delivery, Chat (AC3, AC4) |
| TC-006 | Two items from one checkout | Two cards with two order numbers (EC4) |
| TC-007 | Two-year window | An older order is not listed but opens by id (VR3) |
| TC-008 | Admin-deleted order | Hidden from the list; the row is still in the table (EC2, VR4) |
| TC-009 | Suspended seller | The old order still shows the stored seller name (EC3) |
| TC-010 | Sold Orders | The seller's orders, "Bought by", chips, no card buttons |
| TC-011 | Seller isolation | A seller sees only orders on their own items |
| TC-012 | Errors | `ERROR_LOADING_ORDERS` text and Retry; unknown filter or role → 400 |
| TC-013 | Layout and accessibility | 320 px, 200 % text, Hindi, 48 dp chips, screen reader |
| TC-014 | Automated tests | All pass |

---

## Setup — Orders to Look At

1. As a buyer, place several orders from one or two sellers (US-021, US-022 guides): at least one in transit, and one more
   each that you move to completed, cancelled and returned with SQL below (there is no screen for returns and
   cancellations yet).
2. Sign in as the seller of those items to see Sold Orders.

**Reading the API** (as the buyer, then as the seller):

```http
GET /api/v1/orders
GET /api/v1/orders?filter=COMPLETED
GET /api/v1/orders?role=SELLER&filter=ACTIVE&page=0&size=10
```

**Preparing and checking the data** (a status written directly is only for testing the list):

```sql
UPDATE orders SET status = 'COMPLETED' WHERE order_number = '<number>';
UPDATE orders SET status = 'CANCELLED' WHERE order_number = '<number>';
UPDATE orders SET status = 'RETURN_REQUESTED' WHERE order_number = '<number>';
UPDATE orders SET status = 'DISPUTE_RAISED' WHERE order_number = '<number>';
SELECT order_number, status, created_at, deleted_at, seller_display_name FROM orders WHERE buyer_id = '<buyer>'
ORDER BY created_at DESC;
```

---

## TC-001 — The Five Chips

1. Profile → **My Orders**.

**Expect:** under the title the chips All, Active, Completed, Cancelled, Returned; **All** is selected and the list shows
every order. On a 320 px screen or with large text the row scrolls sideways. Each chip is at least 48 dp high.

## TC-002 — Filter the Buyer's Orders

1. Tap **Active**, then **Completed**, **Cancelled**, **Returned**, then **All**.

**Expect:**
- **Active:** the in-transit order and any dispute, lost shipment or failed delivery;
- **Completed:** only completed orders;
- **Cancelled:** cancelled orders and orders whose payment failed;
- **Returned:** return requested and returning to the seller;
- **All:** everything again;
- choosing a chip shows the new list from the top and does not show the old orders under the new chip; choosing the
  selected chip again changes nothing; the chosen chip stays selected when you pull to refresh.

## TC-003 — A Chip With No Orders

1. Choose a chip that has no orders (for example **Returned** with none).

**Expect:** "No returned orders". With **All** and no orders at all: "You haven't placed any orders yet" (`NO_ORDERS_FOUND`).

## TC-004 — Newest First and Paging

1. Make more than 20 orders (or change the `size` in the API to 2 to try it).

**Expect:** newest first, and for the same time the larger id first. 20 a page; the next page loads as you scroll; a failed
next page keeps what is shown. The API's `metadata` has `page`, `size`, `totalElements` and `totalPages`.

## TC-005 — Open an Order

1. Tap a card, then go back.

**Expect:** Order Details opens (US-023); **Track order**, **Confirm Delivery** and **Rate seller** appear on the card by
status as before; the list is read again when you return.

## TC-006 — Two Items From One Checkout

1. Buy two items together.

**Expect:** two cards, each with its own order number.

## TC-007 — Two-Year Window

```sql
UPDATE orders SET created_at = NOW() - interval '2 years 2 days' WHERE order_number = '<number>';
```

**Expect:** the order is no longer in My Orders under any chip; `GET /orders/{id}` for it still opens. Setting it back to
a recent date lists it again.

## TC-008 — Admin-Deleted Order

```sql
UPDATE orders SET deleted_at = NOW() WHERE order_number = '<number>';
SELECT COUNT(*) FROM orders WHERE order_number = '<number>';
```

**Expect:** the order is gone from the list and `GET /orders/{id}` answers 404 `ERROR_ORDER_NOT_FOUND`; the count is still 1.

## TC-009 — Suspended Seller

```sql
UPDATE users SET status = 'SUSPENDED', display_name = 'Renamed' WHERE id = '<seller>';
```

**Expect:** the buyer's card still says "Sold by {the name when the order was made}"; the order still opens.

## TC-010 — Sold Orders

1. As the seller: Profile → Selling → **Sold Orders**.

**Expect:** title "Sold Orders"; the same five chips, **All** selected; cards show the item, total, "Bought by {buyer}"
and the date, the status chip, and **no** Track, Confirm Delivery or Rate buttons. A buyer without a name shows no
"Bought by" line. Completed, cancelled and returned orders (which left Incoming Orders) are found here. A tap opens the
order details in the seller view. With nothing sold: "You haven't sold anything yet". The row is right after Incoming
Orders.

## TC-011 — Seller Isolation

**Expect:** a seller sees only orders on their own items; a user who only bought sees an empty Sold Orders; a seller's
purchases appear in My Orders, never in Sold Orders; the API with `role=SELLER` for another user returns nothing of yours.

## TC-012 — Errors

1. Stop the backend and open My Orders; start it and tap **Retry**.
2. Call `GET /orders?filter=SHIPPED` and `GET /orders?role=ADMIN`.

**Expect:** "Unable to load orders. Refresh" with **Retry** (a failed chip shows it with that chip kept); then the list.
The two calls answer 400 `ERROR_VALIDATION` ("filter must be one of ACTIVE, COMPLETED, CANCELLED, RETURNED" and "role must be
BUYER or SELLER"). A read failure in the database answers 500 `ERROR_LOADING_ORDERS`.

## TC-013 — Layout and Accessibility

**Expect:** at 320 px and 200 % text, in English and Hindi, no overflow; the chip row scrolls; the status chip on a card
wraps instead of overflowing; every chip and card is at least 48 dp; a screen reader reads each chip with its selected
state and each card with its order number, title, price, status and the other party.

## TC-014 — Automated Tests

Run the two commands in the Settings table. **Expect:** all pass.

---

## Not Testable Yet

| What | Why | When |
|---|---|---|
| Return and dispute actions on the list | Returns and disputes are not built | Sprint 7 (returns), Sprint 8 (disputes) |
| Report an issue, Get help | Coming soon on Order Details | Sprint 8, Sprint 11 |
| Hindi texts | Draft; need a native speaker | Before release |
| Paging by keyset for users with hundreds of orders | Not built; offset paging is enough at the expected volume | If it proves slow |

# US-070 Implementation Plan: View Order History

## 1. Header

| Field | Value |
|---|---|
| Story | US-070: View Order History |
| Sprint | Sprint 5, Cart, Checkout & Payments (goal: enable secure transactions and escrow) |
| Story points | 3 (plus about 1 for the seller list, G3 option (b); the sprint plan is updated when built) |
| Repos | valuex-backend, valuex-mobile |
| Dependency | US-023 (built 2026-12-01 and merged: backend #113, mobile #99, Documents #321). US-023 already built the My Orders list and `GET /orders` (plan G1); US-070 adds the filters, the 2-year window and the history rules |
| LLD | [Sprint 5 LLD Part I](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#part-i---us-070-view-order-history) (I.1, I.2), 0.4 settings, 0.5 error codes, [H.3 as built](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#h3-as-built-2026-12-01) (what US-023 left for this story) |
| Design | No Figma frame for the filters in this plan. US-023 recorded Make chips "All, In Transit, Delivered, Cancelledâ€¦"; the story lists Active, Completed, Cancelled, Returned (G1) |

**Worktrees** (created by the planner from `origin/main` on 2026-12-01; each has no upstream until the first push):

| Repo | Worktree | Branch | Base |
|---|---|---|---|
| Documents | `C:\ValueX-Code\worktrees\US-070\Documents` | `docs/US-070-order-history` | `475a10c` (PR #321) |
| valuex-backend | `C:\ValueX-Code\worktrees\US-070\valuex-backend` | `feature/US-070-order-history` | `41293c3` (PR #113) |
| valuex-mobile | `C:\ValueX-Code\worktrees\US-070\valuex-mobile` | `feature/US-070-order-history` | `636e6e4` (PR #99) |

## 2. Story Recap

**As a** user **I want to** view all my past and active orders **so that** I can track purchases and reference previous transactions.

**Acceptance criteria**
- AC1: Given I am logged in, when I go to "My Orders", I see a list of all orders with order ID, date, item image and title, seller/buyer name, order status and total amount.
- AC2: When I filter by status (Active, Completed, Cancelled, Returned), only matching orders are shown.
- AC3: When I tap an order, I see the complete order details page.
- AC4: I can reach the order actions (track, contact, return, dispute).

**Edge cases**
- EC1: hundreds of orders (pagination);
- EC2: order deleted by an admin;
- EC3: seller account suspended after the order;
- EC4: items bought together in one checkout appear as separate orders, each with its own order number.

**Validation rules**
- VR1: newest first;
- VR2: 20 orders per page;
- VR3: history kept for 2 years;
- VR4: deleted orders are marked but not removed.

**Error scenarios**
- `ERROR_LOADING_ORDERS`: "Unable to load orders. Refresh"
- `NO_ORDERS_FOUND`: "You haven't placed any orders yet"

## 3. Design Reference

**What US-023 already built (do not rebuild):**
- `GET /api/v1/orders?page&size` in `OrderDetailController` â†’ `OrderDetailService.list`: the buyer's orders, newest first (`created_at DESC, id DESC`), `size` default 20 capped at 50, deleted orders hidden (`orders.deleted_at`), the row `OrderSummaryResponse` (`orderId`, `orderNumber`, `createdAt`, `imageUrl`, `title`, `counterpartyName` = the stored `orders.seller_display_name`, `buyerStatus`, `totalAmount`, `actions`), and `PagedResponse` metadata.
- `orders.deleted_at` and `orders.seller_display_name` already exist (V45), so **no migration is needed**; `idx_order_buyer_created (buyer_id, created_at DESC)` exists.
- One order per item, so EC4 holds already.
- Mobile `MyOrdersScreen` (`/orders`), `MyOrdersController` (infinite scroll, error keeps the list, reload on return), `OrderSummary`, `OrderDetailRepository.orders`, the mock repository, the Profile hub row and the order confirmation's "View order" entry.
- Order details (`GET /orders/{id}`) with Track, Confirm Delivery, Rate seller, Contact seller, Contact support, and "Report an issue" / "Get help" shown as coming soon.

**What the LLD (Part I) still asks for, and US-070 builds:**
1. `filter=ACTIVE|COMPLETED|CANCELLED|RETURNED` on `GET /orders`, mapped to `OrderState` sets in one `OrderHistoryFilter` enum.
2. The 2-year window: the list returns only orders created in the last 2 years; older rows are never deleted and still open by id.
3. Page size from the platform setting `ORDER_PAGE_SIZE` (default 20, range 10 to 50, LLD 0.4) instead of a constant.
4. Filter chips on `MyOrdersScreen`, the history texts (`ERROR_LOADING_ORDERS`, `NO_ORDERS_FOUND`) and a filtered empty state.
5. **The seller's order history (G3 (b)):** `GET /orders?role=SELLER` lists the orders on the caller's items with the same filters, window and paging, showing the buyer's name; the app opens it from Profile > Selling. This is where US-112 sends completed, cancelled and returned orders.

**Key design decisions:**
- **Filter sets (G2):** by the same buyer status the card already shows. `COMPLETED` = `COMPLETED`; `CANCELLED` = `CANCELLED`, `PAYMENT_FAILED`; `RETURNED` = `RETURN_REQUESTED`, `RETURN_TO_SELLER`; `ACTIVE` = every other state (`EnumSet.complementOf`), which includes disputes, a lost shipment and a failed delivery attempt. No order can fall outside every filter, and "All" is simply no filter.
- **One query per role** `findByBuyerIdAndDeletedAtIsNullAndStatusInAndCreatedAtGreaterThanEqualâ€¦OrderByCreatedAtDescIdDesc` and the same for `sellerId` (uses `idx_order_seller_status (seller_id, status, created_at DESC)`), with the state set from the filter (all states when no filter) and the cut-off `now - 2 years`. Offset paging, as the LLD says; keyset only if a user has hundreds of orders and it proves slow (not built).
- **Seller rows (G3, G10):** same `OrderSummaryResponse`; `counterpartyName` is the buyer's display name read in one batch through `OrderPartyDirectoryPort.displayNames` (null when the account has no name), `actions` is empty (the seller's actions live on Incoming Orders and the details page). `buyerStatus` stays the status shown on the card.
- **Suspended seller (EC3):** the list shows the stored `seller_display_name`, never a join to the live user, so it cannot change or disappear. The details page must still open (test only; US-023 already reads the stored name).
- **Admin-deleted (EC2, VR4):** hidden from the list and by id (404, US-023); the row is never removed. Nothing to build; a test pins it.

## 4. Implementation Steps

### 4.0 Workflow (CLAUDE.md Â§5)
- [x] Work only in the three worktrees in the header (created by the planner); do not touch the main checkouts.
- [x] Follow `Documents/CODING_STANDARDS.md`.

### 4.1 Database
- [x] No migration. `ORDER_PAGE_SIZE` has no row to seed: a missing value falls back to the default, as for `PAY_AT_PICKUP_HOLD_HOURS`.

### 4.2 Backend
- [x] `com.valuex.plans.domain.CheckoutSetting`: add `ORDER_PAGE_SIZE("20", "10", "50")` (LLD 0.4).
- [x] `com.valuex.order.domain.OrderHistoryFilter` (enum `ACTIVE`, `COMPLETED`, `CANCELLED`, `RETURNED`) with `states()` (G2) and a static `statesOf(filter)` that returns all states for `null`.
- [x] `OrderRepository`: replace `findByBuyerIdAndDeletedAtIsNullOrderByCreatedAtDescIdDesc` with the status and window version above, and add the `sellerId` twin (remove the old method if nothing else uses it).
- [x] `OrderDetailService.list(userId, role, filter, page, size)`:
  - `role` `BUYER` (default) or `SELLER` (new `OrderListRole` enum); seller rows get the buyer's name (batch lookup, no per-row query) and no actions;
  - page size = `ORDER_PAGE_SIZE` when `size` is not given, capped at 50 (the existing cap; G5); remove the `DEFAULT_PAGE_SIZE` constant;
  - cut-off `Instant` from the service's clock minus 2 years (`HISTORY_YEARS` constant; use the clock the other order services use);
  - a repository failure is raised as `ERROR_LOADING_ORDERS` (G6).
- [x] `OrderErrors.LOADING_ORDERS = "ERROR_LOADING_ORDERS"`: 500, "Unable to load orders. Refresh" (LLD 0.5).
- [x] `OrderDetailController.list`: add `@RequestParam(required = false) OrderHistoryFilter filter` and `@RequestParam(defaultValue = "BUYER") OrderListRole role`; size has no fixed default; OpenAPI text lists the filters, the role, the window and the error. An unknown filter or role gives the platform's usual 400 (verify it does).
- [x] Metric `orders.history.list{role,filter}` (counter; filter `all` when none), like `orders.detail.view`.

### 4.3 Mobile
- [x] `domain/entities/order_detail.dart`: `OrderHistoryFilter` enum (`all`, `active`, `completed`, `cancelled`, `returned`) with the API value (`null` for `all`).
- [x] `OrderDetailRepository.orders({role, page, size, filter})` (`OrderListRole.buyer` default, `seller`), `order_detail_repository_impl.dart` (sends `filter` only when set and `role=SELLER` for the seller) and `mock_order_detail_repository.dart` (`SELLER_ORDERS=mock`: filters the sample orders by status, including a cancelled and a returned sample, and a sold list with buyer names).
- [x] `order_detail_providers.dart`: `MyOrdersState.filter`; `MyOrdersController` takes the role (a family, or a second provider `soldOrdersProvider`); `setFilter(filter)` reloads the first page, ignores a stale response when the filter changed during the request (as the existing `_request` guard does for refresh); `load` and `loadMore` pass the filter and role.
- [x] `my_orders_screen.dart`: `MyOrdersScreen({role})`; a horizontal row of filter chips under the header (All, Active, Completed, Cancelled, Returned; selected state, 48 dp targets, `Semantics` selected, scrolls at 200 % text); empty state shows `NO_ORDERS_FOUND` for All and a filtered text for the others (G4); the error state's text becomes the story's "Unable to load orders. Refresh" with the existing Refresh button. In the sold role: title "Sold Orders", the card shows "Bought by {name}" (hidden when the name is missing), no Track, Confirm Delivery or Rate buttons, a tap opens the same order details (seller view, US-023), and the sold empty text is "You haven't sold anything yet" (G10).
- [x] Entry: a **Sold Orders** row under Profile > Selling (`ProfileMenuKeys.soldOrders`, after Incoming Orders) opening `RouteNames.soldOrders` (`/seller/orders/history`, declared before the seller profile pattern like `/seller/orders`). The row shows for every user who has the Selling section.
- [x] `app_en.arb`, `app_hi.arb` (and regenerated `app_localizations*.dart`): chip labels, the filtered empty text, the sold title, row, "Bought by" and empty texts, and `myOrdersLoadFailed` reworded to the story text. Hindi is a draft for native review.
- [x] Keep the buyer card, its buttons and the buyer entry points as they are.

### 4.4 Final steps (CLAUDE.md Â§5)
- [x] Backend `mvn clean verify` (JaCoCo above 90 % on new and changed code), Checkstyle, SonarQube; fix every issue.
- [x] Mobile `dart format lib test`, `flutter analyze --no-pub`, `flutter test --coverage --dart-define=SKIP_PIXEL_CONTRAST=true`.
- [x] Tally against Section 6; close hand-offs (Section 7, G3); testing guide `Documents/Manual Testing Guides/US-070-Testing-Guide.md`.
- [x] Docs: Sprint 5 LLD Part I "As built" (and the change log), `Sprint-plan.md`, `user-stories.md`, the plan outcome section; update the US-023 note "No `filter` and no 2-year window yet (US-070)" in H.3.
- [ ] Ask the user before commit, push and pull requests (separately).

## 5. Test Plan

### Backend unit (JUnit 5, Mockito)
| Test class | Cases | Covers |
|---|---|---|
| `OrderHistoryFilterTest` (new) | every `OrderState` belongs to exactly one filter; `ACTIVE` includes dispute, lost and delivery failed; `CANCELLED` includes payment failed; `null` gives all states | AC2, G2 |
| `OrderDetailServiceTest` (extended) | filter passes its states to the repository; no filter passes all; window cut-off is two years before now; size defaults to `ORDER_PAGE_SIZE`, capped at 50, a changed setting changes the page; the stored seller name is used (suspended seller); seller role reads the seller query, gives buyer names from one batch call, a missing buyer name is null, no actions; repository failure becomes `ERROR_LOADING_ORDERS`; metric tags | AC1, AC2, EC1, EC3, VR2, VR3, G3 |
| `OrderDetailControllerTest` (extended) | `filter` and `role` are parsed and delegated; no filter, role defaults to buyer; unknown filter or role â†’ 400; `size` absent | AC2, G3 |

### Backend integration (Testcontainers)
- `OrderHistoryIntegrationTest` (new): a buyer with orders in each state sees the right orders under each filter and all without one; newest first with an id tie-break; paging over more than one page with correct `totalElements` and `totalPages`; an order created 2 years and a day ago is not listed but opens by id; an admin-deleted order is hidden from the list and returns 404 by id and the row is still in the table; another buyer's orders never appear; a suspended seller's name still shows and the details still open; two items from one checkout are two rows with different order numbers; **seller role:** a seller sees the orders on their items only (never another seller's or their own purchases), filtered, paged, newest first, with the buyer's name, an admin-deleted order hidden, and a completed, a cancelled and a returned order all listed.

### Mobile (flutter_test, mocktail)
- Repository: `filter` sent only when set; parsing unchanged.
- Controller: default All; `setFilter` reloads page one and keeps paging in that filter; a response for an old filter is ignored; error keeps the last list; loadMore stops at the last page.
- `MyOrdersScreen`: chips shown and selectable; each chip changes the list; filtered and unfiltered empty texts; error text and Refresh retry; tapping a card opens the details; 200 % text and Hindi at 320 px; contrast and semantics checks as in the existing screen test.
- Sold role: title, "Bought by {name}" (hidden without a name), no card buttons, tap opens the details, sold empty text, chips; Profile > Selling shows the Sold Orders row and it opens `/seller/orders/history`; the route is not taken by the seller profile pattern.

## 6. Validation Checklist

| Item | Where handled | Done |
|---|---|---|
| AC1: list with order ID, date, image, title, seller name, status, total | built by US-023; unchanged, covered by the new tests | [x] |
| AC1: "seller/buyer name" | buyer list shows the seller's name; seller list (`role=SELLER`) shows the buyer's name (G3 (b)) | [x] |
| AC2: Active / Completed / Cancelled / Returned filters | 4.2, 4.3, G1, G2 | [x] |
| AC3: tap opens the order details | built by US-023; kept and tested | [x] |
| AC4: track, contact, return, dispute | Track, Confirm Delivery, Rate seller, Contact on the details page exist; return and dispute are Sprint 7 and 8 and stay "coming soon" (G7) | [x] |
| EC1: hundreds of orders | page size setting, infinite scroll, integration paging test | [x] |
| EC2: deleted by admin | hidden, kept in the table, 404 by id | [x] |
| EC3: suspended seller | stored name snapshot | [x] |
| EC4: separate orders per item | one order per item (US-021); integration test | [x] |
| VR1: newest first | repository order, test | [x] |
| VR2: 20 per page | `ORDER_PAGE_SIZE` default 20 | [x] |
| VR3: kept 2 years | list window, rows not deleted | [x] |
| VR4: deleted marked, not removed | `deleted_at` | [x] |
| `ERROR_LOADING_ORDERS`, `NO_ORDERS_FOUND` | 4.2, 4.3 | [x] |
| Coverage above 90 %, Checkstyle and Sonar clean, testing guide, docs | 4.4 | [x] |

## 7. Open Gaps / Questions

G1 to G11 were agreed by the product owner on 2026-12-01 and are now decisions. G3 was agreed as option (b) (buyer and seller lists).

| # | Gap | Proposed decision |
|---|---|---|
| G1 | **Filter chips.** The story and LLD list Active, Completed, Cancelled, Returned. US-023's plan recorded the Make chips as "All, In Transit, Delivered, Cancelledâ€¦". | Follow the story and the LLD: All (default), Active, Completed, Cancelled, Returned. Tell me if Make's chips should win, and I will change the filter set (it needs different state sets). |
| G2 | **Which states each filter holds.** The LLD lists the Active set by name and does not place `PAYMENT_FAILED`, a lost shipment or a failed delivery. | As in Section 3: Completed, Cancelled (with `PAYMENT_FAILED`), Returned by name; Active is everything else, so no order is missing from the filters. This matches the status chip on each card. |
| G3 | **Seller side of order history.** The story says "seller/buyer name"; US-112 sends a seller's completed, cancelled and returned orders to order history. | **Decided (b), 2026-12-01:** `GET /orders?role=SELLER` and a Sold Orders row under Profile > Selling, about 1 extra SP. Sprint 5 LLD G12 (buyer list only) is superseded and is updated in the docs step. |
| G4 | **Empty state for a filter.** `NO_ORDERS_FOUND` ("You haven't placed any orders yet") is wrong when only one filter is empty. | All shows the story text; a filter shows "No {filter} orders" (new text, English and Hindi draft). |
| G5 | **Page size.** The story says 20 per page; the LLD makes it the setting `ORDER_PAGE_SIZE` (10 to 50); US-023 also accepts a `size` parameter capped at 50. | Keep the `size` parameter (the app sends none, so the setting is used) and cap it at 50. |
| G6 | **`ERROR_LOADING_ORDERS` (500).** Today a failure reaches the app as a generic error and the app shows its own text. | Add the code and the story text in the backend and show the story text in the app; no retry logic beyond the existing Refresh. |
| G7 | **Return and dispute actions (AC4).** Returns and disputes are Sprint 7 and 8. | Order details keeps "Report an issue" and "Get help" as coming soon; the My Orders card gets no new button. Record the open item for the return and dispute stories. |
| G8 | **2-year window start.** The LLD says history is kept 2 years in the list but not from when. | From the order's `created_at`. A long-running order (for example an old dispute) still opens by id from a notification. |
| G9 | **Hand-offs.** `user-stories.md` (US-112 related stories), the Sprint 5 LLD H.3 row for `GET /orders` and the Sprint 6 LLD "out of scope" note on order history point to US-070. | Close them in the docs step; the US-112 "order history" line is settled by G3. |
| G10 | **What the seller's list shows.** Incoming Orders (US-112) already lists active orders, so the sold list overlaps it for Active. | The sold list has the same chips as the buyer's and starts on All, so a seller can see everything they sold in one place; Active remains available. Rows show the order total, the buyer's name and the status chip; no card buttons. |
| G11 | **Entry point.** The story names only "My Orders". | One new row, Sold Orders, under Profile > Selling. No link from the Incoming Orders header in this story. |

**Status:** Approved (2026-12-01)

## 8. As Built (2026-12-01)

Implemented on `feature/US-070-order-history` (valuex-backend, valuex-mobile; the planner's worktrees). Details in [Sprint 5 LLD I.3](../LLD/Sprint-5-Cart-Checkout-Payments-LLD.md#i3-as-built-2026-12-01). The steps in Section 4 were all done; the deviations, and why:

| Plan | As built | Why |
|---|---|---|
| `OrderDetailService.list(userId, role, filter, page, size)` | A new `OrderHistoryService.list(...)`; `OrderDetailService` only exposes `buyerReceiptAction` (package-private) | The details service was already 244 lines and the list now has its own rules, queries and metric |
| An unknown `filter` or `role` "gives the platform's usual 400 (verify it does)" | It did not: an enum request parameter that does not parse reaches the generic handler as a 500. Both are read as text and parsed by `OrderHistoryFilter.parse` and `OrderListRole.parse` (`ERROR_VALIDATION`, as `FulfilmentBucket.parse` does) | Gives the 400 the plan wanted |
| `ERROR_LOADING_ORDERS` (500) | A new `common.exception.InternalErrorException` (error code, message, cause) with its own handler in `GlobalExceptionHandler`; the service wraps `DataAccessException` | No existing exception mapped a specific code to a 500 |
| `soldOrdersProvider` "or a family" | One family provider `myOrdersProvider(role)` | One controller serves both roles |
| `ProfileMenuKeys.soldOrders` | Not added; the Sold Orders row has no badge key | There is no badge to show |
| `OrderSummary.sellerName` kept | Renamed `counterpartyName` (the API field) | It is the buyer's name in the sold list |
| Repository `size` parameter | `OrderDetailRepository.orders({role, filter, page})` has no `size` and `OrderDetailRepository.pageSize` is gone | The app lets the server's `ORDER_PAGE_SIZE` decide (G5); the API still accepts `size` |
| (not in the plan) | The status chip on a My Orders card is `Flexible` | The Hindi 200 % text test at 320 px found a 48 px overflow that US-023 had left |
| Story points 3 plus about 1 | `Sprint-plan.md` keeps 3 in the SP column and the row says about 4 with the seller list | The sprint total is not changed |

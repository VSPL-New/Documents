# US-027: Pickup Scheduling — Implementation Plan

## 1. Header

| Field | Value |
|---|---|
| Story ID | US-027 |
| Title | Pickup Scheduling |
| Sprint | Sprint 6 — Shipping & Delivery (goal: enable fulfilment workflow; exit criteria include "sellers can schedule pickup and view the schedule from Incoming Orders" and "logistics partner integration complete") |
| Story Points | 5 |
| Repos | valuex-backend, valuex-mobile |
| Dependency | US-026 (`Sprint-plan.md`). The LLD adds **US-122's booking service** (Part C.6), which US-027 calls. Opened from US-112's "Schedule Pickup", "View Schedule" and "Reschedule Pickup" buttons. |
| State of the dependencies (2026-11-29) | **All on `main`.** US-122 (backend PR #98, Documents PR #312, merged; LLD C.14 as built): `LogisticsPartnerPort` with the `stub`, `mock` and `shiprocket` providers, `V49__shipping_partner.sql` (`pickup_locations`, `shipment_events`, the order's and shipment's courier columns), `PickupLocationService.recordConsent`, `ShipmentPickupScheduler.schedule` (the entry point for this story), `ShipmentBookingService`, `ShipmentBookingJob`, `ShipmentBookingTrigger` (on `START_BOOKING` only), `ShippingQuotePort.quotes()`, the error codes `ERROR_NO_LOGISTICS_AVAILABLE`, `ERROR_INVALID_TIMESLOT`, `ERROR_MAX_PICKUP_RESCHEDULES`, and the dev stand-in `POST /api/v1/dev/shipments/{id}/schedule-and-book`. **Still missing (built here):** `SupportEscalationPort` (G9), the reschedule booking path (G7), `PICKUP_DAYS_AHEAD`. Also on `main`: US-090 (orders), US-092 (`shipments` with the pickup columns, `SELECT_SLOT`, `START_BOOKING`, `BOOKED`, `BOOKING_FAILED` and `RESCHEDULE_PICKUP` triggers, `pickup_reschedules` counter), US-112 (seller queue with the three pickup actions, `ARRANGING_PICKUP` tag, `bookingError` on the card, `PICKUP_SLA_HOURS`), US-026 backend (PR #97, merged: order reaches `SELLER_PROOF_UPLOADED`) and mobile (PR #91, merged: Pack & Upload Proof screen), US-113 addresses (`/users/me/addresses`, `AddressFormSheet`), `listings.pickup_address_id`. |
| Branches | `feature/US-027-pickup-scheduling` in `valuex-backend` and `valuex-mobile`, each from an up-to-date `origin/main`, in worktrees `wt/US-027-backend` and `wt/US-027-mobile`. Documents: `docs/US-027-plan` (worktree `wt/US-027-plan`). |

## 2. Story Recap

**As a** seller **I want to** schedule item pickup with logistics partner **so that** the item is collected and shipped.

**Acceptance Criteria** (`user-stories.md`):
- Given I have uploaded proof images, when I tap "Schedule Pickup", then I select:
  - pickup date (today or next 7 days)
  - pickup time slot
  - pickup address (my default address preselected; I can choose another saved address or enter a new named one)
- When I confirm, then the pickup request is sent to the logistics partner, and I receive confirmation with pickup details.
- When the logistics partner is assigned, then I see the partner name and contact, and tracking is initiated.

**Edge Cases:** no logistics partner available in the area; seller selects a past date or time; seller address is incomplete; logistics partner doesn't arrive in the time slot; seller wants to reschedule pickup.

**Validation Rules:** pickup scheduling within 48 hours of the order; valid pickup address required; seller must be available at the chosen time; rescheduling allowed up to 2 times; auto-escalation if pickup is not completed in 48 hours.

**Error Scenarios:**

| Code | Message |
|---|---|
| `ERROR_NO_LOGISTICS_AVAILABLE` | No pickup service in your area. Contact support |
| `ERROR_INVALID_TIMESLOT` | Selected time slot unavailable |
| `ERROR_PICKUP_DELAYED` | Pickup delayed. We'll notify you when rescheduled |

The story's update note (2026-10-25): pickups are arranged through Shiprocket with a pickup location bound to the seller's address and reused (US-122).

## 3. Design Reference

| Source | Used for |
|---|---|
| [Sprint 6 LLD](../LLD/Sprint-6-Shipping-Delivery-LLD.md) **Part E (US-027)** | Rules (E.2), API and error table (E.3), edge cases (E.4), SLA job (E.5), mobile (E.6), tests (E.7) |
| LLD 0.3, 0.4, 0.5, 0.6 | `PICKUP_DAYS_AHEAD` 7 (1 to 14), `PICKUP_SLA_HOURS`, `PICKUP_MAX_RESCHEDULES`; error codes and HTTP statuses; notifications `PICKUP_SCHEDULED` and `PICKUP_ESCALATED`; decisions S2 (slot first, then the courier is booked) and S3 (booking is asynchronous: 202, then `order.updated`) |
| LLD Part B (B.2, B.3, B.3.1, B.4) | Shipment pickup columns; triggers `SELECT_SLOT`, `START_BOOKING`, `BOOKED`, `BOOKING_FAILED`, `RESCHEDULE_PICKUP`; the reschedule counter shared with automatic reschedules (US-028); first `BOOKED` fires the order's `SCHEDULE_PICKUP` |
| LLD Part C.6 and C.12 | Booking steps; a failed booking returns the shipment to `SHIPPING_REQUIRED` with `booking_error`; pickup-location consent once per address |
| LLD A.5.2, A.12 (US-112 as built) | Which card shows `SCHEDULE_PICKUP`, `VIEW_SCHEDULE`, `RESCHEDULE_PICKUP`; the buttons answer "coming soon" until this story |
| LLD D.7 (US-026 as built) | Packing ends at `SELLER_PROOF_UPLOADED` and returns to Incoming Orders with "Proof uploaded. Schedule the pickup next" |
| LLD C.14 (US-122 as built) | Providers (`mock` in dev, `stub` refuses bookings), `ShippingQuotePort.quotes()`, the order's and shipment's courier, `ShipmentPickupScheduler` as US-027's entry point, consent to collect for `pickup_locations.consent_at`, the dev simulation endpoints |
| [US-122 plan](US-122-Implementation-Plan.md) (approved, version 2, built) | The scheduling seam `ShipmentPickupScheduler.schedule(...)`, `PickupLocationService.recordConsent(...)`, the dev stand-in `schedule-and-book` that this story replaces, and the owner decision that **the buyer picks the courier** (so the courier name is known before booking) |
| Figma Make file `tzrpUwfrR0SYeyKkv1p0co`, `PickupScheduleScreen.tsx` | Visual source of the screen: header "Schedule Pickup" / "Choose a convenient time for pickup", pickup address card, "Select Date" chips (day, date, month), "Select Time Slot" 2-column grid (slot name, time range, "Full" for unavailable), "Logistics Partner" card, button "Confirm Pickup", then a "Pickup Scheduled!" page. Differences with the story and LLD are G3 to G6. |

**Key design decisions for implementation:**

- **Module placement (proposed).** The seller endpoints sit in `order` next to `PackingController`, reusing `SellerOrderQueueService.requireActive` and `ownedOrder` (the seller's own order, `ACTIVE` account) and the row lock. The shipment, its triggers and the pickup location stay in `shipping`, reached through a new port `PickupBookingPort` in `order.application.port` (adapter `shipping.infrastructure.order.PickupBookingAdapter`), the same pattern as US-026's `ShipmentPackagePort`. Saved addresses are read through a new `SellerAddressPort` (adapter in `user`), the same pattern as `CartAddressPort`.
- **Scheduling is accepted, then booked.** `POST .../pickup` validates, stores the date, slot and address snapshot, applies `SELECT_SLOT` and `START_BOOKING` (through US-122's `ShipmentPickupScheduler`) and answers **202** with the card (`tags: ["ARRANGING_PICKUP"]`). US-122's booking runs after commit. Success moves the order to `PICKUP_SCHEDULED`; failure returns the shipment to `SHIPPING_REQUIRED` with `booking_error`, and the card shows "Schedule Pickup" again.
- **"Within 48 hours of order"** is a deadline to schedule, not a limit on the date: the pickup date may be up to 7 days ahead. A missed deadline is escalated (E.5), not refused.
- **Reschedule** changes the date and slot only; the address and the booked courier stay. It applies `RESCHEDULE_PICKUP` (counter + 1, refused at the limit) and the booking sends only a new pickup request (`booking_step = PICKUP`).
- **"Partner name and contact"**: the courier name and AWB come from the booking. The courier agent's name and phone are shown only if Shiprocket sends them (LLD G10, to verify); otherwise the seller sees the courier name and "Contact support".
- **Escalation** goes through `SupportEscalationPort` (LLD M.4 G14: the Sprint 6 adapter writes an admin notification, a log entry and the metric `support.escalation{reason}`). It is not built anywhere yet (G9).

## 4. Implementation Steps

### 0. Workflow (CLAUDE.md §5)

- [x] Create both branches from an up-to-date `origin/main` (US-122 and US-026 are merged, G1), in new worktrees, without touching the main checkouts.
- [x] Follow `Documents/CODING_STANDARDS.md`; keep classes small and single-purpose.

### 1. Backend: database (`V50__pickup_scheduling.sql`; `main` ends at V49, G10)

- [x] `idx_shipments_booking_due` also covers `PICKUP_RESCHEDULED` (drop and recreate with `WHERE status IN ('SHIPPING_PARTNER_SELECTION','PICKUP_RESCHEDULED')`), so the booking job resumes a reschedule whose pickup request failed.
- [x] `ALTER TABLE shipments ADD COLUMN pickup_reminded_at TIMESTAMPTZ` (G9: the not-scheduled reminder and escalation are raised once).
- [x] Seed `PICKUP_DAYS_AHEAD` with `ON CONFLICT DO NOTHING`, like the other `FulfilmentSetting` rows.

### 2. Backend: domain and settings

- [x] `FulfilmentSetting.PICKUP_DAYS_AHEAD("7", "1", "14")`; `FulfilmentSettings.pickupDaysAhead()`.
- [x] `PickupSlot` enum (`shipping.domain` or `order.domain`) with `from` and `to` local times: `MORNING`, `AFTERNOON`, `EVENING` per the G3 decision.
- [x] `PickupWindow` (pure, `Clock` injected, zone `Asia/Kolkata`): the offered dates (today to today + `PICKUP_DAYS_AHEAD`), today offered only while one slot starts more than 2 hours from now, and `isOpen(date, slot)` (a slot is unavailable once less than 2 hours remain before it starts). One class used by options and by validation, so the two never disagree.
- [x] Error codes in `OrderErrors` (or the shared catalogue US-122 adds): `ERROR_INVALID_TIMESLOT` (422), `ERROR_NO_LOGISTICS_AVAILABLE` (409), `ERROR_MAX_PICKUP_RESCHEDULES` (409), `ERROR_INVALID_ADDRESS` (422, reuse); `ERROR_IMAGE_REQUIRED` and `ERROR_ORDER_ACTION_NOT_ALLOWED` are reused.

### 3. Backend: ports and adapters

- [x] `order.application.port.SellerAddressPort` → `user.infrastructure.order.SellerAddressAdapter`: `List<PickupAddressOption> savedOf(sellerId)` (id, label, line1, line2, city, state, pincode, `isDefault`, `complete()` with the `[1-9]\d{5}` pincode rule of `CartAddressPort`), `Optional<...> findOwned(sellerId, addressId)`, `Optional<String> verifiedMobile(sellerId)`.
- [x] `order.application.port.ListingPickupPort` (or a column in the existing order read): the listing's `pickup_address_id`, for the preselection (E.2).
- [x] `order.application.port.PickupBookingPort` → `shipping.infrastructure.order.PickupBookingAdapter`:
  - `PickupState state(orderId)`: shipment status, date, slot, address snapshot, courier name, AWB, `pickup_token`, `label_url`, reschedules used, `booking_error`.
  - `boolean consentGiven(sellerId, addressId, address, phone)`: a `pickup_locations` row exists for this address and hash.
  - `boolean serviceable(orderId, pickupPincode)`: a cached quote between the pickup and delivery pincodes for the confirmed package (US-122's quote port); empty means `ERROR_NO_LOGISTICS_AVAILABLE`.
  - `void schedule(orderId, sellerId, addressId, address, phone, date, slot, consent)`: records consent through `PickupLocationService.recordConsent` when given, then calls `ShipmentPickupScheduler.schedule`.
  - `void reschedule(orderId, sellerId, date, slot)`: see step 4.
- [x] Partner unavailable during the serviceability check (timeout, 5xx): schedule is still accepted and the booking's own `COURIER` step decides (no false "no service in your area"). Recorded in the LLD.

### 4. Backend: shipping changes (on top of US-122)

- [x] `ShipmentPickupScheduler.reschedule(shipmentId, date, slot, actor)`: locks the row, refuses at `PICKUP_MAX_RESCHEDULES` (`ERROR_MAX_PICKUP_RESCHEDULES`), stores the new date and slot, sets `booking_step = PICKUP`, applies `RESCHEDULE_PICKUP` (the counter is incremented by `ShipmentTransitionService` as in B.3.1). US-028's automatic reschedule will call the same method with the `SYSTEM` actor.
- [x] `ShipmentBookingTrigger` also starts the booking on `RESCHEDULE_PICKUP`; `ShipmentBookingService` resumes from `PICKUP` for a `PICKUP_RESCHEDULED` shipment and moves it with `BOOKED` (`PICKUP_RESCHEDULED → PICKUP_SCHEDULED`, no order move, B.4). A refused or failed pickup request after a reschedule keeps the shipment in `PICKUP_RESCHEDULED` with `booking_error` and retries through the job (G7).
- [x] Remove the dev stand-in `POST /api/v1/dev/shipments/{shipmentId}/schedule-and-book` and its service method (G11); move `ShiprocketDeliveryIntegrationTest` and the two dev simulation tests to the real endpoint; update the US-122 testing guide.

### 5. Backend: application (`order.application.service.PickupSchedulingService`)

- [x] `options(sellerId, orderId)`: `requireActive`, `ownedOrder`; refuses an order before `SELLER_PROOF_UPLOADED` (`ERROR_IMAGE_REQUIRED`) or not schedulable (`ERROR_ORDER_ACTION_NOT_ALLOWED`); returns `dates`, `slots` (with `available` per date), `addresses` (preselected: listing pickup address, else default, else first), `consentRequiredFor`, `scheduleBy` (`placedAt + PICKUP_SLA_HOURS`), `reschedulesLeft`, and the courier name the buyer chose (G5).
- [x] `schedule(sellerId, orderId, request)` in one transaction with the order row locked: order in `SELLER_PROOF_UPLOADED` and shipment `SHIPPING_REQUIRED`; `PickupWindow.isOpen`; address owned and complete; verified mobile present (else `ERROR_INVALID_ADDRESS`); `available == true`; `consent == true` when the address has no pickup location yet (`ERROR_VALIDATION`); serviceable; then `PickupBookingPort.schedule`; returns the refreshed card (`SellerOrderQueueService.view`).
- [x] `schedule(sellerId, orderId)` read: the schedule (`state`, date, slot, address, courier `{ name, awb, trackingUrl }`, `pickupToken`, `labelUrl`, `reschedulesLeft`, `bookingError`, agent name and phone when present).
- [x] `reschedule(sellerId, orderId, request)`: order `PICKUP_SCHEDULED`, shipment `PICKUP_SCHEDULED` or `PICKUP_FAILED`; `PickupWindow.isOpen`; `available == true`; then `PickupBookingPort.reschedule`.
- [x] Metrics: `pickup.scheduled{result}`, `pickup.rescheduled{result}`.

### 6. Backend: API (`order.api.PickupController`, under `/api/v1/seller/orders/{orderId}/pickup`)

- [x] `GET .../pickup/options`, `POST .../pickup` (202), `GET .../pickup`, `POST .../pickup/reschedule` (202), as LLD E.3.
- [x] DTOs with Bean Validation: `SchedulePickupRequest(@NotNull LocalDate date, @NotNull PickupSlot slot, @NotNull UUID addressId, boolean available, Boolean consent)`, `ReschedulePickupRequest(date, slot, available)`; `PickupOptionsResponse`, `PickupScheduleResponse`.
- [x] OpenAPI annotations and the error table of E.3 on each operation.

### 7. Backend: notifications and SLA

- [x] `PICKUP_SCHEDULED` to the seller on the first `BOOKED` and after each reschedule (courier, item, date; channel `orders`): `PushPolicy` and `PushCopy` rows (English and Hindi), listener on `ShipmentStatusChangedEvent`.
- [x] `PICKUP_ESCALATED` (`ERROR_PICKUP_DELAYED` text) to the seller.
- [x] `SupportEscalationPort` and its Sprint 6 adapter (G9) in `shipping.application.port` with a Sprint 6 adapter (admin notification, log entry, `support.escalation{reason}`), reasons `PICKUP_NOT_SCHEDULED`, `PICKUP_OVERDUE`.
- [x] `PickupSlaJob` (every 15 minutes, `FOR UPDATE SKIP LOCKED`), as E.5: (1) delivery orders in `SHIPPING_MODE_SELECTED`, `SELLER_PACKING_PENDING` or `SELLER_PROOF_UPLOADED` with shipment `SHIPPING_REQUIRED` past `placedAt + PICKUP_SLA_HOURS`: one seller reminder and `PICKUP_NOT_SCHEDULED`, marked by `pickup_reminded_at`; (2) shipments scheduled but not `PICKED_UP` by the end of the pickup date + 1 day: `escalated_at`, `PICKUP_OVERDUE`, `PICKUP_ESCALATED` to the seller. Each raised once per shipment and reason.

### 8. Mobile: data (`lib/features/order/`)

- [x] Entities `PickupOptions`, `PickupSlotOption`, `PickupAddressOption`, `PickupSchedule` (`domain/entities/pickup.dart`).
- [x] `SellerOrderRepository`: `pickupOptions`, `schedulePickup`, `pickupSchedule`, `reschedulePickup`; implementation, mock (sample-data mode), `api_constants`.
- [x] Error mapping for the four codes to the story's texts.

### 9. Mobile: presentation (`features/order/presentation/pickup/`)

- [x] `SchedulePickupScreen` (route `RouteNames.sellerOrderPickup(id)`, `/seller/orders/:id/pickup`, also reschedule mode with `?mode=reschedule`), laid out as the Make design (header, pickup address card, "Select Date" chips, "Select Time Slot" grid, "Logistics Partner" card, "Confirm Pickup"), plus what the story and LLD require and Make lacks, built from design-system parts:
  - address card is tappable: a sheet with the saved addresses (preselected marked, incomplete ones flagged) and "Add a new address", which opens US-113's `AddressFormSheet` and selects the saved result;
  - slot chips disabled with a reason when `available` is false;
  - "I will be available at this address during this slot" checkbox (required);
  - the courier-sharing consent text for an address used for the first time (required);
  - "Schedule by {time}" hint while the deadline is ahead; reschedules left in reschedule mode (date and slot only, address read-only).
- [x] After 202: "Arranging your pickup…" state; refresh on `order.updated`, or poll `GET .../pickup` every 5 seconds for up to 1 minute; then the Make "Pickup Scheduled!" page with date, slot, courier and AWB, or the booking error with "Try again". On timeout: "We'll notify you when the pickup is booked" and back to Incoming Orders.
- [x] `PickupScheduleSheet` (View Schedule): date, slot, address, courier, AWB, agent name and phone when present (else "Contact support"), "Track" (tracking URL), "Download label" when `labelUrl` is present, "Reschedule" while reschedules remain.
- [x] `ProviderNotifier`s: `PickupController` (`NotifierProvider.autoDispose.family` by order id), like `PackingController`.
- [x] Incoming Orders: `schedulePickup` and `reschedulePickup` push the screen, `viewSchedule` opens the sheet; on success, refresh and show "Pickup booked"; remove the "coming soon" branch for these three; route guard as for packing (`ACTIVE` only).
- [x] US-026 hand-off (G8): after "Submit Proof & Schedule Pickup" succeeds, open Schedule Pickup directly instead of returning to Incoming Orders.
- [x] Strings in `app_en.arb` and `app_hi.arb`; `flutter gen-l10n`.

### 10. Documentation (CLAUDE.md §5.10)

- [x] LLD Part E "As built" (E.8) with every deviation; Part 0 settings and errors; change-log row 0.8; A.12 and D.7 hand-offs closed.
- [x] `user-stories.md` US-027 "Built" note; US-112 and US-026 notes updated (buttons no longer "coming soon"); `Sprint-plan.md` row.
- [x] `Manual Testing Guides/US-027-Testing-Guide.md`.

### 11. Quality gates (CLAUDE.md §5.7, §5.8)

- [x] Backend: `mvn verify`, `mvn checkstyle:check`, SonarQube scan; fix everything new.
- [x] Mobile: `dart format lib test`, `flutter analyze`, `flutter test --coverage`; coverage of new code above 90%.

## 5. Test Plan

| Area | Cases (mapped to AC, edge cases, rules) |
|---|---|
| `PickupWindowTest` | Dates today to +7 in India time across midnight UTC; today hidden when the last slot starts within 2 hours; slot closed at exactly 2 hours (edge); `PICKUP_DAYS_AHEAD` changed to 3; past date and date beyond the window refused (edge "past date or time"). |
| `PickupSchedulingServiceTest` | Options: preselection order (listing address, default, first), incomplete address flagged, `consentRequiredFor`, `scheduleBy`, `reschedulesLeft`, courier name. Schedule: happy path returns 202 card with `ARRANGING_PICKUP`; before packing done → `ERROR_IMAGE_REQUIRED`; already scheduled or self-pickup → `ERROR_ORDER_ACTION_NOT_ALLOWED`; another seller's order → `ERROR_ORDER_NOT_FOUND`; suspended account refused; unknown or closed slot → `ERROR_INVALID_TIMESLOT`; address of someone else, incomplete, no pincode, no verified mobile → `ERROR_INVALID_ADDRESS`; `available` false or missing consent on a new address → `ERROR_VALIDATION`; consent not asked again for a known address; not serviceable → `ERROR_NO_LOGISTICS_AVAILABLE`; partner timeout during the check → accepted. Reschedule: from `PICKUP_SCHEDULED` and `PICKUP_FAILED`; third reschedule → `ERROR_MAX_PICKUP_RESCHEDULES` (counter shared with a system reschedule); address unchanged. |
| `ShipmentPickupSchedulerTest` (extended) | Reschedule sets `booking_step = PICKUP`, increments the counter once, refuses at the limit. |
| `ShipmentBookingServiceTest` (extended) | A rescheduled shipment sends only a new pickup request and moves to `PICKUP_SCHEDULED` without an order move; failure keeps `PICKUP_RESCHEDULED` with `booking_error` and a next try. |
| `PickupSlaJobTest` | Not scheduled at `placedAt + 48 h` → one reminder and one escalation, `pickup_reminded_at` set; scheduled but not picked up by date + 1 day → `escalated_at`, `PICKUP_ESCALATED`; second run raises nothing; self-pickup and picked-up orders ignored. |
| Notifications | `PICKUP_SCHEDULED` after the first booking and after a reschedule; `PICKUP_ESCALATED`; push policy and Hindi copy rows. |
| `PickupControllerTest` (WebMvc) | Four endpoints: 202 and 200 shapes, Bean Validation (`VALIDATION_ERROR`), error codes and statuses of E.3, 401 and 403. |
| `SellerPickupIntegrationTest` (Testcontainers, `provider=mock`) | Packed order → options → schedule → booking with the mock adapter → order `PICKUP_SCHEDULED`, courier, AWB, label; booking failure (delivery PIN starting with `9`) returns to `SHIPPING_REQUIRED` with `bookingError` and "Schedule Pickup" on the card; reschedule sends only a new pickup request; consent row created once per address; migration applies. |
| Mobile repository and controller tests | JSON mapping, error mapping for each code, polling stops on success, failure and after 1 minute. |
| `SchedulePickupScreenTest` | Date chips (today hidden case), slot chips disabled, address sheet with preselection and "Add a new address", availability checkbox and consent required before "Confirm Pickup" enables, waiting state, success page, error with "Try again", reschedule mode (address read-only, reschedules left), Hindi at 200% text without overflow, accessibility labels. |
| `PickupScheduleSheetTest` | Fields, "Contact support" without agent phone, "Download label" only with `labelUrl`, "Reschedule" hidden at the limit. |
| Updated tests | Incoming Orders (three buttons open the flow, no "coming soon"), route guard, all-screens accessibility, screen headings, packing screen hand-off (G8). |

## 6. Validation Checklist

- [x] AC: "Schedule Pickup" opens the screen only after proof upload; date today to +7; slot; address with default preselected, another saved one, or a new named one.
- [x] AC: confirm sends the request to the partner (booking with the mock adapter end to end) and the seller gets confirmation with date, slot, courier and AWB (screen and `PICKUP_SCHEDULED` notification).
- [x] AC: partner name and contact shown (courier name, agent details when given, else "Contact support"); tracking initiated (AWB, order `PICKUP_SCHEDULED`, tracking link).
- [x] Edge cases: no service in area (before and after booking); past date or time; incomplete address (form opens); courier did not come (SLA escalation, `ERROR_PICKUP_DELAYED`); reschedule.
- [x] Rules: 48-hour scheduling deadline escalated; valid address required; availability confirmed; 2 reschedules shared with automatic ones; escalation when not picked up.
- [x] Error codes and texts exactly as the story, English and Hindi.
- [x] No code writes `orders.status` or `shipments.status` outside the two transition services.
- [x] Seller sees only their own orders; suspended accounts refused; consent stored once per address; logs carry ids only.
- [x] Coverage above 90% on new code; checkstyle, Sonar, `flutter analyze` and format clean.
- [x] LLD, user stories, sprint plan, testing guide updated; US-112 and US-026 hand-offs closed.

## 7. Open Gaps / Questions

All gaps were answered by the product owner on 2026-11-29: G1 resolved (US-122 merged), G2 to G13 agreed as recommended.

| # | Gap | Decision |
|---|---|---|
| G1 | **US-122 was not merged.** Scheduling calls its `ShipmentPickupScheduler`, `PickupLocationService` and `ShipmentBookingService`. | **Resolved 2026-11-29:** US-122 is merged (backend PR #98, Documents PR #312) and US-026 mobile (PR #91) too. Branch both repos from the current `main`. |
| G2 | **Module placement** is not named in the LLD. | **Agreed:** seller endpoints and the service in `order` (as packing); shipment and pickup-location work in `shipping` through `PickupBookingPort`; addresses through `SellerAddressPort` (section 3). |
| G3 | **Time slots: the design differs from the LLD.** Make: four slots, 9–12, 12–3, 3–6, 6–9 PM, one marked "Full". LLD (G8, proposed): three, 10–13, 13–16, 16–19, no capacity. Shiprocket takes a date only, so there is no real "Full". | **Agreed:** the LLD's three slots, no "Full"; a slot is unavailable only when it starts within 2 hours. Update the LLD's M.4 G8 to decided. |
| G4 | **Today: the design differs from the story.** Make offers tomorrow to +7; the story and LLD offer today to +7. | **Agreed:** follow the story and LLD; today only while a slot starts more than 2 hours away. |
| G5 | **Logistics partner card.** Make shows a static "ValueX Logistics / Tracked • Insured • Door-to-door". With US-122 the buyer has already picked the courier. | **Agreed:** show the order's courier name with the Make sub-line; "Shiprocket" is not shown. |
| G6 | **Make has a single fixed address card and no availability checkbox or consent text**; its "Pickup Scheduled!" page appears at once, but booking is asynchronous. | **Agreed:** keep the Make layout, make the address card open a chooser, add the checkbox and consent text with design-system parts, and show "Arranging your pickup…" before the success page. |
| G7 | **Reschedule booking path is not in US-122** (confirmed on `main`: `ShipmentBookingTrigger` reacts to `START_BOOKING` only, the due index covers `SHIPPING_PARTNER_SELECTION` only). | **Agreed:** US-027 extends the trigger, the booking resume and the job index (steps 1 and 4). A failed new pickup request stays in `PICKUP_RESCHEDULED` and retries; the old date stays on the schedule with the error. |
| G8 | **US-026 hand-off.** Packing returns to Incoming Orders with "Schedule the pickup next"; its button says "Submit Proof & Schedule Pickup". | **Agreed:** open Schedule Pickup directly after a successful submit. |
| G9 | **`SupportEscalationPort` does not exist** on `main` (LLD M.4 G14). | **Agreed:** build the Sprint 6 adapter here: admin notification, log entry, metric `support.escalation{reason}`; no escalation table. Once per shipment and reason: `PICKUP_OVERDUE` uses `shipments.escalated_at`; `PICKUP_NOT_SCHEDULED` (raised before any pickup exists) needs its own marker, the new column `shipments.pickup_reminded_at` in V50 (step 1). |
| G10 | **Migration number.** | **Agreed:** `main` ends at `V49__shipping_partner.sql`, so this story uses `V50__pickup_scheduling.sql` (re-check when the branch is created). |
| G11 | **Dev stand-in `schedule-and-book`** from US-122 (`DevShipmentSimulationController` and `DevShipmentSimulationService`). | **Agreed:** remove the endpoint and its service method with this story. `ShiprocketDeliveryIntegrationTest`, `DevShipmentSimulationControllerTest`, `DevShipmentSimulationServiceTest` and the US-122 testing guide switch to the real `POST /seller/orders/{id}/pickup`. The other dev endpoints (`/dev/orders`, `/dev/logistics/{awb}/events`, `GET /dev/shipments/{id}`) stay. |
| G12 | **Courier agent name and phone** ("I see partner name and contact"). Shiprocket may not send them (LLD G10, to verify). | **Agreed:** show them when a `PICKUP_ASSIGNED` event carries them; otherwise the courier name and "Contact support". No new partner call. |
| G13 | **View Schedule has no Make design.** | **Agreed:** build `PickupScheduleSheet` from design-system parts, matching the Make screen's cards. |

## 8. Implementation Notes (as built, 2026-11-29)

Branches `feature/US-027-pickup-scheduling` in valuex-backend (`wt/US-027-backend`) and valuex-mobile (`wt/US-027-mobile`). The full list of differences from the LLD is in [LLD E.8](../LLD/Sprint-6-Shipping-Delivery-LLD.md); the ones that differ from this plan:

| Plan | As built | Why |
|---|---|---|
| G9: an admin notification, a log entry and a metric | A log line and the metric only | There is no admin user list or inbox; owner decision 2026-11-29 |
| Step 1: no escalation table; `pickup_reminded_at` | As planned, plus `reschedule_date` and `reschedule_slot` on `shipments` | G7 says the old date stays while the new one is pending; the requested date needs its own place |
| G7: a failed new pickup request "retries" | Retries with the usual back-off; after five runs or a refusal the shipment goes back to `PICKUP_SCHEDULED` (`BOOKED`, note "reschedule failed") with the old date and `booking_error` | `PICKUP_RESCHEDULED` has no other way out in the state machine; the seller can then try another date |
| Step 3: serviceability inside the locked transaction | Before the locks | A partner call must never hold a row lock |
| Step 5: phone "verified mobile" | `users.mobile` (the OTP-verified sign-up number) | The only mobile on the account |
| Step 7: reminder text | New notification type `PICKUP_SCHEDULE_REMINDER` | LLD E.5 names a reminder but no type |
| Step 9: "Track" and agent phone on View Schedule | No Track button; "Contact support" | Tracking is US-029; Shiprocket gives no agent details (G12) |
| Step 9: "Download label" | Copies the label link | The app has no browser plug-in; adding one was out of scope |
| Step 9: refresh on `order.updated` | Polling only (5 s, up to 1 minute) | The app has no realtime order topic yet |
| Step 9: in-app texts | Also the three pickup notifications in English and Hindi, with a courier icon | Consistency with the listing messages |
| Endpoint shapes | Options: availability per date, consent per address, `mode` and `current`; POSTs return the order card | Simpler for the app; recorded in LLD E.8 |

**Results:**
- Backend `mvn clean verify`: 4,504 tests, 0 failures, 13 skipped; Checkstyle 0 violations; new classes 98.3% line coverage; SonarQube: no new issues (only the existing `JwtTokenProvider` one).
- Mobile: `flutter analyze` clean, `dart format` clean; full suite 2,620 passed with the 2 known `google_accessibility_test` failures; new pickup files 96.2% line coverage.

**Documents updated:** LLD 0.9 (E.8, 0.3, 0.5, A.12 note, C.14 note, M.4 G8 and G14); `user-stories.md` (US-027 built note, US-026 and US-112 notes); `Sprint-plan.md` (US-027 and US-112 rows); `Manual Testing Guides/US-027-Testing-Guide.md` (new); `Manual Testing Guides/US-122-Testing-Guide.md` (TC-007 uses the real endpoint).

**Status:** Approved (2026-11-29, by the product owner; G1 resolved, G2 to G13 agreed) · Built (2026-11-29)

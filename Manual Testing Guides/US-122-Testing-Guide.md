# US-122 — Shiprocket Delivery Integration: QA Testing Guide

**Sprint 6 · Shipping & Delivery**

Manual checks of delivery eligibility, the packed size on Item Details, the courier list with the markup, the courier
choice on the cart line, the booking of the shipment, and the tracking events, first with the **dummy courier**
(`mock`), then once against a **Shiprocket sandbox or test account** when one exists.

> **What this story ships:** the delivery policy per category in the database, the packed weight and size on Item
> Details, the courier list on the delivery screen (price plus the Admin markup), the buyer's choice of courier, the
> resumable booking of the pickup with the courier partner, the logistics webhook with polling as the fallback, and the
> tracking events applied to the shipment. Design: `Documents/LLD/Sprint-6-Shipping-Delivery-LLD.md` Part C (C.14 for
> what was built). Plan: `Documents/US-Implementation-Plans/US-122-Implementation-Plan.md`.
>
> **Not testable yet:** checkout and payment (US-021, US-091), the seller's packing and pickup screens (US-026, US-027),
> the buyer's tracking screen (US-029), failed-delivery handling (US-032) and cancelling a booking (Sprint 7). A
> **dev-only** endpoint creates the order and a second one books the pickup (TC-006 and TC-007); they exist only in the
> `dev` and `test` profiles. **Shiprocket itself has not been called by any automated test** (the credentials were not available to the build), so
> TC-012 is the first real check of its field names; file differences found there against LLD G19.

| Setting | Value |
|---|---|
| Migrations | `V48__delivery_eligibility.sql`, `V49__shipping_partner.sql` |
| Provider | `SHIPPING_PROVIDER` = `mock` (dev default), `stub` (flat-rate quote, no booking), `shiprocket` (real; needs `SHIPROCKET_API_EMAIL`, `SHIPROCKET_API_PASSWORD`, `SHIPROCKET_WEBHOOK_TOKEN`; optional `SHIPROCKET_BASE_URL`, `SHIPROCKET_PICKUP_EMAIL`) |
| Settings (`platform_settings`) | `SHIPPING_MARKUP_PERCENT` (10), `QUOTE_CACHE_MINUTES` (30), `TRACKING_POLL_MINUTES` (30) |
| Dummy courier | Couriers `101`, `102`, `103`; a delivery PIN that starts with `9` is not serviceable |
| Backend tests | `mvn test "-Dtest=Shiprocket*,Shipment*,Logistics*,PartnerShippingQuoteAdapterTest,QuoteCacheTest,ShippingMarkupTest,PickupLocation*Test,MockLogisticsAdapterTest,ListingPackageValidatorTest,CategoryLeafTest,TaxonomySourceLoaderTest,DeliveryChoiceServiceTest,DeliveryOptionsServiceTest"` (Docker must run for the integration tests; set `JAVA_TOOL_OPTIONS="-Duser.timezone=UTC"` first) |
| Mobile tests | `flutter test test/features/cart test/features/listing` |
| Live check | `SHIPROCKET_API_EMAIL`, `SHIPROCKET_API_PASSWORD` set, then `mvn test -Dtest=ShiprocketLiveSmokeTest` (add `SHIPROCKET_SMOKE_BOOK=true` to create a real test order) |

**Setup for the app checks:** run the backend with the `dev` profile (`SHIPPING_PROVIDER` unset gives `mock`) and
`valuex.checkout.enabled=true`, the mobile app against it, two accounts (a **seller** and a **buyer**), the seller with a
saved address with a PIN code, the buyer with a saved address (for example `560001`). Replace `{seller}` and `{buyer}`
below with their access tokens. Only categories marked `ELIGIBLE` offer delivery; a phone category is eligible in the
shipped taxonomy.

---

## Test Scenarios Overview

| TC | Scenario | Expected Result |
|---|---|---|
| TC-001 | The backend starts and applies V48 and V49 | Migrations succeed; settings seeded |
| TC-002 | Delivery policy per category | Eligible, not eligible and unknown categories behave as designed; vehicles and Real Estate never ship |
| TC-003 | Item Details asks for the packed size | Fields shown and required only for deliverable categories, limits enforced |
| TC-004 | Courier list on the delivery screen | Couriers listed with the markup, cheapest first, Cheapest and Fastest marked |
| TC-005 | Courier choice is saved | The pick is stored, shown in the cart, and re-checked on save |
| TC-006 | Dev order for the shipment | An order and a shipment are created from the cart line |
| TC-007 | Booking (dummy courier) | The shipment is booked with an AWB, courier, pickup date and label |
| TC-008 | Booking failures | Retries, final failure and the seller's card message |
| TC-009 | Substitute courier | The closest courier is booked when the chosen one is gone |
| TC-010 | Tracking events | Events move the shipment and the order; duplicates are ignored |
| TC-011 | Webhook security | A wrong or missing secret is refused |
| TC-012 | Against Shiprocket (sandbox) | Login, courier list, limits, and the booking chain work |
| TC-013 | Languages, large text, screen reader | English and Hindi, 320 px and 200 % text, labels and tap targets |
| TC-014 | Regression | Cart, delivery choice, self-pickup, listing posting |

---

## TC-001 — Migrations and Settings

1. Start the backend on your dev database.
2. Check:
   ```sql
   SELECT version, description, success FROM flyway_schema_history WHERE version IN ('47','48') ORDER BY 1;
   SELECT setting_key, setting_value FROM platform_settings
   WHERE setting_key IN ('SHIPPING_MARKUP_PERCENT','QUOTE_CACHE_MINUTES','TRACKING_POLL_MINUTES');
   ```
   **Expect** two successful rows and the values `10`, `30`, `30`.
3. `SELECT delivery_eligibility, COUNT(*) FROM categories WHERE level = 3 GROUP BY 1;` **Expect** `ELIGIBLE` and
   `NOT_ELIGIBLE` after the taxonomy import (`UNKNOWN` only for a blank CSV value).

## TC-002 — Delivery Policy

1. Pick one `ELIGIBLE` and one `NOT_ELIGIBLE` category from the query above.
2. For each, call `GET /api/v1/categories/{code}/listing-schema` as the seller.
   **Expect** `deliveryEligible: true` for the eligible one, `false` for the other.
3. Check a whole-vehicle category and a Real Estate category: **expect** `NOT_ELIGIBLE` whatever the CSV said.
4. Set a category to `UNKNOWN` (`UPDATE categories SET delivery_eligibility = 'UNKNOWN' WHERE code = '...'`) and open a
   cart line of that category's listing in the delivery screen (TC-004). **Expect** delivery refused with
   "Delivery is not available for this item" and self-pickup unaffected. Put the value back afterwards.

## TC-003 — Packed Weight and Size on Item Details

1. As the seller, start a listing in an **eligible** category and open Item Details.
   **Expect** a group "PACKED SIZE AND WEIGHT" with help text and four fields: Weight (kg), Length (cm), Breadth (cm),
   Height (cm). The fields are not shown for a non-eligible category.
2. Fill everything else, leave the four empty. **Expect** the button stays disabled; typing a field then clearing it
   shows the hint under the group.
3. Try values: weight `0`, `0.04`, `31`, `1.2345`; a side `0`, `0.9`, `151`, `10.55`.
   **Expect** "Enter a weight from 0.05 to 30 kg" or "Enter each side from 1 to 150 cm". Letters cannot be typed.
   Valid edges: weight `0.05` and `30`, side `1` and `150`, a comma as the decimal mark is accepted.
4. Enter `1.5`, `30`, `20`, `10` and continue. Re-open Item Details from My Listings. **Expect** the same values back
   (`1.5`, `30`, `20`, `10`, no trailing zeros).
5. API check: `PUT /api/v1/listings/{id}/details` for an eligible category without the package fields.
   **Expect** 422 `ERROR_PACKAGE_REQUIRED`; with a weight of 31, `ERROR_PACKAGE_WEIGHT_INVALID`; with a side of 151,
   `ERROR_PACKAGE_SIZE_INVALID`.
6. Database: `SELECT package_weight_kg, package_length_cm, package_breadth_cm, package_height_cm FROM listings WHERE id = '...'`.
   Trying to set only some of the four to a value is refused (`chk_listings_package`).

## TC-004 — Courier List on the Delivery Screen

1. As the buyer, put the seller's listing (from TC-003, published) in the cart and open the delivery screen from the
   cart line. Choose **Delivery** and pick the saved address `560001`.
2. **Expect** "Choose a courier", the two chips "Cheapest first" and "Fastest first", and three couriers. Each shows its
   name, price, "Arrives by <date>" and a "Cheapest" or "Fastest" label. The cheapest is selected.
3. Tap "Fastest first". **Expect** the list reorders by earliest date, then price. Tap "Cheapest first" to go back.
4. Check the price: `SELECT setting_value FROM platform_settings WHERE setting_key = 'SHIPPING_MARKUP_PERCENT'` is 10.
   **Expect** every price to be the courier's rate plus 10 %, rounded up to the whole rupee. Change it
   (`UPDATE platform_settings SET setting_value = '7.5' WHERE setting_key = 'SHIPPING_MARKUP_PERCENT'`), restart the
   backend, reopen the screen. **Expect** the new markup applied (the courier list itself is cached 30 minutes, the
   markup is not part of the cache).
5. Choose an address whose PIN starts with `9`. **Expect** "Delivery is not available to this PIN code. Try another
   address" and Save disabled.
6. Make the listing's item too heavy through the database (`UPDATE listings SET package_weight_kg = 31 ...` is refused;
   instead set the category to `NOT_ELIGIBLE`) and reopen. **Expect** "Delivery is not available for this item".
7. If the courier's price is above the item's agreed price, **expect** the notice "Shipping costs more than this item".
8. With `SHIPPING_PROVIDER=stub`: **expect** no courier list, one price "Shipping ₹60" and a date, as before.

## TC-005 — Courier Choice

1. In the delivery screen choose the **second** courier, tick the terms, tap Save.
   **Expect** "Delivery choice saved", back in the cart, and the line reads "Delivery by <courier>, ₹<cost>, by <date>".
   The terms text says the buyer's name, phone and delivery address are shared with the courier.
2. Database: `SELECT shipping_courier_id, shipping_courier_name, shipping_amount, terms_version FROM cart_items WHERE id = '...'`.
   **Expect** the chosen courier, the marked-up cost and `DELIVERY-2`.
3. Reopen the screen. **Expect** the same courier preselected. Change the address; **expect** the terms checkbox cleared
   and the list refreshed. Selecting another courier also clears the checkbox.
4. Send a courier that is not in the list: `PUT /api/v1/cart/items/{id}/delivery` with `courierId: "999"` (same address,
   terms accepted). **Expect** 409 `ERROR_COURIER_NOT_AVAILABLE`. In the app this is the case when the pick was
   removed by the partner between viewing and saving; the message "This courier is no longer available. Please choose
   another" appears, the pick is cleared and the list reloads (covered by the delivery screen test of the same name).
5. Change the shipping cost between viewing and saving (change the markup, wait for the settings cache). **Expect**
   `ERROR_SHIPPING_CHANGED` with the new cost, as before.

## TC-006 — Dev Order for the Shipment (stand-in for checkout)

With the cart line of TC-005 saved:
```http
POST /api/v1/dev/orders
Authorization: Bearer {buyer}
{ "cartItemId": "<cart item id>" }
```
**Expect** 200 with `orderId`, `orderNumber`, `shipmentId` and a status. The order carries the chosen courier and the
marked-up shipping amount; the shipment is `SHIPPING_REQUIRED`:
```sql
SELECT o.order_number, o.shipping_courier_name, o.shipping_amount, s.status, s.quoted_cost, s.courier_id
FROM orders o JOIN shipments s ON s.order_id = o.id WHERE o.id = '<orderId>';
```
A call with another buyer's cart item answers 404 `ERROR_CART_ITEM_NOT_FOUND`. The endpoint does not exist with the
`prod` profile (404).

## TC-007 — Booking With the Dummy Courier

> **Changed by US-027 (2026-11-29):** the dev stand-in `schedule-and-book` is removed. Pack the order (US-026 guide)
> and schedule the pickup through the seller's real endpoint (US-027 guide TC-006), then read the shipment:

```http
POST /api/v1/seller/orders/{orderId}/pickup
Authorization: Bearer {seller}
{ "date": "<tomorrow>", "slot": "MORNING", "addressId": "<seller address>", "available": true, "consent": true }

GET /api/v1/dev/shipments/{shipmentId}
```
**Expect** 202 with the order card tagged `ARRANGING_PICKUP`, then (within seconds) the shipment view: `status` `PICKUP_SCHEDULED`, `bookingStep` `DONE`, an `awb`, the courier id and
name the buyer picked, `courierSubstituted` false, `quotedCost` and `bookedCost`, `pickupDate` and a `labelUrl`.
`GET /api/v1/dev/shipments/{shipmentId}` shows the same, and the order is `PICKUP_SCHEDULED`.
```sql
SELECT status, booking_step, booking_attempts, awb, courier_name, pickup_token, label_url, pickup_location_id
FROM shipments WHERE id = '<shipmentId>';
SELECT status, partner_nickname FROM pickup_locations WHERE seller_id = '<seller>';
```
**Expect** one `ACTIVE` pickup location named `VX-...` (no personal data in the name). Book a second order from the
same seller address: **expect** the same pickup location reused. Schedule the same order again:
**expect** 409 `ERROR_ORDER_ACTION_NOT_ALLOWED`, no second AWB and no second partner order.

## TC-008 — Booking Failures

These need the dummy courier's failure switches, which are set in the automated tests (`ShiprocketDeliveryIntegrationTest`
and `ShipmentBookingServiceTest`). To see the behaviour by hand, stop the courier by pointing `SHIPPING_PROVIDER=shiprocket`
at a wrong `SHIPROCKET_BASE_URL` for a dev run:
1. Book as in TC-007. **Expect** the shipment stays in booking with `booking_attempts` 1 and `booking_next_try_at` in
   about a minute; `booking_error` is empty until the last try.
2. After five failed runs (1, 5, 15, 60, 240 minute waits; shorten them with `valuex.shipping.job.booking-interval-ms`
   and update `booking_next_try_at` in the database) **expect** the shipment `BOOKING_FAILED` with
   `booking_error = ERROR_SHIPMENT_CREATION_FAILED`, a notification to the seller, and the seller's incoming order card
   showing the reason.
3. A delivery PIN the courier rejects at booking: **expect** `BOOKING_FAILED` at once with `ERROR_INVALID_ADDRESS`.

## TC-009 — Substitute Courier

The dummy courier can drop a courier between the quote and the booking (`MockLogisticsAdapter.dropCourier`), which only
the automated tests switch. Run `mvn test "-Dtest=ShiprocketDeliveryIntegrationTest"` and read the substitute-courier
test. **Expect** the closest courier by price and date booked, `courier_substituted = true`, the buyer's price
unchanged, and the metric `shipping.shipment.substituted` incremented.

## TC-010 — Tracking Events

1. For the booked shipment (AWB from TC-007) send events as the courier would:
   ```http
   POST /api/v1/dev/logistics/{awb}/events
   Authorization: Bearer {seller}
   { "statusLabel": "Out For Pickup", "location": "Pune" }
   ```
   Then `Picked Up`, `In Transit`, `Out For Delivery`, `Delivered`.
   **Expect** after each one the shipment status and the order status moving (`PICKUP_ASSIGNED`, `PICKED_UP`,
   `IN_TRANSIT`, `OUT_FOR_DELIVERY`, `DELIVERED`) and rows in `shipment_status_history`.
2. Send `Picked Up` twice. **Expect** one stored event (`shipment_events` unique on partner and dedupe key) and no second move.
3. Send `Delivered` before `Out For Delivery` on a fresh shipment. **Expect** the missing steps written with the note
   `inferred`.
4. Send an unknown label (`Package Sniffed`). **Expect** the event stored, `outcome` `IGNORED`, the shipment unchanged.
5. Send an event for an AWB that does not exist. **Expect** the event stored as `UNKNOWN_SHIPMENT`, no error to the sender.
6. Polling: set `valuex.shipping.job.poll-interval-ms=10000` and make a moving shipment's `last_event_at` older than six
   hours. **Expect** the poll job to ask the partner and store events with `source = 'POLL'`.
7. Retention: `UPDATE shipment_events SET received_at = NOW() - INTERVAL '181 days'` for an applied event and run the
   retention job. **Expect** it deleted; `shipment_status_history` is untouched.

## TC-011 — Webhook Security

```http
POST /api/v1/webhooks/logistics
x-api-key: <SHIPROCKET_WEBHOOK_TOKEN>
Content-Type: application/json
{ "awb": "...", "current_status": "In Transit", "current_timestamp": "2026-11-28 10:00:00", "order_id": "..." }
```
1. Right secret, known AWB: **expect** 200 and a stored event.
2. Missing or wrong `x-api-key`: **expect** 401 and nothing stored.
3. A body larger than 64 KB: **expect** a refusal and nothing stored.
4. Unknown AWB: **expect** 200 (so the partner does not keep retrying).
5. The path must not be reachable without a token for any other route: `GET /api/v1/dev/shipments/{id}` without a token is 401.

## TC-012 — Against a Shiprocket Sandbox or Test Account

Do this once with the API user's credentials (Shiprocket panel, Settings, API, "Add API user"; the e-mail must differ from the
panel login). **Use a test account: step 4 creates real orders.**
1. Set `SHIPROCKET_API_EMAIL`, `SHIPROCKET_API_PASSWORD`, `SHIPROCKET_WEBHOOK_TOKEN` (a long random string), then run
   `mvn test -Dtest=ShiprocketLiveSmokeTest`. **Expect** login and the courier list to pass. Note the printed
   couriers for 30 kg with 150 cm sides and for 0.05 kg with 1 cm sides: Shiprocket may refuse one of them; if so,
   record the real limits against LLD G5 and G19.
2. Start the backend with `SHIPPING_PROVIDER=shiprocket` and the same variables. **Expect** startup to fail with a clear
   message when one of the three is missing.
3. Repeat TC-004 with a real pickup and delivery PIN. **Expect** real couriers, prices and dates; the volumetric weight
   divisor (5000 in the code) matches Shiprocket's quotes for a bulky item.
4. Run `SHIPROCKET_SMOKE_BOOK=true mvn test -Dtest=ShiprocketLiveSmokeTest`. **Expect** a pickup location, an order, an
   AWB, a pickup request and a label. Check the order in the Shiprocket panel. Cancel it there.
5. In the panel (Settings, API, Webhooks) set the webhook URL to the public address of
   `/api/v1/webhooks/logistics` and the token to `SHIPROCKET_WEBHOOK_TOKEN`; use the panel's test button. **Expect**
   200 and a stored event. (The path contains none of the words the panel refuses.)
6. Compare the statuses Shiprocket sends with the table in LLD C.7.1; send the differences to the developer (G19).

## TC-013 — Languages, Large Text, Screen Reader

1. Switch the app to Hindi. **Expect** the courier list, chips, hints, package labels and the new messages in Hindi
   (the consent sentence in the terms needs a native speaker's review before launch).
2. Set the phone's font size to the largest and the screen to 320 px wide (or the narrowest emulator). **Expect** no
   clipped or overlapping text on the delivery screen and Item Details.
3. With TalkBack or VoiceOver on the delivery screen: **expect** each courier read as one button with its name, price,
   date and label, and its selected state; the chips as buttons; the package fields with their labels.

## TC-014 — Regression

1. Self-pickup, Pay Now and Pay at Pickup still save as before (US-020).
2. A listing in a non-deliverable category posts without the package fields.
3. Posting a listing, editing a published listing and My Listings behave as before.
4. Cart with several lines: each keeps its own delivery choice and courier.
5. With `SHIPPING_PROVIDER=stub`: the Sprint 5 flow (flat rate, no courier list) still works and bookings are refused
   with `ERROR_SHIPMENT_CREATION_FAILED`.

---

## Known Limits (not bugs)

- No checkout, payment, seller packing or pickup screens, and no buyer tracking screen yet: use the dev endpoints above.
- Shiprocket field names, status labels, the volumetric divisor and the weight and size limits are unverified until
  TC-012 is done (LLD G19, G5).
- A cancelled booking is not supported; support removes it in the Shiprocket panel (LLD G12, Sprint 7).
- Pickup and delivery time slots are a preference only; Shiprocket takes a date (LLD G8).
- Existing listings in eligible categories have no packed size and show "Delivery is not available for this item"
  until the seller edits them (with `shiprocket` as the provider only).

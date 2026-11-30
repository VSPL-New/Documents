# US-030 — Buyer Receives Item and Uploads Proof: QA Testing Guide

**Sprint 6 · Shipping & Delivery**

Manual checks of what the buyer sees and can do once the item arrives:
- the 7-day window to confirm or report a problem;
- the "Your item is delivered" message;
- the **Confirm Delivery** screen with up to three optional photos.

> **What this story ships:**
> - **Confirm-by date:** delivery (courier) or hand-over (self-pickup) moves the order to `BUYER_PROOF_PENDING` and
>   sets `orders.confirm_by`:
>   - `BUYER_CONFIRM_DAYS` (7) for a delivery;
>   - `SELF_PICKUP_CONFIRM_DAYS` (7) for a self-pickup.
> - **Message:** `RECEIPT_PROOF_REQUESTED` to the buyer, "Your item is delivered / Check it and confirm within 7 days",
>   deep link `/orders/{id}/receipt`. It replaces US-029's "Your item has been delivered" message (plan G4).
> - **API** (buyer only):
>   - `GET /api/v1/orders/{orderId}/receipt`
>   - `POST /api/v1/orders/{orderId}/receipt/proofs` `{ "mediaId", "kind" }`
>   - `DELETE /api/v1/orders/{orderId}/receipt/proofs/{proofId}`
> - **Photos:** kinds `PACKAGE_RECEIVED` (up to `BUYER_PROOF_PACKAGE_MAX`, 1) and `ITEM_RECEIVED` (up to
>   `BUYER_PROOF_ITEM_MAX`, 2), upload purpose `BUYER_DELIVERY_EVIDENCE`. The first photo moves the order to
>   `BUYER_CONFIRMATION_PENDING`.
> - **Tracking:** gets the action `CONFIRM_RECEIPT` for the buyer while the receipt is open. The app shows a green
>   **Confirm Delivery** button.
> - **App:** the **Confirm Delivery** screen (`/orders/{id}/receipt`, Figma Make "Confirm Delivery"). It opens from the
>   message and from Track order.
>
> **Migration:** `V53__buyer_receipt.sql`.
>
> **Coming soon until later stories:** "Report a problem" (support, Sprint 11, or disputes, Sprint 8). See **Not
> Testable Yet** before filing anything as a bug. "Confirm & Release Payment" works since US-031 (see the
> US-031 guide).
>
> Design: `Documents/LLD/Sprint-6-Shipping-Delivery-LLD.md` Part I (I.7 for what was built) and
> `US-Implementation-Plans/US-030-Implementation-Plan.md`.

| Setting | Value |
|---|---|
| Backend | Branch `feature/US-030-buyer-receipt-proof`; `SHIPPING_PROVIDER=mock` (dev profile default) |
| App | Branch `feature/US-030-buyer-receipt-proof`. `SELLER_ORDERS=mock` shows a sample delivered order on Confirm Delivery without a backend |
| Settings (`platform_settings`) | `BUYER_CONFIRM_DAYS` 7 (1 to 30), `SELF_PICKUP_CONFIRM_DAYS` 7 (1 to 30), `BUYER_PROOF_PACKAGE_MAX` 1 (1 to 2), `BUYER_PROOF_ITEM_MAX` 2 (1 to 4), `PROOF_MIN_PIXELS` 480 (240 to 1080) |
| Automated tests (backend) | `mvn test "-Dtest=ReceiptServiceTest,ReceiptWindowPolicyTest,ReceiptControllerTest,OrderTransitionServiceTest,OrderTrackingServiceTest,OrderEvidenceAdapterTest,MediaAssetServiceTest,PackingServiceTest,TrackingNotificationListenerTest,PushPolicyTest,PushCopyTest"`; with Docker also `BuyerReceiptIntegrationTest` |
| Automated tests (app) | `flutter test test/features/order/receipt_screen_test.dart test/features/order/receipt_controller_test.dart test/features/order/receipt_repository_test.dart test/features/order/tracking_screen_test.dart test/features/notifications/receipt_notifications_test.dart --dart-define=SKIP_PIXEL_CONTRAST=true` |

---

## Test Scenarios Overview

| TC | Scenario | Expected Result |
|---|---|---|
| TC-001 | Courier delivers the item | Order waits for the buyer; `confirm_by` 7 days out; one "Your item is delivered" message; no "Order update / delivered" message |
| TC-002 | Seller hands over a self-pickup item | Same window, from `SELF_PICKUP_CONFIRM_DAYS`; same message |
| TC-003 | Opening Confirm Delivery | From the message and from Track order's green button; Make layout; confirm-by date; three empty slots; 0/3 |
| TC-004 | Add photos to the three slots | Slot 1 package, slots 2–3 item; first photo moves the order once; counter; time on each photo |
| TC-005 | Photo limits | A 2nd package photo or a 3rd item photo is refused (`ERROR_PROOF_LIMIT`) |
| TC-006 | Photo too small or unusable | Refused before upload in the app; `WARNING_IMAGE_QUALITY_LOW` from the API |
| TC-007 | Upload fails on a poor network | "Failed to upload images. You can still confirm"; tap to retry |
| TC-008 | Remove a photo | Gone from the screen and storage; order stays waiting for confirmation |
| TC-009 | Confirm without photos | Button enabled at 0/3 (photos optional); opens the confirmation dialog (US-031) |
| TC-010 | Damaged package or item doesn't match | Warning card with "Report a problem" and the mismatch text; coming soon |
| TC-011 | Seller's packing photos | Collapsed row opens the seller's submitted photos |
| TC-012 | Pay at Pickup order | No escrow line; button "Confirm Item Received" |
| TC-013 | Who can use the screen | Buyer only; seller and others 404; before delivery 409 |
| TC-014 | After confirmation | Read-only, no button, no slots to add; API refuses changes (409) |
| TC-015 | Submitted photo cannot be deleted | API 409; database trigger refuses |
| TC-016 | Two uploads at once | Order moves once |
| TC-017 | Seller's Track order | No Confirm Delivery button for the seller |
| TC-018 | Notifications | English and Hindi, Orders tab, opens Confirm Delivery |
| TC-019 | Layout | 320 px wide, 200 % text, Hindi: nothing cut off |
| TC-020 | Automated tests | All pass |

---

## Setup — A Delivered Delivery Order

1. Make a delivery order, pack it and schedule the pickup (US-027 guide "Setup" and TC-006). With the dummy courier
   the booking finishes within seconds.
2. Note the order, its AWB and both users:

```sql
SELECT o.id AS order_id, o.order_number, o.buyer_id, o.seller_id, s.awb, o.status, o.confirm_by
FROM orders o JOIN shipments s ON s.order_id = o.id WHERE o.id = '<order>';
```

3. Play the courier (US-029 guide, "Playing the courier"): push `Picked Up`, `In Transit`, `Out For Delivery`, then
   `Delivered`:

```http
POST /api/v1/dev/logistics/{awb}/events
Content-Type: application/json

{ "statusLabel": "Delivered", "location": "Bengaluru" }
```

**Uploading a receipt photo through the API** (as the buyer):

```http
POST /api/v1/media/uploads
{ "purpose": "BUYER_DELIVERY_EVIDENCE", "ownerType": "USER", "ownerId": "<buyer>", "fileName": "box.jpg",
  "contentType": "image/jpeg", "sizeBytes": <bytes> }
```

Then `PUT` the file to the returned `uploadUrl`, call `POST /api/v1/media/{mediaId}/complete`, and attach it:

```http
POST /api/v1/orders/{orderId}/receipt/proofs
{ "mediaId": "<mediaId>", "kind": "PACKAGE_RECEIVED" }
```

**Checking the result:**

```sql
SELECT status, confirm_by FROM orders WHERE id = '<order>';
SELECT action, actor_type, changed_at FROM order_status_history WHERE order_id = '<order>' ORDER BY changed_at;
SELECT party, kind, media_id, width, height, uploaded_at, submitted_at FROM order_proofs
WHERE order_id = '<order>' ORDER BY uploaded_at;
SELECT event_type, title, body, params, deep_link FROM notifications WHERE user_id = '<buyer>'
ORDER BY created_at DESC;
```

---

## TC-001 — Courier Delivers the Item

1. Push `Delivered` (Setup step 3).

**Expect:**
- `orders.status` is `BUYER_PROOF_PENDING`. The history ends `CONFIRM_DELIVERY` (logistics), then
  `REQUEST_BUYER_PROOF` (system).
- `confirm_by` is the delivery time plus 7 days.
- The buyer has exactly one `RECEIPT_PROOF_REQUESTED` notification:
  - title "Your item is delivered", body "Check it and confirm within 7 days";
  - `params` include `days` 7 and `confirmBy`;
  - deep link `/orders/{id}/receipt`.
- There is **no** `ORDER_STATUS_CHANGED` notification for "delivered". Picked up, in transit and out for delivery
  still have theirs (US-029).
- The phone gets one push on the Orders channel.

## TC-002 — Seller Hands Over a Self-Pickup Item

1. Make a self-pickup order. As the seller, tap **Mark as handed over** in Incoming Orders (US-112).
2. Repeat with `SELF_PICKUP_CONFIRM_DAYS` set to 2 (restart the backend or wait for the settings cache to expire).

**Expect:** `BUYER_PROOF_PENDING` with `confirm_by` 7 days (then 2 days) after the hand-over; one
`RECEIPT_PROOF_REQUESTED` message ("…within 7 days", then "…within 2 days"). A self-pickup order has no Track order,
so the buyer opens the screen from the message.

## TC-003 — Opening Confirm Delivery

1. As the buyer, tap the notification. Go back.
2. Open Track order for the same order (from the US-029 tracking notification) and tap the green **Confirm Delivery**.

**Expect** both open **Confirm Delivery**, laid out as in Make:
- header "Confirm Delivery" / "Upload proof images";
- order card with "Order ID: …", item title and amount in blue, and "Confirm or report a problem by {date}";
- "Upload Package & Item Photos" with the intro text and the three green checks;
- three slots "Photo 1", "Photo 2", "Photo 3", and "0/3 photos uploaded" below them;
- the blue **Confirm & Release Payment** button;
- the amber "Important:" card with **Report a problem**;
- the shield note with "Payment of ₹… will be released from escrow to the seller."

## TC-004 — Add Photos to the Three Slots

1. Tap **Photo 1**, choose **Take a photo** (or **Choose from gallery**). Then fill **Photo 2** and **Photo 3**.

**Expect:**
- Each photo shows a spinner, then the picture with the time it was added at the bottom. The counter goes 1/3, 2/3,
  3/3. Filled slots no longer open the picker.
- `order_proofs`: one `BUYER` row `PACKAGE_RECEIVED` (slot 1) and two `ITEM_RECEIVED`, all with `submitted_at` empty
  and `uploaded_at` the server time.
- After the first photo the order is `BUYER_CONFIRMATION_PENDING`, with one history row
  `UPLOAD_BUYER_PROOF` (buyer). Later photos add no history row.
- The photo in storage has no location data (cleaned copy, as in US-026).

## TC-005 — Photo Limits

Through the API, attach a second `PACKAGE_RECEIVED` photo, then a third `ITEM_RECEIVED` photo.

**Expect:** 422 `ERROR_PROOF_LIMIT` with:
- "You can add up to 1 package photo", details `kind` and `max` 1;
- "You can add up to 2 item photos", details `max` 2.

Raise `BUYER_PROOF_ITEM_MAX` to 3. **Expect:** the app shows four slots and "…/4 photos uploaded" after reloading.

## TC-006 — Photo Too Small or Unusable

1. In the app, add a photo whose shorter side is under 480 px, then a file that is not a picture.
2. Through the API, attach a `BUYER_DELIVERY_EVIDENCE` upload of 400 × 300 px, and one uploaded with purpose
   `SELLER_PRE_SHIPMENT_EVIDENCE`.

**Expect:**
- App: "Image quality low. Upload clearer photo", then "This photo can't be used. Choose another". Nothing is
  uploaded.
- API:
  - the small photo completes its upload (media no longer refuses small receipt photos), then attach answers 422
    `WARNING_IMAGE_QUALITY_LOW` with `minPixels`;
  - the seller-purpose upload answers 400 `ERROR_VALIDATION`.

## TC-007 — Upload Fails on a Poor Network

1. Turn on airplane mode after picking a photo (or stop the backend), then turn it back on.

**Expect:** the slot turns red with "Upload failed. Tap to try again" and the message "Failed to upload images. You
can still confirm". Tapping the slot retries without asking for the photo again; the × drops it. The confirm button
stays enabled throughout.

## TC-008 — Remove a Photo

1. Tap × on a photo.

**Expect:** the slot is empty again and the counter drops. The `order_proofs` row is gone and the media is
`DELETED`. The order stays `BUYER_CONFIRMATION_PENDING` even when the last photo is removed.

## TC-009 — Confirm Without Photos

1. On a new delivered order, with no photos, tap **Confirm & Release Payment**.

**Expect:** the button is enabled at 0/3 (photos are optional). Since US-031 it opens the confirmation dialog; the
confirmation itself is tested in the US-031 guide (TC-001, TC-002).

## TC-010 — Damaged Package or Item Doesn't Match

1. Tap **Report a problem** in the amber card.

**Expect:** the card shows "Important: Only confirm delivery if you have received the item and it matches the
description.", "If there's an issue, request a return before confirming.", then **Report a problem** with "Item
doesn't match? File a dispute before confirming" (`WARNING_ITEM_MISMATCH`). Tapping it shows "coming soon". Photos
already added stay as evidence. The 7-day clock keeps running.

## TC-011 — Seller's Packing Photos

1. On an order whose seller completed packing with photos (US-026), tap **Seller's packing photos (n)**.

**Expect:** the row opens and shows the seller's submitted photos. Without seller photos the row is not shown.

## TC-012 — Pay at Pickup Order

1. Hand over a self-pickup **Pay at Pickup** order (TC-002) and open Confirm Delivery.

**Expect:** the button reads **Confirm Item Received** and there is no "Payment of … released from escrow" line.

## TC-013 — Who Can Use the Screen

1. Call `GET …/receipt` as the seller, as an unrelated user, and for an unknown id.
2. As the buyer, call it for an order still `OUT_FOR_DELIVERY`, and attach a photo to it.
3. Attach with `"kind": "ITEM_CONDITION"` (a seller kind).

**Expect:**
1. 404 `ERROR_ORDER_NOT_FOUND` for all three.
2. 409 `ERROR_ORDER_ACTION_NOT_ALLOWED`. The app shows "You can add photos once your item is delivered" with Retry.
3. 400 `ERROR_VALIDATION`.

## TC-014 — After Confirmation

Confirm the order as the buyer (US-031 guide, TC-001).

**Expect:**
- The screen shows "Delivery confirmed" and the photos, with no × and no button or amber card. Empty slots do not
  open the picker. Since US-031 a **Rate the seller** card (coming soon) is shown below.
- `GET` answers with `actions: ["RATE_SELLER"]` (US-031; it was `[]` before).
- `POST` and `DELETE` on photos answer 409.
- Track order no longer shows Confirm Delivery.
- If the screen was open while the order completed, adding a photo shows "This order is already confirmed" and the
  screen reloads.

## TC-015 — Submitted Photo Cannot Be Deleted

1. Mark one photo submitted: `UPDATE order_proofs SET submitted_at = now() WHERE id = '<proof>'`.
2. `DELETE …/receipt/proofs/{proof}`, then `DELETE FROM order_proofs WHERE id = '<proof>'`.

**Expect:** the API answers 409. The SQL delete fails with the `forbid_submitted_proof_change` trigger error.

## TC-016 — Two Uploads at Once

On a new delivered order, attach two photos at the same moment (two API calls in parallel).

**Expect:** both 201. Exactly one `UPLOAD_BUYER_PROOF` history row.

## TC-017 — Seller's Track Order

1. As the seller, open Track order for the delivered order (Incoming Orders, Shipped, details).

**Expect:** no Confirm Delivery button. `actions` is empty for the seller.

## TC-018 — Notifications

1. Open the notification list in English and in Hindi.

**Expect:**
- The message sits under **Orders**.
- English: "Your item is delivered" / "Check it and confirm within 7 days".
- Hindi: "आपका सामान डिलीवर हो गया है" / "इसे जाँचें और 7 दिनों में पुष्टि करें".
- Tapping it opens Confirm Delivery.

## TC-019 — Layout

1. Set a 320 px wide device (or the smallest emulator), text size 200 %, language Hindi.

**Expect:**
- Nothing is cut off; the page scrolls.
- Every slot, ×, button and link is at least 48 dp.
- The screen reader reads each slot as "Photo 1 of 3, sealed package" (or "…item after opening") with the time
  once filled.

## TC-020 — Automated Tests

Run the two commands in the Settings table. **Expect:** all pass.

---

## Not Testable Yet

| What | Why | When |
|---|---|---|
| Payment release after confirmation | Confirmation, frozen photos, auto-confirmation, the 48-hour reminder and the retention date are built and tested in the US-031 guide; the release itself is not | US-024 |
| Report a problem, raising a dispute | Disputes are Sprint 8, support Sprint 11; the link says coming soon | Sprint 8 / 11 |
| Seller seeing the buyer's photos after confirmation | The photos are frozen (US-031); seller order details are not built | US-023 |
| Opening Confirm Delivery from order details or the order list (Make "My Orders") | US-023 and US-070 are not built | US-023, US-070 |

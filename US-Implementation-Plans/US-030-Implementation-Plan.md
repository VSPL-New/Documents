# US-030 Implementation Plan: Buyer Receives Item and Uploads Proof

## 1. Header

| Field | Value |
|---|---|
| Story | US-030: Buyer Receives Item and Uploads Proof |
| Sprint | Sprint 6, Shipping & Delivery (goal: enable the fulfilment workflow) |
| Story points | 5 |
| Repos | valuex-backend, valuex-mobile |
| Dependency | US-029 (built 2026-11-30, merged to `main` in both repos) |
| Blocks | US-031 (confirmation uses `confirm_by` and the buyer photos), then US-024 and US-085 |
| LLD | [Sprint-6-Shipping-Delivery-LLD.md, Part I](../LLD/Sprint-6-Shipping-Delivery-LLD.md#part-i---us-030-buyer-receives-item-and-uploads-proof), plus Part D (`order_proofs`, D.7 as built) and Part 0 |
| Branches | `feature/US-030-buyer-receipt-proof` in valuex-backend and valuex-mobile, from `main` |

## 2. Story Recap

**As a** buyer **I want to** upload proof images after receiving the item **so that** delivery is documented.

**Acceptance criteria**
- AC1: Given the item is delivered, when I receive the package, then I am asked to upload images of:
  - the package's condition
  - the item received (after opening)
- AC2: When I upload images, then I can confirm "Item Received".
- AC3: The images are stored for dispute resolution.
- AC4: When I confirm receipt, then payment is released to the seller. *(Built by US-031 and US-024. See G2.)*

**Edge cases:**
- EC1: Damaged package.
- EC2: Item doesn't match the listing.
- EC3: Buyer forgets to upload images.
- EC4: Buyer uploads images but disputes the item.
- EC5: Buyer confirms by mistake.

**Validation rules:**
- VR1: Image upload is optional but recommended.
- VR2: Buyer can dispute before confirming.
- VR3: Images are timestamped.
- VR4: Confirmation cannot be undone.
- VR5: 7-day window to confirm or dispute.

**Error scenarios:**
- `ERROR_IMAGE_UPLOAD_FAILED`: "Failed to upload images. You can still confirm"
- `WARNING_ITEM_MISMATCH`: "Item doesn't match? File a dispute before confirming"

## 3. Design Reference

**LLD sections used:**
- **Part I (I.1 to I.6):** this story.
- **Part D, D.2 and D.7:** `order_proofs` table and trigger, `OrderEvidencePort`, cleaning, and the D.7 hand-off: "US-030: buyer receipt photos; the minimum size of `BUYER_DELIVERY_EVIDENCE`".
- **0.2, 0.3, 0.4 and 0.5:** order states, `BUYER_CONFIRM_DAYS` and `SELF_PICKUP_CONFIRM_DAYS`, error codes, and the `RECEIPT_PROOF_REQUESTED` notification.
- **J.2 and J.3:** the boundary with US-031.

**Key design decisions:**
1. **Entering the receipt step.** On `DELIVERED`, the order moves to `BUYER_PROOF_PENDING` with `REQUEST_BUYER_PROOF` (actor system). Both paths already exist in code:
   - courier delivery: `ShipmentOrderMapping`, `DELIVER` → `CONFIRM_DELIVERY` then `REQUEST_BUYER_PROOF`
   - self-pickup: `SellerOrderQueueService.markHandedOver` → `HANDED_OVER` then `REQUEST_BUYER_PROOF`

   US-030 adds what happens on entering the step:
   - `orders.confirm_by = now + BUYER_CONFIRM_DAYS` (self-pickup: `SELF_PICKUP_CONFIRM_DAYS`)
   - the buyer notification `RECEIPT_PROOF_REQUESTED`
2. **Photos.**
   - Stored in `order_proofs` with `party = BUYER`, kinds `PACKAGE_RECEIVED` and `ITEM_RECEIVED`.
   - Media purpose is `BUYER_DELIVERY_EVIDENCE`, private, cleaned of EXIF location data by the existing `ImageCleaner`.
   - `uploaded_at` is the server time, which covers VR3.
3. **First photo.** The first photo moves `BUYER_PROOF_PENDING → BUYER_CONFIRMATION_PENDING` (`UPLOAD_BUYER_PROOF`, actor buyer). Later photos don't move the order.
4. **Drafts until confirmation.** Photos stay drafts and can be removed until the order is confirmed. US-031 confirmation and the auto-confirm job submit (freeze) them. US-030 doesn't freeze anything.
5. **Order-change rules.** Every change locks the order row (`findByIdForUpdate`), as `PackingService` does, so parallel uploads take turns and the first photo moves the order exactly once.
6. **Who sees the photos.**
   - The buyer.
   - The seller, but only after confirmation (G6).
   - Support and dispute reviewers: later sprints.

## 4. Implementation Steps

### 4.0 Workflow (CLAUDE.md §5)
- [ ] Create `feature/US-030-buyer-receipt-proof` from up-to-date `main` in valuex-backend and valuex-mobile (rebase on `main`).
- [ ] Follow `Documents/CODING_STANDARDS.md`.

### 4.1 Database (valuex-backend)
- [ ] `V53__buyer_receipt.sql` (V51 is unused on `main`; V52 is the latest):
  - `ALTER TABLE orders ADD COLUMN confirm_by TIMESTAMPTZ;`
  - `CREATE INDEX idx_orders_confirm_due ON orders (confirm_by) WHERE status IN ('BUYER_PROOF_PENDING','BUYER_CONFIRMATION_PENDING');` (LLD I.2; read by US-031's `OrderAutoConfirmJob`).
  - Insert the `platform_settings` rows `BUYER_CONFIRM_DAYS` (7), `SELF_PICKUP_CONFIRM_DAYS` (7), `BUYER_PROOF_PACKAGE_MAX` (1) and `BUYER_PROOF_ITEM_MAX` (2), the same way V52 added its settings.
  - Back-fill `confirm_by` for orders already in either receipt state (from the history row that entered `BUYER_PROOF_PENDING`, plus 7 days). See G9.

### 4.2 Backend: settings and order domain
- [ ] `plans.domain.FulfilmentSetting`: add, with Javadoc:
  - `BUYER_CONFIRM_DAYS("7","1","30")` and `SELF_PICKUP_CONFIRM_DAYS("7","1","30")`
  - `BUYER_PROOF_PACKAGE_MAX("1","1","2")` and `BUYER_PROOF_ITEM_MAX("2","1","4")`: the Make screen's 3 slots, 1 package and 2 item (G12). There is no minimum (VR1).
- [ ] `order.domain.Order`: add the `confirmBy` field (`confirm_by`) and a `startReceiptWindow(Instant confirmBy)` method.
- [ ] `order.domain.OrderStateMachine`: add the constant `UPLOAD_BUYER_PROOF`, replacing the string literal in the transition.
- [ ] `order.domain.OrderErrors`: no new HTTP codes. `ERROR_IMAGE_UPLOAD_FAILED` and `WARNING_ITEM_MISMATCH` are client-side texts (LLD 0.4).

### 4.3 Backend: setting `confirm_by` (one choke point, G1)
- [ ] New `order.application.service.ReceiptWindowPolicy`: `Instant confirmBy(Order order, Instant at)` reads `FulfilmentSettings` and uses `SELF_PICKUP_CONFIRM_DAYS` for `DeliveryMode.SELF_PICKUP`, otherwise `BUYER_CONFIRM_DAYS`.
- [ ] `OrderTransitionService.move`: when the target state is `BUYER_PROOF_PENDING`, call `order.startReceiptWindow(policy.confirmBy(order, changedAt))` before saving. This covers both the courier path and the self-pickup path without touching the shipping module.

### 4.4 Backend: media (photo check for the buyer purpose)
- [ ] `MediaAssetService.minSideFor`: give `BUYER_DELIVERY_EVIDENCE` a 1 px minimum, so the order module answers `WARNING_IMAGE_QUALITY_LOW` instead of media's generic refusal (D.7 hand-off).
- [ ] `order.application.port.OrderEvidencePort.accept`: add a purpose argument. A new port enum `EvidencePurpose { PACKING, RECEIPT }` keeps media types out of the order module. Update the Javadoc ("packing photo" → "evidence photo").
- [ ] `media.infrastructure.order.OrderEvidenceAdapter`:
  - map `EvidencePurpose` to `MediaPurpose`
  - have `links` and `discard` accept both evidence purposes, instead of the single `PURPOSE` constant
- [ ] `PackingService`: pass `EvidencePurpose.PACKING`. No other change.

### 4.5 Backend: receipt API (`order` module)
- [ ] DTOs in `order.application.dto`:
  - `ReceiptViewResponse { orderId, orderNumber, deliveryMode, confirmBy, proofs: [Proof], sellerProofs: [SellerProofResponse], rules: { packageMax, itemMax, minPixels }, actions }`
  - reuse `PackingViewResponse.Proof` (id, kind, url, uploadedAt, submitted) and `AttachProofRequest`
- [ ] `order.application.service.ReceiptService`:
  - `view(buyerId, orderId)`:
    - buyer's own order only (anyone else gets `ERROR_ORDER_NOT_FOUND` 404, as in `OrderTrackingService`)
    - allowed states: `BUYER_PROOF_PENDING`, `BUYER_CONFIRMATION_PENDING` and `COMPLETED` (G7)
    - `sellerProofs` comes from `PackingService.sellerProofs(orderId)`
    - `actions` is `["CONFIRM_RECEIPT","REPORT_PROBLEM"]` while pending and `[]` once completed
  - `attach(buyerId, orderId, mediaId, kind)`:
    - kind must belong to the buyer side, else `ERROR_VALIDATION`
    - one transaction with the order row locked; the state must be a pending receipt state, else `ERROR_ORDER_ACTION_NOT_ALLOWED` 409
    - the same media attached again returns the same draft; media already used elsewhere gets `ERROR_VALIDATION`
    - a full kind gets `ERROR_PROOF_LIMIT` 422 (G3, G12: `PACKAGE_RECEIVED` up to `BUYER_PROOF_PACKAGE_MAX`, `ITEM_RECEIVED` up to `BUYER_PROOF_ITEM_MAX`), with details `kind` and `max`
    - `evidence.accept(mediaId, buyerId, PROOF_MIN_PIXELS, RECEIPT)`: `LOW_QUALITY` maps to `WARNING_IMAGE_QUALITY_LOW` 422, `INVALID` to `ERROR_VALIDATION` 400
    - save `OrderProof.draft(...)`; if the state is `BUYER_PROOF_PENDING`, `transitions.move(orderId, UPLOAD_BUYER_PROOF, buyer, null)`
    - return 201 with the proof
  - `remove(buyerId, orderId, proofId)`:
    - pending states only, else 409
    - a submitted proof gets 409 (the trigger also refuses it)
    - a proof already gone returns 204
    - call `evidence.discard` after commit
    - the order does not move back to `BUYER_PROOF_PENDING` when the last photo is removed (the machine has no such move)
  - metrics: `buyer.orders.receipt.{view|attach|remove}{result}`, the same shape as packing
  - shared helpers (limit check, `accept` error mapping) move out of `PackingService` into a small package-private `ProofRules` used by both services, so they aren't copied
- [ ] `order.api.ReceiptController` at `/api/v1/orders/{orderId}/receipt`:
  - `GET`
  - `POST /proofs` (201)
  - `DELETE /proofs/{proofId}` (204)
  - OpenAPI descriptions list the refusals, as in `PackingController`

### 4.6 Backend: notification
- [ ] `notification.application.listener`: on `OrderStatusChangedEvent` with `toState == BUYER_PROOF_PENDING`, send `RECEIPT_PROOF_REQUESTED` to the buyer:
  - title "Your item is delivered"
  - body "Check it and confirm within {days} days"
  - deep link `/orders/{id}/receipt`
  - dedupe key `orderId:RECEIPT_PROOF_REQUESTED`
  - channels in-app and push
- [ ] Add the `PushPolicy` and `PushCopy` rows in English and Hindi (channel `orders`).
- [ ] Resolve the double push on delivery (G4): stop `TrackingNotificationCopy.statusChanged` sending for `DELIVERED` and let `RECEIPT_PROOF_REQUESTED` be the delivery message.

### 4.7 Mobile (valuex-mobile, `features/order`)
- [ ] Domain:
  - `domain/entities/receipt_view.dart` (Freezed, as the packing entities are)
  - `domain/repositories/receipt_repository.dart`: `receipt`, `uploadReceiptPhoto`, `attachProof`, `removeProof`
- [ ] Data:
  - `data/receipt_repository_impl.dart`: Dio, `ApiConstants.orderReceipt*`, upload with purpose `BUYER_DELIVERY_EVIDENCE`
  - `data/mock_receipt_repository.dart`, selected the same way as `SELLER_ORDERS=mock`
  - move the shared media-upload steps out of `seller_order_repository_impl.dart` into a shared `evidence_upload.dart`, so packing and receipt use one implementation (purpose is a parameter)
- [ ] Providers: `presentation/providers/receipt_providers.dart` (Riverpod), same pattern as `packing_providers.dart`.
- [ ] `presentation/receipt/receipt_screen.dart`, `ReceiptScreen`, route `RouteNames.orderReceiptPattern = '/orders/:orderId/receipt'` in `route_names.dart` and `app_router.dart`. Layout follows the Make "Confirm Delivery" screen (G10). Exact text, colours and icons come from Make, as in US-026.
  - Header: "Confirm Delivery" and "Upload proof images".
  - Order card: package icon, "Order ID: {orderNumber}", item title, amount. **Addition (G15):** a "Confirm or report a problem by {confirmBy}" line.
  - "Upload Package & Item Photos": an info card with the intro text and the 3-item checklist (sealed package, item after opening, close-up of item condition).
  - Photo grid of 3 fixed slots (G12):
    - "Photo 1" is `PACKAGE_RECEIVED`; "Photo 2" and "Photo 3" are `ITEM_RECEIVED`
    - the slot count comes from the API `rules`
    - each tile has camera first, gallery, upload spinner, retry and remove, and the photo's time from `uploadedAt` (VR3)
    - counter "{n}/3 photos uploaded" below the grid
    - tiles use a solid tinted border, like US-026, instead of Make's dashed one
  - The client checks `minPixels` before uploading. Upload failure shows "Failed to upload images. You can still confirm" (`ERROR_IMAGE_UPLOAD_FAILED`); a refusal shows the `WARNING_IMAGE_QUALITY_LOW` text.
  - **Addition (G15):** a collapsed "Seller's packing photos" row below the grid, which opens the submitted seller photos for comparison.
  - "Confirm & Release Payment" primary button:
    - **enabled at 0 photos** (G13, VR1); Make's greyed state is not used
    - shows "Coming soon" until US-031 (G2)
  - Warning card as in Make ("Important: Only confirm delivery if…", "If there's an issue, request a return before confirming"). **Addition (G14):** a "Report a problem" text button in the card, with the `WARNING_ITEM_MISMATCH` text as its subtitle; it shows "Coming soon" (G5).
  - Escrow note with the shield icon:
    - "By confirming, you acknowledge…" and "Payment of ₹{amount} will be released from escrow to the seller"
    - Make's doubled "₹₹" is fixed
    - the payment line is hidden for Pay at Pickup orders, which have no escrow
  - When completed: a read-only view with no button and no report action.
- [ ] Entry points (G8):
  - `RECEIPT_PROOF_REQUESTED` push deep link
  - a "Confirm Delivery" button on `TrackingScreen` when the buyer status is delivered (green, as on the Make My Orders card)
  - The Make **My Orders** screen (its "Confirm Delivery" card button) belongs to US-070 and is not built here. US-070 links its button to `/orders/:orderId/receipt`.
- [ ] l10n: all strings in the English and Hindi ARB files; 48 dp targets; screen-reader labels per section ("Package photo 1 of 2"); checked at 200% text.

### 4.8 Final steps (CLAUDE.md §5)
- [ ] Backend: `mvn verify` (JaCoCo above 90% on new and changed code), Checkstyle, SonarQube; fix every issue.
- [ ] Mobile: `flutter analyze`, `dart format`, `flutter test --coverage` (above 90% on new files), SonarQube; fix every issue.
- [ ] Tally against Section 6; fix any gaps.
- [ ] Write the manual testing guide `Documents/Manual Testing Guides/US-030-Testing-Guide.md`: mock shipping provider and the dev simulation endpoint to reach delivered, plus the self-pickup path.
- [ ] Docs: LLD Part I "I.7 As built" (and correct I.2's `PROOF_MAX_IMAGES`), LLD 0.3, 0.5 and D.7 hand-off rows, the `Sprint-plan.md` row, a built note in `user-stories.md`, and HLD 03 (`orders.confirm_by`).
- [ ] Ask the user before commit, push and opening the PRs.

## 5. Test Plan

### Backend unit (JUnit 5 and Mockito)
| Test class | Cases | Covers |
|---|---|---|
| `ReceiptWindowPolicyTest` | delivery uses `BUYER_CONFIRM_DAYS`; self-pickup uses `SELF_PICKUP_CONFIRM_DAYS`; setting at min and max; invalid setting falls back to default | VR5, AC1 |
| `OrderTransitionServiceTest` (extended) | entering `BUYER_PROOF_PENDING` sets `confirm_by`; other targets leave it null or unchanged | VR5 |
| `ReceiptServiceTest` | view: owner, other user 404, deleted order 404, each allowed state, wrong state 409, actions per state, seller proofs included; attach: seller kind refused 400, wrong state 409, first photo moves once, second photo no move, same media again returns same draft, media used by another order 400, kind full (package 1 → 2nd refused, item 2 → 3rd refused, settings at min and max) → `ERROR_PROOF_LIMIT`, 479 and 480 px, `INVALID` → 400; remove: draft removed and discarded, submitted 409, missing 204, wrong state 409 | AC1, AC2, AC3, VR1, VR3, EC3, EC4 |
| `ProofRulesTest` | limit and error mapping shared by packing and receipt (packing tests still pass) | regression |
| `OrderEvidenceAdapterTest` (extended) | `RECEIPT` accepts `BUYER_DELIVERY_EVIDENCE` and refuses the seller purpose, and the reverse; links and discard for both purposes | AC3 |
| `MediaAssetServiceTest` (extended) | `BUYER_DELIVERY_EVIDENCE` below 480 px reaches `READY` | D.7 hand-off |
| Notification listener and copy tests | `RECEIPT_PROOF_REQUESTED` on `BUYER_PROOF_PENDING` only, deep link, dedupe, failure logged not thrown; `DELIVERED` no longer sends `ORDER_STATUS_CHANGED` (G4) | AC1 |
| `ReceiptControllerTest` (`@WebMvcTest`) | 200, 201, 204; bean validation 400; error mapping 404, 409, 422 | API |

### Backend integration (Testcontainers)
- Courier path: shipment `DELIVER` event via the mock adapter, then:
  - order is in `BUYER_PROOF_PENDING` with `confirm_by` about 7 days out
  - one `RECEIPT_PROOF_REQUESTED` row
  - no `DELIVERED` push
- Self-pickup path: seller marks the item handed over, and `confirm_by` uses `SELF_PICKUP_CONFIRM_DAYS`.
- Photos: upload, attach, order in `BUYER_CONFIRMATION_PENDING`, history row `UPLOAD_BUYER_PROOF:BUYER`; remove a draft; the trigger refuses deleting a submitted buyer proof.
- Two parallel attaches move the order once.
- Migration V53 back-fill on a seeded pending order.

### Mobile (flutter_test, mocktail)
- Repository impl: request shapes and purpose, error mapping.
- Mock repository.
- Providers: load, attach, remove, retry.
- `ReceiptScreen` widget tests:
  - 0/3 photos still allows "Confirm & Release Payment" (VR1, EC3)
  - slot 1 sends `PACKAGE_RECEIVED` and slots 2 and 3 send `ITEM_RECEIVED`
  - counter updates
  - upload failure text and retry
  - quality refusal
  - seller photos row expands
  - confirm-by date shown
  - "Report a problem" with the `WARNING_ITEM_MISMATCH` subtitle in the warning card (EC2)
  - escrow line hidden for Pay at Pickup
  - completed view is read-only
  - Hindi rendering
  - accessibility labels
- Router: `/orders/:orderId/receipt` resolves.
- Push deep link opens the screen; the tracking screen button shows only when delivered.

## 6. Validation Checklist

| Item | Where handled | Done |
|---|---|---|
| AC1: asked to upload package and item photos on delivery | §4.3, §4.6 notification, §4.7 two sections | [ ] |
| AC2: after upload, buyer can confirm "Item Received" | §4.7 button (G2) | [ ] |
| AC3: images stored for disputes | `order_proofs` + private media; frozen by US-031 | [ ] |
| AC4: confirmation releases payment | US-031 and US-024 (G2) | n/a |
| EC1: damaged package | photos + "Report a problem" (G5) | [ ] |
| EC2: item doesn't match | `WARNING_ITEM_MISMATCH` next to "Report a problem" | [ ] |
| EC3: forgets to upload | photos optional; confirm works without them (US-031); auto-confirm (US-031) | [ ] |
| EC4: uploads then disputes | photos kept as evidence | [ ] |
| EC5: confirms by mistake | US-031 two-step dialog | n/a |
| VR1: upload optional | no minimum enforced | [ ] |
| VR2: dispute before confirm | "Report a problem" (G5) | [ ] |
| VR3: images timestamped | server `uploaded_at`, shown on each photo | [ ] |
| VR4: cannot undo | US-031 | n/a |
| VR5: 7-day window | `confirm_by` + settings | [ ] |
| `ERROR_IMAGE_UPLOAD_FAILED` text | §4.7 | [ ] |
| `WARNING_ITEM_MISMATCH` text | §4.7 | [ ] |
| `WARNING_IMAGE_QUALITY_LOW`, `ERROR_PROOF_LIMIT`, `ERROR_ORDER_ACTION_NOT_ALLOWED`, `ERROR_ORDER_NOT_FOUND` | §4.5 | [ ] |
| Coverage above 90%, Checkstyle and Sonar clean, testing guide, docs updated | §4.8 | [ ] |

## 7. Open Gaps / Questions

G1 to G9 and G11 were agreed on 2026-11-30. G10 is closed. G3 and G5 were revised by G12 and G14, decided on 2026-11-30.

| # | Gap | Proposal |
|---|---|---|
| G1 | The LLD says `confirm_by` is set on entering `BUYER_PROOF_PENDING` but not where. Two callers reach that state (shipping mapping, seller hand-over). | Set it inside `OrderTransitionService.move` through `ReceiptWindowPolicy` (§4.3): one place, no change to shipping. |
| G2 | AC2 and AC4 (confirm and payment release) belong to US-031 and US-024, which aren't built. What does "Item received" do in US-030? | Show the button. Until US-031 ships it shows "Coming soon", like Contact support in US-029. US-031 replaces it with `ConfirmReceiptDialog`. Alternative: build US-031 (3 SP) on the same branch. |
| G3 | LLD I.2 uses `PROOF_MAX_IMAGES`, which US-026 replaced (D.7). There are no buyer limits. ~~Reuse the seller maxima (2 and 4).~~ **Revised by G12:** new settings `BUYER_PROOF_PACKAGE_MAX` (1) and `BUYER_PROOF_ITEM_MAX` (2). No minimum (VR1). |
| G4 | The buyer would get two pushes on delivery: US-029's `ORDER_STATUS_CHANGED` "delivered", then `RECEIPT_PROOF_REQUESTED`. | Send only `RECEIPT_PROOF_REQUESTED` (it says the item is delivered and links to the receipt screen). Update the US-029 copy test. |
| G5 | "Report a problem": disputes are Sprint 8 and support is Sprint 11 (LLD G20 proposes support). There's no support screen yet. "Report a problem" shows "Coming soon" until support or disputes exist, as Contact support does. The 7-day clock keeps running (LLD I.4). **Placement revised by G14:** a text button inside the Make warning card. |
| G6 | "Seller sees the buyer photos after confirmation" (I.2) has no endpoint, and confirmation is US-031. | Hand off to US-031 (seller view after `COMPLETED`). US-030 gives the seller no access. |
| G7 | I.3 doesn't say whether `GET /receipt` works after completion or before delivery. | Allow `BUYER_PROOF_PENDING`, `BUYER_CONFIRMATION_PENDING` and `COMPLETED` (read-only, no actions). Earlier states get 409. |
| G8 | Entry points: the order details screen (US-023) and the order list (US-070) aren't built. | The push deep link, plus a "Check and confirm" button on `TrackingScreen` when delivered. The order-detail `CONFIRM_RECEIPT` action goes to US-023. |
| G9 | Orders already in `BUYER_PROOF_PENDING` (dev and test data from US-112 and US-029) have no `confirm_by`. | Back-fill in V53 from the history time plus 7 days. |
| G10 | Design: the US-026 Make file (`tzrpUwfrR0SYeyKkv1p0co`) can't be read through the Figma tools here (Make files aren't supported), and it isn't known whether it has a buyer receipt screen. **Closed (2026-11-30):** Make has the "Confirm Delivery" screen (screenshot shared, slightly changed by the owner). It is the visual source; the implementation reads its text, colours and icons with `get_design_context`, as US-026 did. The same Make file also has a My Orders list (US-070, not this story). |
| G12 | **The Make design has one grid of 3 photo slots**, not two sections. | **Decided 2026-11-30: fixed slots.** Slot 1 is `PACKAGE_RECEIVED` and slots 2 and 3 are `ITEM_RECEIVED`, limited by `BUYER_PROOF_PACKAGE_MAX` (1) and `BUYER_PROOF_ITEM_MAX` (2). Update LLD I.2 and 0.3. |
| G13 | **The Make design greys out "Confirm & Release Payment" at 0/3 photos**, while the story says photos are optional (VR1). | **Decided 2026-11-30: follow the story.** The button is always enabled. |
| G14 | **The Make design has no "Report a problem" button.** Its warning card says "request a return" instead of the `WARNING_ITEM_MISMATCH` text. | **Decided 2026-11-30:** keep the Make warning card and add a "Report a problem" text button inside it, with the `WARNING_ITEM_MISMATCH` text as its subtitle ("Coming soon", G5). |
| G15 | **The Make design leaves out the confirm-by date (VR5) and the seller's packing photos (LLD I.5).** | **Decided 2026-11-30: add both.** A confirm-by line on the order card, and a collapsed "Seller's packing photos" row. |
| G11 | LLD I.5 copy: the error text in the story is "Failed to upload images. You can still confirm", but the US-026 client code uses "Try again". | The receipt screen uses the story's text; packing keeps its own. |

## 8. As Built (2026-11-30)

The design in LLD I.7 and the steps above were followed. These are the differences and details added while building:

| # | Plan | As built, and why |
|---|---|---|
| B1 | §4.7: show the tracking button "when the buyer status is delivered" | The app cannot tell the buyer from the seller on Track order. The backend adds the action `CONFIRM_RECEIPT` to the tracking response for the buyer only, while the receipt is open, and the app shows the button for that action. The seller never sees it. |
| B2 | §4.6: notification text "…within {days} days" | `OrderStatusChangedEvent` now carries `confirmBy`, so the listener can count the days. `params` carry `days` and `confirmBy` for the app's Hindi text. |
| B3 | §4.5: `ProofRules` "used by both services" | A package-private static helper (re-attach, per-kind count, limit error, photo check, response shape). The packing limit message now says "1 item photo" in the singular when the maximum is 1; other texts are unchanged. |
| B4 | §4.7: a "Check and confirm" / "Confirm Delivery" entry | Also added: the `RECEIPT_` prefix to the Orders tab, the deep link `/orders/{id}/receipt` in `notification_deep_links.dart`, and the Hindi text for `RECEIPT_PROOF_REQUESTED` in the notification list. |
| B5 | §4.7: reuse `ProofPhotoSection` | Not reused. That widget is built around sections with a minimum, a `count/max` chip and an Add tile; the Make screen has fixed numbered slots. A new `ReceiptPhotoGrid` draws the slots. The upload steps are shared (`evidence_upload.dart`). |
| B6 | §4.7: warning colour | The amber card reuses `sellNoteTint`/`sellNoteBorder`; one new colour, `noteWarningIcon`, for the icon's contrast. |
| B7 | §5: "Migration V53 back-fill on a seeded pending order" | Not automated: Flyway has already run when a Testcontainers test starts. The SQL is in the testing guide's checks. |
| B8 | Docs | US-029 testing guide TC-002 updated: three "Order update" messages, then "Your item is delivered". |

---

**Status:** Approved (2026-11-30: G1 to G9 and G11 agreed; G10 closed with the Make "Confirm Delivery" screen; G12 to G15 decided) · Built (2026-11-30; see section 8 and LLD I.7)

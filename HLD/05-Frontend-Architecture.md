# ValueX High Level Design (HLD)

# Part 5 – Mobile Architecture (Flutter) & Web Architecture (React)

> **Revision 1.1 (2026-12-06), reconciled with the built `valuex-mobile` (Flutter, in active development) and the Sprint LLDs.** The mobile app is built through Sprint 6 plus photo search; **`valuex-web` (React web and Admin portal) is not started**, so sections 12 to 16 are the intended design, not built code. The mobile app shows the name **JustQlic** to users. Client observability (PostHog, Crashlytics, Firebase Performance, correlation headers, replay masking, presence) is defined in Part 8 §8 and §13 and replaces section 18 below; none of it is built yet.
>
> The 2026-10-25 taxonomy note is built: a 3-level category picker (popular first, then Others), a dynamic Item Details form driven by the category's listing schema (required fields, optional fields under "More details", labels from the Metadata Dictionary), a Real Estate intent prompt (Buy, Rent or Lease) before prices are shown, and a Home Browse row of up to 15 popular L1 categories. Category and attribute names come from the server in English. The admin web gains category, attribute, option and AI-setting screens (US-121, Sprint 10).

**Document Version:** 1.1
**Product:** ValueX (user-facing name: JustQlic)
**Mobile Stack:** Flutter (>= 3.22) + Dart (>= 3.4)
**Web Stack:** React + TypeScript (not started)
**State Management:** Riverpod 3 with code generation (Mobile), Redux Toolkit (Web, intended)
**Architecture Style:** Clean Architecture + Feature-Based Modular Structure

---

# 1. Frontend Architecture Overview

ValueX has three frontend applications:

| Application  | Technology | Users                       |
| ------------ | ---------- | --------------------------- |
| Mobile App   | Flutter    | Buyers, Sellers             |
| Web App      | React      | Buyers, Sellers             |
| Admin Portal | React      | Admins, Moderators, Support |

---

# 2. Frontend High-Level Architecture

```mermaid
graph TB

Mobile[Flutter Mobile App]
Web[React Web App]
Admin[React Admin Portal]

Gateway[API Gateway]

Mobile --> Gateway
Web --> Gateway
Admin --> Gateway

Mobile --> FCM[Firebase Cloud Messaging: built]
Mobile --> LiveKit[LiveKit media: built, calls]
Mobile --> MSG91[MSG91 OTP widget: built]

Mobile --> PostHog[PostHog: planned, Part 8]
Web --> PostHog
Admin --> PostHog
Mobile --> Crashlytics[Firebase Crashlytics and Performance: planned]

Gateway --> Backend[Spring Boot Backend]
```

"API Gateway" is the backend edge of `valuex-backend` (Part 2 §6); there is no separate gateway process. Realtime events (chat, offers, calls, order updates) arrive over one WebSocket connection to `/ws/v1`.

---

# 3. Mobile Application Architecture

## 3.1 Architecture Style

Flutter will follow:

```text
Clean Architecture
+
Feature-Based Modular Architecture
+
Riverpod State Management
```

Benefits:

* High maintainability
* Easy testing
* AI-code friendly
* Independent feature ownership

---

## 3.2 Flutter Layered Architecture

```text
Presentation Layer
        ↓
Application Layer
        ↓
Domain Layer
        ↓
Data Layer
        ↓
Backend APIs
```

---

## Presentation Layer

Contains:

```text
Screens
Widgets
View Models
State Providers
Navigation
```

Examples:

```text
LoginScreen
CreateListingScreen
CartScreen
OrderHistoryScreen
```

---

## Application Layer

Contains:

```text
Use Cases
Application Services
State Orchestration
```

Examples:

```text
CreateListingUseCase
InitiatePaymentUseCase
SearchListingUseCase
```

---

## Domain Layer

Contains:

```text
Entities
Enums
Business Rules
Lifecycle Models
```

Examples:

```text
User
Listing
Order
Escrow
Shipment
```

---

## Data Layer

Contains:

```text
Repositories
API Clients
DTOs
Remote Data Sources
```

Examples:

```text
AuthRepository
ListingRepository
OrderRepository
```

---

# 4. Flutter Folder Structure

Built structure:

```text
lib/
├── main.dart, app.dart
├── core
│   ├── config, constants, theme, utils, widgets
│   ├── network      (Dio ApiClient, interceptors, token refresher, error mapping, session events)
│   ├── routing      (go_router, route names, route guard)
│   ├── security     (secure storage, screen protection)
│   ├── storage, otp (MSG91 widget wrapper), push (FCM), realtime (/ws/v1 client)
├── features         (each with data / domain / presentation)
│   ├── splash, onboarding, auth, account_security, profile, address
│   ├── home, search, voice_search, photo_search, saved_searches, saved_listings
│   ├── listing, listing_view
│   ├── chat, calls, communication_safety, negotiation, buy_now
│   ├── cart, checkout, payment, order
│   ├── notifications, settings
├── l10n             (app_en.arb, app_hi.arb, generated localizations)
└── observability    (planned, Part 8 §24.1)
```

Differences from the first design: `navigation` is `core/routing`; `localization` is `l10n`; `communication` is split into `chat`, `calls` and `communication_safety`; `shipping` has no feature of its own (tracking, pickup and reschedule screens live under `order`); `return`, `dispute`, `subscription` and `support` are not built yet.

---

# 5. State Management Strategy

## Mobile

Technology:

```text
Riverpod
```

---

### Why Riverpod?

* Compile-time safety
* Better testability
* Less boilerplate than Bloc
* Excellent AI-generated code quality

---

## Example Providers

### Auth Provider

```dart
authProvider
```

---

### User Provider

```dart
userProfileProvider
```

---

### Search Provider

```dart
searchProvider
```

---

### Cart Provider

```dart
cartProvider
```

---

### Order Provider

```dart
orderProvider
```

---

# 6. Navigation Architecture

## Bottom Navigation (as built)

```text
Home
Search
Sell
Chats
Profile
```

**Chats** is the fourth tab (the first design had Orders there). "My Orders" and "Sold Orders" are opened from the Profile hub, as is Incoming Orders for sellers. The Sell tab opens the listing flow as a pushed route and sends a signed-out user to Create Account.

---

## Navigation Stack

### Home

```text
Home
 → Listing Details
 → Seller Profile
 → Chat
```

---

### Search

```text
Search
 → Filters
 → Listing Details
```

The Search field also has a microphone action for US-129. Tapping it opens the first-use notice (if needed) and the
phone's speech-recognition permission flow, then a listening panel with live transcript, language selection,
Stop/Cancel and recovery actions. When recognition ends, the tidied text is placed into the ordinary Search field
and uses the existing results flow with its selected category, filters and Real Estate intent. ValueX does not
record or upload audio; the operating-system speech service may use its own network service depending on device
capability and settings. The voice entry point is in Search, not the Home search field.

For US-066 the Search screen shows a "Save search" button and a "Saved searches" link under the search field for signed-in
users. The button saves the text, category, facets, filters and Real Estate intent on screen (never the sort or the Home
place) and says "Already saved" or the Admin-set limit when that applies. The Saved Searches screen (also a Profile row)
lists each search with a readable summary, an alerts switch and delete with a five second undo; a search whose category
or filters no longer exist shows "Search criteria no longer valid" and can only be deleted. A tap on a card, or on the
daily alert in Notifications, opens `/search/saved?id=...`, which rebuilds the results page from the saved criteria.

---

### Sell (built)

```text
Create Listing (photos)
 → AI Suggestions (category, details)
 → Category picker (L1, L2, L3)
 → Item Details (dynamic form from the category schema, pickup address, packed size)
 → Preview Listing
 → Plan Selection
 → Review and Submit (restricted-item check, Trust & Safety review)
 → Listing Submitted
My Listings (edit, close)
```

---

### Orders (built; opened from Profile)

```text
My Orders (filters) / Sold Orders (seller)
 → Order Details
 → Tracking
 → Confirm Receipt (receipt photos) / Reschedule failed delivery
 → Return (Planned)
 → Dispute (Planned)
Incoming Orders (seller)
 → Pack & Upload Proof → Schedule Pickup → Mark handed over
```

### Cart and Checkout (built)

```text
Cart (delivery or self-pickup per line, courier choice)
 → Checkout: summary → payment (mock gateway until a provider is chosen) → result
Buy Now from the listing or an accepted offer
```

### Photo Search (built)

```text
Photo Search landing (camera or gallery) → results with chips, filters and sort → edit chips (no new Vision call)
```

---

### Profile

```text
Profile
 → Saved Items
 → Subscription
 → Support
 → Settings
 → Incoming Orders (seller)
     → Pack & Upload Proof
     → Schedule Pickup / View Schedule
     → Order Details
```

Incoming Orders is a pushed screen with a back button, opened from the Profile hub (US-103, US-112). It is not a bottom-navigation tab.

The profile details screen edits only name and avatar and shows no city, date of birth or address. The Profile tab > Account has a "My Addresses" row that opens the My Addresses list (US-113): add, edit, rename, set as default and delete.

### Home Location (US-111)

The Home location header opens a sheet with exactly two options: "Use my current location" and "Use my saved location". There is no address entry, no Google Places and no address verification on Home. "Use my saved location" opens a pop-up listing all the saved addresses (name and full address, one radio button each, default pre-selected) from `GET /api/v1/users/me/addresses`; confirming the selected one with "Use this address" uses only its city, state and pincode to find listings near it. With no saved address the pop-up says an address is saved when the user buys or sells. The chosen place is kept on the device only and is never saved as an address or stored by the server; its city and state are sent to the server as transient search parameters (never logged) for filtering and ranking. Search and Home use city and state level location; there are no coordinates and no distance ranking (Sprint 3 LLD).

The shared address component (search field, verification, state picker) is not used on Sign Up or Home; it is reused at checkout and listing creation.

---

# 7. Mobile Screen Inventory

## Authentication (built)

```text
Splash
Onboarding
Mobile Verification
OTP Verification (MSG91 OTP widget; the app sends and verifies, the backend checks the token)
Create Your Profile (avatar, name, optional gender, verified email and phone, terms)
Aadhaar Verification
Login (mobile OTP, Google Sign-In; Apple Sign-In is not built)
Account Security (sessions, email and mobile change)
```

---

## Seller Screens

```text
Create Listing
Capture Photos
AI Suggestions
Plan Selection
Listing Management
Offer Management
Seller Analytics
Incoming Orders
Pack & Upload Proof
Schedule Pickup
```

---

## Buyer Screens

```text
Home
Search
Photo Search
Listing Details
Saved Items
Cart
Checkout
```

---

## Communication (built)

```text
Chats list, Chat thread (images, offers and counter-offers in the thread, delivery and read state)
Voice Call, Video Call (LiveKit, in-app only; off until the environment enables calls)
Block and Report
Offers received, Negotiation, Price agreement
```

---

## Order Management

```text
Orders
Order Details
Tracking
Returns
Disputes
```

---

## Premium Features

```text
Premium Plans
Subscription Management
Photo Search
```

Listing photos, packing proof and receipt photos use the backend Media API to obtain short-lived direct upload authorization. Clients never receive permanent object storage credentials and never construct provider bucket/key names directly.

Photo Search supports camera capture or gallery selection, preview and retake, upload progress, quota and paywall feedback, no-result recovery, editable interpretation chips, and filters and sort for price, city and state, condition and seller rating (there is no distance ranking). The buyer's photo is sent directly to `POST /api/v1/search/photo` as multipart and is **not uploaded as media, stored or shown through any URL**; the server holds it in memory for the request only.

---

## Support

```text
AI Assistant
Support Tickets
Human Chat
Call Support
```

---

# 8. Mobile API Strategy

All APIs accessed through:

```text
ApiClient
```

using:

```text
Dio HTTP Client
```

---

## API Layers

```text
Screen
 ↓
Provider
 ↓
Repository
 ↓
Api Client
 ↓
Backend API
```

---

# 9. Offline Strategy

**Not built.** The app currently stores only the session tokens (secure storage) and small preferences on the device (for example the language and the chosen Home place, which is never sent to the server as an address). It does not cache lists or queue offline actions; failures show the standard error states in section 21. The design below remains the target and is not scheduled.

## Cached Locally (target)

* User profile
* Saved items
* Recent searches
* Notifications
* Settings

---

## Offline Actions Queue (target)

```text
Save Listing Draft
Chat Draft
Support Ticket Draft
```

---

# 10. Push Notifications

## Technology

```text
Firebase Cloud Messaging (built, US-131)
```

The app registers its token with `PUT /api/v1/devices/push-token`; `DELETE /api/v1/devices/push-token` removes it. The backend sends through FCM only when the user has no live realtime session (presence). Android is verified; iOS is ready and waits for the Apple developer account. In-app notifications (`GET /api/v1/notifications`) are the system of record; push is a delivery channel.

---

## Notification Types

### High Priority

```text
Order Updates
New Order Received (seller, opens Incoming Orders)
Payment Updates
Disputes
Account Security
```

---

### Medium Priority

```text
Messages
Offers
Tracking Updates
```

---

### Low Priority

```text
Marketing
Recommendations
```

---

# 11. Mobile Security

## Storage

Use:

```text
Flutter Secure Storage
```

Store:

* JWT access token
* Refresh Token (single use, rotated on every refresh)
* Device ID

---

## Security Controls

* Screenshot protection on sensitive screens: **built** (`screen_protector`, reference counted; Aadhaar today, payment and bank screens as they are built)
* SSL Pinning: **Planned** (US-109, Sprint 9)
* Root Detection: **Planned** (US-109)
* Jailbreak Detection: **Planned** (US-109)
* Store compliance checks run in CI (`tool/check_store_compliance.sh`)

---

# 12. Web Application Architecture

> **Not started.** `valuex-web` contains only a README. Stack, state management, translation format and routing below are the intended design and may change when web work begins (the translation file format is explicitly undecided). The web app and the Admin Portal (which also hosts the Support Console, Part 8 §14) are the next frontend builds after the Sprint 10 admin stories. The backend already allows the web origin (`CORS_ORIGIN_WEB`) and the admin origin (`CORS_ORIGIN_ADMIN`).

## Technology Stack

```text
React
TypeScript
Redux Toolkit
React Query
Material UI
```

---

## Architecture Style

```text
Feature-Based Architecture
```

---

# 13. React Folder Structure

```text
src/

├── app
├── api
├── components
├── layouts
├── pages

├── features
│   ├── auth
│   ├── profile
│   ├── listings
│   ├── search
│   ├── cart
│   ├── orders
│   ├── support

├── store
├── routes
├── hooks
├── utils
└── types
```

---

# 14. State Management (Web)

## Redux Toolkit

Global state:

```text
Auth
User
Cart
Notifications
```

---

## React Query

Server state:

```text
Listings
Orders
Search Results
Subscriptions
```

---

# 15. Web Routing

```text
/
 /login
 /search
 /listing/:id
 /profile
 /orders
 /cart
 /support
```

---

# 16. Admin Portal Architecture

## Modules

### User Management

```text
Search Users
Suspend User
Ban User
```

---

### Listing Moderation

```text
Review Listings
Approve Listing
Reject Listing
```

---

### Disputes

```text
Review Evidence
Resolve Dispute
```

---

### Fraud Monitoring

```text
Fraud Dashboard
Risk Scores
```

---

### Analytics

```text
GMV
Conversion
Photo Search Usage
Revenue
```

---

# 17. Frontend Performance Strategy

## Mobile

### Targets

| Metric         | Target  |
| -------------- | ------- |
| App Startup    | < 3 sec |
| Screen Load    | < 1 sec |
| Search Results | < 2 sec |
| Photo Search   | New photo: p95 < 4 sec to first results; chip edit, filter, paging: p95 < 800 ms (Sprint 13 LLD D10) |

---

## Optimizations

* Lazy Loading
* Pagination
* Client-side pre-upload validation and optional compression
* CDN-backed AVIF/WebP image variants (thumbnail/card/detail/zoom)
* Cached Network Images
* Upload progress and retry for direct media uploads

---

# 18. Frontend Analytics

> **Replaced by Part 8 §8 (approved observability design).** Product analytics, funnels and session replay use **PostHog** (identified by the internal user id, never mobile or email); crashes and ANRs use **Firebase Crashlytics**; performance uses **Firebase Performance**; every API call carries `x-correlation-id`, `x-journey-session-id`, `x-client-platform` and `x-client-version`; navigation emits a standard `screen_viewed` event; replay masks OTP, Aadhaar, address, bank and payment screens; the app sends a presence heartbeat for the Support Console. None of this is built yet (story OBS-US-002 and later client stories). The event names below are the first-design list; the standard taxonomy in Part 8 §8.1 supersedes them (for example `UserLoggedIn` becomes `user_login_succeeded`).

## Events (first design, superseded)

### Authentication

```text
UserRegistered
UserLoggedIn
```

---

### Listings

```text
ListingCreated
ListingPublished
```

---

### Search

```text
SearchPerformed
PhotoSearchPerformed
```

---

### Commerce

```text
OfferCreated
OrderPlaced
PaymentCompleted
```

---

### Subscription

```text
PlanPurchased
PlanRenewed
```

---

# 19. Accessibility

## Mobile

* Screen Reader Support
* Dynamic Font Scaling
* Color Contrast Compliance
* Touch Targets > 44px

---

## Web

* WCAG 2.1 AA
* Keyboard Navigation
* ARIA Labels
* Accessible Forms

---

# 20. Localization

## Languages

MVP (decision 2026-11-06): English (default) and Hindi only.

```text
English (default)
Hindi
```

Other Indian languages (Tamil, Telugu, Bengali, Marathi, Kannada, Gujarati, Malayalam, Punjabi) are post-MVP.

---

## Translation Strategy

**Mobile (Flutter):** ARB files generated with `flutter_localizations` and `intl`. `app_en.arb` is the template and default; `app_hi.arb` holds Hindi. No hardcoded strings in widgets.

```json
{
  "login": "Login",
  "search": "Search"
}
```

**Web:** translation file format to be decided with the web stack.

**Server messages:** email and SMS are English only until a language preference is stored on the server (US-115).

---

# 21. Error Handling

## Standard Error UI

### Network Failure

```text
Unable to connect
Retry
```

---

### Server Failure

```text
Something went wrong
Try Again
```

---

### Authorization Failure

```text
Session expired
Please login again
```

---

# 22. Feature Flags

All premium and AI features must support:

```text
Feature Toggle
```

Built toggles are server-side configuration that the app reads from API behaviour: `CALLS_ENABLED` (calls answer 503 `ERROR_CALLS_UNAVAILABLE` and the app shows "coming soon"), `CHECKOUT_ENABLED`, `VALUEX_AI_ENABLED` and Admin-managed settings. A general remote feature-flag service is not built.

Examples:

```text
Photo Search
Voice Calls
Video Calls
Premium Plans
AI Assistant
```

---

# 23. Frontend Deployment

## Mobile

### Android

```text
Google Play Store (release: US-138, US-139; Sprint 6B)
```

---

### iOS

```text
Apple App Store (release: US-138, US-140; Sprint 6B)
```

---

## Web

```text
React Build
 → CDN
 → Web Hosting
```

---

## Admin

```text
React Build
 → Secure Internal Domain
```

---

# 24. Frontend Quality Gates

### Mobile

* `flutter analyze --fatal-infos`
* Unit Tests and Widget Tests with line coverage of hand-written code at or above 85% (`tool/check_coverage.sh`, mobile CI)
* Integration Tests (`integration_test`)
* Generated provider files must match a clean `build_runner` run (CI regenerates and diffs)
* Store compliance static check; Android and iOS debug builds in CI

---

### Web

* Unit Tests
* Component Tests
* E2E Tests

---

# 25. Part 5 Completed

Deliverables:

* Flutter Architecture
* React Architecture
* Admin Portal Architecture
* State Management Strategy
* Navigation Architecture
* Screen Inventory
* Security Design
* Offline Strategy
* Push Notifications
* Accessibility
* Localization
* Frontend Analytics
* Deployment Strategy

---

## Next Document

```text
Part 6 – Security Architecture, Deployment Architecture, DevOps, CI/CD, Monitoring & Disaster Recovery
```

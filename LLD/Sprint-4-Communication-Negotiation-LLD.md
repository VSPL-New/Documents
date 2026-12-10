# Low Level Design - Sprint 4: Communication & Negotiation

> **Metric names (OBS-US-002, 2026-12-10):** the meter names written in this document are the names before the rename. Each gains the `valuex.` prefix and loses a `.total` suffix; `valuex-backend/docs/observability/metric-inventory.md` lists every old and new name with its tags.

**Document Version:** 0.13 (2026-11-22). The product owner answered section 9.1 on 2026-11-15: D1 to D3 and D6 to D22 are confirmed as written; D4, D5 and D13 are changed as recorded in the change log and in section 9.1. **Voice and video calls are built on LiveKit (2026-11-22); no call is recorded or transcribed in the MVP (decision D24)**, so the transcript design in Part G (G.3 to G.11) is kept only as a deferred design. US-132 (as-built notes in C.10), US-069 with US-013, built together (D.11 and E.11), US-130 with the chat wiring (A.11), US-131 (B.11) US-017 (I.11), US-076 (J.11), US-018 (K.11), US-080 (L.11) and US-068 (M.11) are done; the other stories are not yet implemented.
**Product:** ValueX (the app and business name shown to users is JustQlic)
**Sprint:** Sprint 4 - Communication & Negotiation
**Stories Covered:** US-069, US-013, US-014 (voice call, LiveKit), US-015 (video call, LiveKit; transcript deferred), US-016 (chat and call-log parts), US-017, US-076, US-018, US-080, US-068, and three proposed prerequisite stories found missing while designing: US-130 Realtime Gateway (Part A), US-131 Push Notification Channel (Part B) and US-132 Block and Report User (Part C)
**Repos:** valuex-backend, valuex-mobile, infra (WebSocket ingress, Redis, FCM secrets, LiveKit keys and the webhook route). `valuex-web` is not touched (Admin endpoints only, no console screen until Sprint 10). `valuex-ai` is not touched (message screening is rule based).
**Sprint Goal:** Enable buyer-seller interaction and price negotiation: contact from a listing, chat, stored communication history, offers and counter offers with a locked accepted price, a backend guard that stops checkout without an accepted price, automatic expiry of stale negotiations, and a Buy Now path that skips negotiation. In-app voice and video calls (app to app on LiveKit, no phone network, nothing recorded or transcribed in the MVP, a call log only) complete the contact options.

**Change Log:**

| Version | Date | Change |
|---|---|---|
| 0.15 | 2026-12-05 | Mobile follow-up (offers in the conversation), no backend change. (1) An offer, counter, answer or agreement writes a card into the thread without a `chat.*` event, so an open chat, the Chats list and the unread dot did not update until the next reconnect or poll. The thread, list and unread providers now also listen to `negotiation.*` and `agreement.*` events and re-read when the event's `listingId` is the thread's listing. (2) "Make an Offer" is offered inside the conversation for the buyer: a chip above the composer opens the Make Offer sheet, or "View offer" when a negotiation is open; it is hidden when the listing's `offer` capability is not available, for the seller, and in a read-only thread. The state comes from the public listing (`capabilities.offer`, `contact.negotiationId`), so no field was added to the thread response. |
| 0.14 | 2026-11-24 | US-019 follow-up (Add to Cart from an accepted offer): the listing page no longer has Add to Cart, so the Make Offer control of K.7 is now followed by Buy Now only. Add to Cart is offered on the accepted-offer card in the chat and on the negotiation screen (buyer only); a new card kind `ADDED_TO_CART` and an in-app notification `CART_ITEM_ADDED` (no push) tell the seller once per agreement. Saved items shows "View details". Details in Sprint 5 LLD A.9. Also fixed: a seller could not accept an offer while the same buyer held a Buy Now reservation on the item (M.11 row 13). |
| 0.13 | 2026-11-22 | **LiveKit chosen as the call provider (closes O1) and call transcripts deferred out of the MVP (new decision D24).** Voice (Part F) and video (Part G) are built together on LiveKit; the plan is `US-Implementation-Plans/US-014-US-015-Implementation-Plan.md`. Nothing is recorded or transcribed: no consent step, no on-device speech-to-text, no `call_transcript_segments`, no consent or transcript columns on `call_sessions`, no transcript endpoints, no transcript settings, no Admin transcript endpoint, no speech-recognition permission. A call keeps its call log only. The transcript design (G.3 to G.11) is kept as a deferred design for a later story. D23 is superseded for the MVP; O7 and O8 are closed for the MVP. F.3 to F.8 and Parts C, H and N updated to match. |
| 0.12 | 2026-11-19 | US-019 (Add to Cart, Sprint 5) closes the cart hand-offs: the mobile data layer and strings of K.7 shipped with the cart (K.11 row 11), the cart badge and Add to Cart are live in the app, and Buy Now now adds its reservation to the cart and opens it (M.11 row 14). Details in Sprint 5 LLD A.8. |
| 0.11 | 2026-11-19 | US-131 (Push Notification Channel) built, backend, mobile and infra: as-built notes in B.11 (migration `V40` with the token table and three Admin-managed settings; `PushPort` with `FcmPushAdapter` and `NoopPushAdapter`; `PushPolicy`, `PushCopy` (English and Hindi, generic text), `PushChannelSender` with three tries, `PushDispatcher` on a bounded pool after commit; chat pushed for every message with the collapse key `chat:{threadId}` and offer events pushed through the dispatcher; tokens revoked at sign-out, at account state change (`REQUIRES_NEW`) and by a daily cleanup; mobile install id, registration lifecycle, permission sheet, off banner, `/chats/{id}` deep link, Android channels and manifest, iOS entitlement ready but not verified; the Firebase files stay out of git). E.11 rows 3 and 13 point to it. |
| 0.10 | 2026-11-18 | US-068 (Direct Buy Now Flow) built, backend and mobile: as-built notes in M.11 (migration `V39`: `listings.buy_now_enabled` and the two Buy Now settings; `valuex.checkout.enabled` default off, so Buy Now ships dark until the Sprint 5 checkout while the seller switch, the capability reasons and search hiding work now; `POST /listings/{id}/buy-now` and `DELETE /price-agreements/{id}`; the listing lock is taken first so a price edit cannot slip in; a price change cancels Buy Now reservations before the edit commits and tells the buyer (`BUY_NOW_PRICE_CHANGED`); the buyers own open offer is withdrawn; held listings are hidden from search result pages; `agreement.updated` of US-018 reused; mobile switch, button messages, `ReservationTimer` and notification texts). K.11 row 9 and I.11 point to the closed items. |
| 0.9 | 2026-11-18 | US-018 (Prevent Checkout Without Price Acceptance) built, backend only: as-built notes in K.11 (no migration; `CheckoutPriceGuard` with `requireValid` and `markConsumed` inside the order transaction, taking the listing lock, then the negotiation row, then the agreement row; status derived in one place for the guard and the two status endpoints; `agreement` block on the listing details `contact`; `agreement.updated` to the buyer for created, cancelled and consumed; `CheckoutPriceGuardContractTest` for Sprint 5). The mobile data layer of K.7 moves to Sprint 5 with the cart (US-019). |
| 0.8 | 2026-11-18 | US-080 (Auto-Expire Inactive Negotiations) built, backend only: as-built notes in L.11 (migration `V38`: the warning index; `NegotiationExpiryJob` with a warning pass and an expiry pass and `AgreementExpiryJob` for unused price locks, each row locked together with its due-check (`SKIP LOCKED`); chat messages extend the deadline but never revive a negotiation past its end or go beyond the lifetime; notifications `NEGOTIATION_EXPIRING` (to the person whose turn it is), `NEGOTIATION_EXPIRED` and `AGREEMENT_EXPIRED` with a neutral card; listing lock before row lock in the lock job). Mobile texts and the "Make a new offer" action are a separate follow-up. I.11 row 7 points to L.11. |
| 0.7 | 2026-11-18 | US-076 (Seller Negotiation Management) built: as-built notes in J.11 (migration `V37`: the seller index and the `NEGOTIATION_WARNING_BEFORE_HOURS` setting with its cross-field rule, `warnAt` filled; accepting an offer for goods now declines the other open negotiations in the same transaction with `OFFER_SUPERSEDED`; `GET /offers/received` and its summary; one `OFFERS` badge, in the profile hub and in `badge.updated`; `ERROR_OFFER_EXPIRED` for the seller; mobile Offers screen with Received and Sent, counter slider, accept confirmation). I.11 rows 5, 7, 8 and 10 point to the closed items. |
| 0.6 | 2026-11-17 | US-017 (Price Negotiation) built: as-built notes in I.11 (migration `V36`, JDBC repositories, ports `ListingFactsPort`, `NegotiationChatPort` and `OfferAvailabilityPort`, price lock with exclusivity guard, realtime and in-app notifications, cancellation on listing and account changes, buyer and seller screens). The `offer` capability and `contact.negotiationId` are live (D.11 rows 4 and 5 are superseded). The seller inbox and auto-reject of other offers stay with US-076, the checkout control with US-018 and Sprint 5. |
| 0.5 | 2026-11-17 | US-130 (Realtime Gateway) built with the chat wiring: as-built notes in A.11 (the tunable limits are Admin-managed `CommunicationSetting` keys, migration `V35__realtime_settings.sql`, no PostgreSQL table; `session.close` control message; chat events `chat.message.created`, `chat.message.delivered`, `chat.read`, `chat.typing` and `chat.thread.updated` and the three inbound chat frames; mobile `RealtimeClient`, re-sync, polling only while the socket is down, reconnecting strip and typing line). E.11 rows 3 and 13 updated. Later migrations renumbered (calls `V36`, negotiation `V37`, Buy Now `V38`). |
| 0.4 | 2026-11-17 | US-069 and US-013 built as one story: as-built notes in D.11 and E.11 (migrations `V33` and `V34` split, chat on REST and 15 second polling with in-app notification while realtime and push (US-130, US-131) are not built, `422` through a new exception, image cleaning through a media port, Make an Offer and Call and Video shown as coming soon, new settings keys, mobile screens). |
| 0.3 | 2026-11-16 | US-132 (Block and Report User) built: as-built notes in C.10 (migration V32, validation errors answer 400 not 422, report resolvers and the hold port prepared for chat and calls, `CommunicationSetting` registry started with `REPORTS_PER_DAY`). |
| 0.2 | 2026-11-15 | Product owner decisions applied. **D4:** voice and video are app-to-app calls only; no phone network, no telephony or SIP bridging, no phone numbers; the call provider is not chosen, so US-014 and US-015 (and the call part of US-016) are on hold, and the design is provider-neutral (no vendor is named as the plan). **D5:** no call is recorded, audio or video; the plan saves text transcripts only; the transcription options and the chosen one (on-device speech-to-text, new decision D23) are in G.11. **D13:** a message with restricted terms is not delivered; the sender is alerted and may choose Deliver message after a policy agreement (E.4, E.5, E.7). Recording-related tables, settings, buckets, jobs and errors are replaced by transcript equivalents. All other decisions are confirmed. |
| 0.1 | Nov 2026 | First draft of all ten stories and three proposed prerequisite stories. Resolves the question Sprint 3 left open (section 8, item 3, and conflict C9 there): listings stay `PUBLISHED` and visible while chats and negotiations run (decision D6). Proposed decisions D1 to D22, conflicts C1 to C20 and open items O1 to O14 are in section 9. The draft was reviewed adversarially before release; the concurrency, retention, privacy and endpoint findings were applied (atomic checkout consumption, synchronous Buy Now price-change cancellation, expiry-aware reservations, hold-aware retention deletion, either-side heartbeat rule, server-side chat image sanitisation, evidence holds from reports, role-split evidence access, the real listing edit endpoint). |

**Reference Documents:**
- [Sprint-plan.md](../Sprint-plan.md) - Sprint 4 section
- [user-stories.md](../user-stories.md) - US-069, US-013, US-014, US-015, US-016, US-017, US-076, US-018, US-080, US-068 (and the US-118 update of 2026-11-13 on negotiated prices)
- [PRD v1.3](../PRD_ValueX_v1.3.md) - FR-7 to FR-12, FR-46, FR-58, real-time chat latency under 1 second, persistent chat history and call logs (call transcripts are deferred, D24)
- [HLD Part 1 - High Level Architecture](../HLD/01-High-Level-Architecture.md) - communication and negotiation services
- [HLD Part 2 - Backend Architecture](../HLD/02-Backend-Architecture.md) - §4.6 Communication Module, §4.7 Negotiation Module
- [HLD Part 3 - Data Architecture](../HLD/03-Data-Architecture.md) - §4.4 Negotiation Domain, §4.12 Communication Domain, §9 and §14 retention
- [HLD Part 5 - Frontend Architecture](../HLD/05-Frontend-Architecture.md) - Communication screens, §10 Push Notifications
- [HLD Part 6 - Security, Deployment & DevOps](../HLD/06-Security-Deployment-DevOps.md) - encryption, rate limiting, spam messaging and mass negotiations
- [HLD Part 7 - API Integrations, Release & Risk](../HLD/07-API-Integrations-Release-Risk.md) - §7 Negotiation APIs, §19 WebSocket APIs, §23 Communication Integration
- [LLD Sprint 3](Sprint-3-Discovery-Search-LLD.md) - sections 1.6 (Admin-managed settings), 8 and 9 (cross-cutting notes), Part C (listing capabilities), Part D (saved listings), Part E (US-118 close action)
- [LLD Sprint 1](Sprint-1-Identity-User-Management-LLD.md) - notifications, Aadhaar gating, profile hub badges
- [valuex-mobile/docs/Flutter-Design-System.md](../../valuex-mobile/docs/Flutter-Design-System.md)
- [CODING_STANDARDS.md](../CODING_STANDARDS.md)
- [Valuex-Object-Storage-Design-Decision.md](../Valuex-Object-Storage-Design-Decision.md) - private buckets and short-lived links for chat images
- [.claude/skills/lld-generator.md](../../.claude/skills/lld-generator.md) - the outline this document follows (see section 1.9)

---

## Sprint 4 Story Map & Dependency Order

| Part | Story | Title | SP | Repos | Depends on | Status |
|---|---|---|---|---|---|---|
| A | US-130 (new, proposed) | Realtime Gateway (WebSocket) | 5 (proposed) | backend, mobile, infra | S0-001, US-107 | active |
| B | US-131 (new, proposed) | Push Notification Channel (FCM) | 5 (proposed) | backend, mobile, infra | US-077 | active |
| C | US-132 (new, proposed) | Block and Report User | 3 (proposed) | backend, mobile | US-003 | active |
| D | US-069 | Buyer Initiates Contact from Listing | 3 | mobile, backend | US-012, US-132 | active (Call and Video entries stay disabled) |
| E | US-013 | Chat with Seller | 8 | backend, mobile | US-069, US-130, US-131 | active |
| F | US-014 | In-App Voice Call (was "Masked Voice Call") | 8 | backend, mobile | US-013 | planned on LiveKit ([plan](../US-Implementation-Plans/US-014-US-015-Implementation-Plan.md)); built together with US-015 |
| G | US-015 | In-App Video Call (was "Video Call with Recording"; the transcript is deferred, D24) | 8 | backend, mobile | US-014 | planned on LiveKit; transcript **deferred beyond the MVP** |
| H | US-016 | Communication History Storage | 5 | backend | US-013 (chat), US-014 (call logs) | active for chat and call logs; call transcripts deferred (D24) |
| I | US-017 | Price Negotiation | 8 | backend, mobile | US-013 | active |
| J | US-076 | Seller Negotiation Management | 5 | backend, mobile | US-017 | active |
| K | US-018 | Prevent Checkout Without Price Acceptance | 3 | backend | US-017 | active |
| L | US-080 | Auto-Expire Inactive Negotiations | 3 | backend | US-017 | active |
| M | US-068 | Direct Buy Now Flow | 5 | backend, mobile | US-012, Part I (shared price agreement) | active |

The ten planned stories add up to 56 SP; the three proposed stories add 13 SP, 69 SP in all. With US-014 and US-015 (16 SP) built later on LiveKit, the **first waves are 53 SP** (US-016 is counted whole although its call-log part follows the calls), which is close to the size of the other sprints (section 9.4, O13). **What the calls switch means:** the call code is built behind `valuex.calls.enabled`, which stays `false` until an environment has its LiveKit project, keys and webhook, so the `call` and `video` capabilities report `COMING_SOON` and the Call and Video buttons stay disabled as they are today. The design was first written provider-neutral while the provider was undecided; LiveKit was chosen on 2026-11-22.

```mermaid
graph LR
    US012[US-012 Listing<br/>Details built] --> US069[US-069 Contact]
    US130[US-130 Realtime<br/>Gateway] --> US013[US-013 Chat]
    US131[US-131 Push<br/>Channel] --> US013
    US132[US-132 Block and<br/>Report] --> US069
    US069 --> US013
    US013 --> US014[US-014 Voice Call<br/>LiveKit]
    US014 --> US015[US-015 Video Call<br/>LiveKit]
    US013 --> US016[US-016 History Storage<br/>chat and call logs]
    US014 -. call logs .-> US016
    US013 --> US017[US-017 Price Negotiation]
    US017 --> US076[US-076 Seller Offers]
    US017 --> US018[US-018 Checkout Guard]
    US017 --> US080[US-080 Auto-Expire]
    US012 --> US068[US-068 Buy Now]
    US017 -. shared price agreement .-> US068
    US018 -. consumed by .-> S5[Sprint 5 Cart and Checkout]
    US068 -. consumed by .-> S5
```

**Recommended build order:** US-130, US-131 and US-132 in parallel; then US-069 and US-013; then US-016 (chat retention and evidence), and in parallel the negotiation track (US-017, then US-076, US-018 and US-080 in parallel) and US-068 once the price agreement table of US-017 exists. The call track (US-014 and US-015, built together on LiveKit; plan in `US-Implementation-Plans/US-014-US-015-Implementation-Plan.md`) can start once the LiveKit account and the two device spikes are done; the call-log part of US-016 follows it. Part H is written so that its chat retention rules can be built first and the call-log rules added later. Call transcripts are not part of the MVP (D24).

This document has one self-contained part per story, in build order. Section 1 defines the shared pieces that later parts reuse by reference: the module layout, the realtime event envelope, the conversation thread, the price agreement, the Admin-managed settings, the notification catalogue and the external integrations.

## Master Table of Contents

- [1. Sprint 4 Architecture Overview](#1-sprint-4-architecture-overview)
- [Part A - US-130: Realtime Gateway (new)](#part-a---us-130-realtime-gateway-new)
- [Part B - US-131: Push Notification Channel (new)](#part-b---us-131-push-notification-channel-new)
- [Part C - US-132: Block and Report User (new)](#part-c---us-132-block-and-report-user-new)
- [Part D - US-069: Buyer Initiates Contact from Listing](#part-d---us-069-buyer-initiates-contact-from-listing)
- [Part E - US-013: Chat with Seller](#part-e---us-013-chat-with-seller)
- [Part F - US-014: In-App Voice Call](#part-f---us-014-in-app-voice-call)
- [Part G - US-015: In-App Video Call (transcript deferred)](#part-g---us-015-in-app-video-call-transcript-deferred)
- [Part H - US-016: Communication History Storage](#part-h---us-016-communication-history-storage)
- [Part I - US-017: Price Negotiation](#part-i---us-017-price-negotiation)
- [Part J - US-076: Seller Negotiation Management](#part-j---us-076-seller-negotiation-management)
- [Part K - US-018: Prevent Checkout Without Price Acceptance](#part-k---us-018-prevent-checkout-without-price-acceptance)
- [Part L - US-080: Auto-Expire Inactive Negotiations](#part-l---us-080-auto-expire-inactive-negotiations)
- [Part M - US-068: Direct Buy Now Flow](#part-m---us-068-direct-buy-now-flow)
- [8. Sprint 4 Cross-Cutting Notes](#8-sprint-4-cross-cutting-notes)
- [9. Decisions, Conflicts and Open Items](#9-decisions-conflicts-and-open-items)

---

# 1. Sprint 4 Architecture Overview

## 1.1 Principles

1. **PostgreSQL is the source of truth; realtime is a hint.** A chat message, offer, call state or agreement is committed to PostgreSQL first. The WebSocket, Redis fan-out and push only tell a device that something changed. After any gap (reconnect, killed app) the app re-reads over REST using sequence cursors, so a lost realtime event never loses data.
2. **Writes go over REST, change notifications come over WebSocket** (decision D2). Sending a message, making an offer or accepting one is an ordinary authenticated HTTP call with validation, rate limits, idempotency keys and standard error codes. The socket carries server-to-client events and a few small client signals (typing, acknowledgements, call heartbeat).
3. **Nothing blocks on a provider.** The call media provider (LiveKit), FCM and the object store are reached through ports with timeouts, a circuit breaker and a fallback (section 1.8). A provider outage degrades one feature (for example "Call unavailable") and never breaks chat, offers or listing details.
4. **The listing stays live while people talk and negotiate** (decision D6). Many buyers can chat and negotiate on one listing at once. Exclusivity exists only where money is about to move: an accepted price (24 hours) or a Buy Now reservation (15 minutes) reserves the item through one table, `price_agreements` (section 1.4).
5. **Every business number is an Admin-managed setting** (Sprint 3 decision D19, section 1.6 here). Limits, timers, retention days and rate limits are not constants. Deployment-only values (timeouts, batch sizes, ports, provider endpoints) stay configuration (section 1.5).
6. **No phone number, email or address ever reaches the other party** in a DTO, notification, push, log line or call screen. Calls are app-to-app only (no phone network, no telephony or SIP bridging), so no number is involved at all (decision D4). **No call is recorded or transcribed in the MVP**: neither audio nor video nor any text of a call is stored; only the call log (who, when, how long, how it ended) is kept (decisions D5 and D24).
7. **Existing conventions are reused:** `ApiResponse` envelope, `BusinessException`, `NotFoundException`, `ForbiddenException`, `ConflictException`, `DomainEventPublisher` with `@TransactionalEventListener`, the generic `StateMachine<S>` (every transition writes a history row and publishes an event), `RedisCacheService.checkRateLimit`, `PlatformSettingsService` snapshots, `AuditLogger`, programmatic Resilience4j (as in `AiGatewayConfig`), `@RequiresIdentityVerification` (Aadhaar gating), `ProfileMenuBadgeProvider`, `ListingEngagement`, Flyway, and scheduled jobs in the style of `SuspendedAccountAutoLiftJob`.

## 1.2 Component View

```mermaid
graph TB
    Mobile[Flutter app] -- REST --> API[Spring Boot REST APIs]
    Mobile <-- WebSocket /ws/v1 --> RT[Realtime Gateway]
    Mobile <-- app-to-app call media --> RTC[(LiveKit)]
    API --> Chat[ChatService]
    API --> Calls[CallService]
    API --> Neg[NegotiationService]
    API --> Agree[PriceAgreementService]
    Chat --> PG[(PostgreSQL)]
    Calls --> PG
    Neg --> PG
    Agree --> PG
    Chat -- events after commit --> Pub[RealtimePublisher]
    Calls --> Pub
    Neg --> Pub
    Pub --> Redis[(Redis pub/sub<br/>presence, tickets, rate limits)]
    Redis --> RT
    Chat --> Notify[NotificationDispatcher]
    Neg --> Notify
    Calls --> Notify
    Notify --> InApp[(notifications)]
    Notify --> PushCh[PushChannelSender]
    PushCh --> FCM[(Firebase Cloud Messaging)]
    Calls --> RtcPort[RtcProviderPort]
    RtcPort --> RTC
    RTC -- provider events --> WH[RtcWebhookController]
    WH --> Calls
    Jobs[NegotiationExpiryJob<br/>AgreementExpiryJob<br/>CallWatchdogJob<br/>CommunicationRetentionJob] --> PG
    Listing[Listing module<br/>events and ports] -. ListingStatusChangedEvent .-> Neg
    Listing -. ListingStatusChangedEvent .-> Chat
    Checkout[Sprint 5 cart and checkout] -. CheckoutPriceGuard .-> Agree
```

## 1.3 Package Additions (modular monolith, same layering as `auth` and `notification`)

The `communication`, `negotiation`, `cart` and `order` packages already exist from Sprint 0 as `package-info` and state-machine skeletons only; this sprint fills `communication` and `negotiation` and adds `realtime`.

```text
com.valuex.realtime                       (US-130)
  api/            RealtimeTicketController
  config/         WebSocketConfig, RealtimeHandshakeInterceptor
  application/    RealtimeGateway, RealtimePublisher, PresenceService, RealtimeTicketService, RealtimeEvent
  infrastructure/ RedisRealtimeBus, LocalSessionRegistry
com.valuex.notification (additions)       (US-131)
  api/            DeviceTokenController
  application/    PushChannelSender, PushMessage, port/PushPort
  domain/         DeviceToken; NotificationChannelType gains PUSH
  infrastructure/ FcmPushAdapter, NoopPushAdapter, DeviceTokenRepository, PushTokenCleanupJob
com.valuex.communication                  (US-132, US-069, US-013, US-016; US-014 and US-015 planned on LiveKit)
  api/            ChatController, BlockController, ReportController, AdminCommunicationController;
                  calls: CallController, RtcWebhookController
  application/
    dto/          ThreadResponse, MessageResponse, SendMessageRequest; calls: CallResponse, RtcCredentials, ...
    port/         ListingContextPort (implemented in listing), ParticipantDirectoryPort (implemented in auth),
                  CommunicationHoldPort; calls: RtcProviderPort
    service/      ContactEligibilityService, ChatService, MessageScreeningService, BlockService, ReportService,
                  CommunicationClosureService, CommunicationEvidenceService, CommunicationRetentionJob;
                  calls: CallService, CallWatchdogJob
  domain/         ChatThread, ChatMessage, ContactAttempt, UserBlock, CommunicationReport, CommunicationAccessLog;
                  calls: CallSession, CallEvent, CallState, CallStateMachine
  infrastructure/
    persistence/  repositories
    rtc/          LiveKitRtcAdapter (token factory, API client, webhook verifier) and MockRtcAdapter
    (deferred, D24: CallTranscriptSegment, TranscriptService, TranscriptReconcileJob, transcription/ adapters)
com.valuex.negotiation                    (US-017, US-076, US-018, US-080, US-068)
  api/            NegotiationController, OfferController, PriceAgreementController, BuyNowController
  application/
    dto/          OfferRequest, NegotiationResponse, OfferReceivedItem, PriceAgreementResponse, BuyNowRequest, ...
    port/         ThreadNegotiationPort (defined in communication, implemented here)
    service/      NegotiationService, OfferRulesService, OfferEligibilityService, PriceAgreementService,
                  CheckoutPriceGuard, BuyNowService, NegotiationNotificationService,
                  NegotiationListingEventListener, NegotiationActivityListener, NegotiationExpiryJob,
                  AgreementExpiryJob, OffersBadgeProvider
  domain/         Negotiation, Offer, NegotiationStatusHistory, PriceAgreement,
                  NegotiationState (extended), NegotiationStateMachine (extended)
  infrastructure/ persistence/
com.valuex.listing (additions)
  application/port/   ContactCapabilityPort, OfferCapabilityPort (implemented in communication and negotiation)
  application/        PublicListingService composes both; ListingEngagement.chatCount reads chat threads
  domain/             Listing gains buy_now_enabled
com.valuex.search (changes)
  infrastructure      ListingIndexSourceAdapter gains retainBrowsable (live and not reserved) for result pages only;
                      retainLive is unchanged (decision D22)
```

Dependency rules: `communication` and `negotiation` reach listing and user data only through ports implemented in the listing and auth modules (the way `search` reaches listings through `ListingIndexSourcePort`). `negotiation` calls `communication` only through domain events and one narrow service, `ChatService.postSystemMessage`. `listing` never imports `communication` or `negotiation` classes; it calls the two capability ports.

## 1.4 Shared Building Blocks

| Block | Used by | Definition |
|---|---|---|
| **Realtime event envelope** | A, D to M | `{"v":1,"type":"chat.message.created","id":"<uuid>","ts":"<ISO-8601 UTC>","data":{...}}`. `id` is unique per event so a client can ignore duplicates. Events are hints: payloads carry ids, sequence numbers and small summaries; the one exception is `chat.message.created`, which carries the message itself (at most about 3 KB, the same shape as the REST response) so a thread updates without a round trip. The full list of types is in A.4. |
| **Conversation thread** (`chat_threads`) | D, E, F, G, H, I | One thread per buyer and listing (`UNIQUE (listing_id, buyer_id)`), created by the first contact of any kind: chat, call, video call or offer (decision D16). Chat messages, call summaries and offer cards are all rows of the thread, so one screen shows the whole conversation and one retention rule governs it. |
| **System message** | E, F, G, I | A `chat_messages` row with `sender_id` null and a `message_type` of `LISTING_CONTEXT`, `OFFER_EVENT` or `CALL_SUMMARY`, plus a small `payload` JSON. Written by `ChatService.postSystemMessage` in the same transaction as the event that caused it. |
| **Price agreement** (`price_agreements`) | I, J, K, L, M, Sprint 5 | One row says "buyer B may buy listing L at price P until time T". Source is `OFFER` (the seller accepted a price) or `BUY_NOW` (the listed price, reserved for 15 minutes). A partial unique index allows at most one `ACTIVE` agreement per listing, which is the exclusivity rule; an agreement reserves only while `valid_until` is in the future, and code that decides (accept, Buy Now, checkout, search) clears stale rows under the listing lock first, so a late expiry job never blocks a sale. Sprint 5 cart and checkout read it only through `CheckoutPriceGuard` (Part K). |
| **Capability** | D, M | The `{available, reason}` object of the listing details response (Sprint 3 Part C). Sprint 4 computes it per caller instead of returning `COMING_SOON`. New reasons: `UNAVAILABLE`, `NOT_NEGOTIABLE`, `DISABLED_BY_SELLER`, `RESERVED`, `IDENTITY_REQUIRED`. `COMING_SOON` stays valid for `buyNow` until checkout exists (decision D10) and for `call` and `video` until the calls of US-014 and US-015 are built on LiveKit and `valuex.calls.enabled` is turned on (decision D4). A new capability, `offer`, is added next to `chat`, `call`, `video`, `cart` and `buyNow`. |
| **Rate limit** | D, E, F, I | `RedisCacheService.checkRateLimit(key, max, window)` with the maximum read from the Admin settings (section 1.6). A broken limiter never stops users (as in search). |
| **Participant directory** (`ParticipantDirectoryPort`) | C to M | `find(userId)` returns `displayName`, `accountState`, `aadhaarVerified`, `rating` and `ratingCount` (through `SellerReputationPort`). It never returns mobile or email. |
| **Listing context** (`ListingContextPort`) | D to M | `find(listingId)` returns `title`, `price`, `priceQualifier`, `negotiable`, `buyNowEnabled`, `quantity`, `status`, `sellerId`, `realEstate`, `thumbnail media id`. Implemented in the listing module over `ListingRepository`. |
| **Domain events** | E to M | Existing: `ListingStatusChangedEvent`, `ListingDeletedEvent`, `UserStateChangedEvent`. New: `ChatMessageCreatedEvent`, `CallStateChangedEvent`, `NegotiationChangedEvent`, `PriceAgreementChangedEvent`, `ThreadClosedEvent`. Notification and realtime listeners run `AFTER_COMMIT` and never throw into the caller; two listeners that protect integrity run `BEFORE_COMMIT` inside the caller's transaction: the negotiation activity bump (E.5) and the Buy Now price-change cancellation (M.5). |

## 1.5 Deployment configuration (`ValuexProperties`)

Technical values, set per environment. Product numbers are Admin-managed settings (section 1.6).

| Property | Default | Purpose |
|---|---|---|
| `valuex.realtime.enabled` | `true` | Master switch. When false the ticket endpoint answers 503 and the app falls back to polling (A.7). |
| `valuex.realtime.allowed-origins` | empty | Browser origins allowed on the WebSocket (mobile sends none). A browser origin must also be in `valuex.cors.allowed-origins`, because the CORS filter sees the handshake first. |
| ~~`valuex.realtime.ticket-ttl`, `max-sessions-per-user`, `ping-interval`, `idle-timeout`, `send-buffer-bytes`, `send-time-limit`, `max-inbound-message-bytes`~~ | | **Moved to Admin-managed settings (A.11, decision G3 of the US-130 plan):** `REALTIME_TICKET_TTL_SECONDS` 30, `REALTIME_MAX_SESSIONS_PER_USER` 3, `REALTIME_PING_INTERVAL_SECONDS` 25, `REALTIME_IDLE_TIMEOUT_SECONDS` 75, `REALTIME_SEND_BUFFER_BYTES` 524288, `REALTIME_SEND_TIME_LIMIT_SECONDS` 5, `REALTIME_MAX_INBOUND_BYTES` 8192, `REALTIME_INBOUND_FRAMES_PER_SECOND` 20, `REALTIME_TICKET_REQUESTS_PER_MINUTE` 30. |
| `valuex.push.provider` | `noop` | `fcm` in staging and production, `noop` in dev and CI. |
| `valuex.push.fcm.credentials-secret` | empty | Name of the secret holding the service account JSON. Never in the repository. |
| `valuex.calls.enabled` | `false` | Master switch for in-app voice and video calls (D4). While false the `call` and `video` capabilities report `COMING_SOON` and call endpoints answer `ERROR_CALLS_UNAVAILABLE`. Turned on per environment once the LiveKit account, keys and webhook are in place. |
| `valuex.rtc.provider` | `mock` | The call media provider adapter: `livekit` in staging and production (decision of 2026-11-22, closes O1), `mock` in dev and CI. |
| `valuex.rtc.livekit.url` | empty | The LiveKit project URL the apps connect to (a `wss://` address). |
| `valuex.rtc.credentials-secret` | empty | Name of the secret holding the LiveKit API key and API secret (secret manager only). |
| `valuex.rtc.webhook-secret` | empty | Not separate for LiveKit: LiveKit signs its webhooks with the API secret, so the verifier reads the same secret. Kept for a future provider that uses its own. |
| `valuex.rtc.token-grace` | 60s | Extra credential lifetime beyond the maximum call duration. |
| `valuex.rtc.connect-timeout` / `read-timeout` | 2s / 5s | Calls to the provider. |
| ~~`valuex.transcription.*`~~ | | **Deferred (D24):** the four transcription keys (`enabled`, `languages`, `max-batch` and `max-text-length`, `flush-grace`) are not built and not seeded; they return with the later transcript story (G.3 to G.11). |
| `valuex.communication.job.watchdog-interval` | 15s | `CallWatchdogJob` schedule. |
| `valuex.communication.job.retention-cron` | `0 30 2 * * *` | Daily retention run (02:30 Asia/Kolkata). |
| `valuex.negotiation.job.expiry-interval` | 60s | `NegotiationExpiryJob` and `AgreementExpiryJob` schedule. |
| `valuex.negotiation.job.batch-size` | 200 | Rows per job pass (`FOR UPDATE SKIP LOCKED`). |
| `valuex.checkout.enabled` | `false` | Turns the `buyNow` and `cart` capabilities on. Sprint 5 sets it to `true` with checkout (decision D10). |

**Environment variables** (new): `FCM_SERVICE_ACCOUNT_JSON`, `REALTIME_ALLOWED_ORIGINS`, `PUSH_PROVIDER`, `CALLS_ENABLED`; and, for calls, `RTC_PROVIDER`, `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET` (the last two from the secret manager). Secrets are listed in `dev-real.env.example` without values.

## 1.6 Admin-managed settings (every business number is configurable, Sprint 3 decision D19)

**Mechanism.** The same as Sprint 3 section 1.6: values live in `platform_settings` (`setting_key`, `setting_value`); two code registries, `CommunicationSetting` and `NegotiationSetting` (same shape as `DiscoverySetting`: kind, default, minimum, maximum, `parse`), are read through `PlatformSettingsService.communication()` and `PlatformSettingsService.negotiation()` snapshots, cached for `valuex.settings.cache-ttl` and evicted on save. A missing or invalid stored value falls back to the default, logs a warning and counts `settings.invalid{key}`. The migrations seed defaults with `INSERT ... ON CONFLICT (setting_key) DO NOTHING`, so an Admin value is never overwritten. The Admin UI is the platform settings screen of US-116 (Sprint 10), which gains these fields (section 8.7, item 9); until then a value is changed with a database update.

**`CommunicationSetting`**

| Key | Default | Range | Meaning |
|---|---|---|---|
| `CHAT_MESSAGE_MAX_CHARS` | 2000 | 100 to 5000 | Longest text message, counted in Unicode characters (US-013). |
| `CHAT_IMAGE_MAX_MB` | 5 | 1 to 10 | Largest shared image (US-013). |
| `CHAT_MESSAGES_PER_MIN` | 30 | 5 to 120 | Messages one user can send per minute across all threads. |
| `CHAT_NEW_THREADS_PER_DAY` | 20 | 1 to 100 | New conversations one buyer can start per day (spam prevention, US-069). |
| `CHAT_POLICY_OVERRIDES_PER_DAY` | 5 | 1 to 50 | How many times one user can choose "Deliver message" for a message blocked for restricted terms, per day (decision D13). |
| `CONTACT_ATTEMPTS_PER_PAIR_PER_HOUR` | 10 | 1 to 60 | Contact attempts (any channel) from one buyer to one seller per hour. |
| `CALL_ATTEMPTS_PER_PAIR_PER_HOUR` | 3 | 1 to 20 | Call and video requests from one buyer to one seller per hour (US-014, US-015). |
| `CHAT_PAGE_SIZE` | 30 | 10 to 100 | Messages per page. |
| `CHAT_NOTIFY_COALESCE_MINUTES` | 10 | 1 to 120 | At most one in-app chat notification per thread in this window. |
| `CHAT_AUTO_REPORT_FLAGS` | 3 | 1 to 20 | Flagged messages in 24 hours that raise an automatic report for review. |
| `REPORTS_PER_DAY` | 10 | 1 to 50 | Reports one user can file per day (Part C). |
| `CALL_RING_SECONDS` | 45 | 15 to 120 | How long a call rings before it ends as no answer. |
| `CALL_MAX_MINUTES` | 30 | 5 to 120 | Maximum call length, voice and video (US-014, US-015). |
| `CALL_JOIN_SECONDS` | 30 | 10 to 90 | Time both parties have to join after the call is accepted. |
| `CHAT_RETENTION_DAYS` | 180 | 30 to 730 | Chat history is kept this long after a conversation closes (US-013, US-016). |
| `CALL_LOG_RETENTION_DAYS` | 180 | 30 to 730 | Call logs are kept this long after a conversation closes (built with US-016). |
| ~~`CALL_TRANSCRIPT_RETENTION_DAYS`~~ | | | **Deferred (D24):** no transcript is stored in the MVP, so this setting is not seeded. It returns with the later transcript story (it was 180 days, editable by an Admin without a release, confirmed 2026-11-15). |
| `COMM_INACTIVE_CLOSE_DAYS` | 90 | 30 to 365 | A conversation with no activity this long counts as closed, which starts the retention clocks (decision D12). |
| `CONTACT_ATTEMPT_RETENTION_DAYS` | 180 | 30 to 730 | How long the contact-attempt log is kept. |

**`NegotiationSetting`**

| Key | Default | Range | Meaning |
|---|---|---|---|
| `NEGOTIATION_MAX_ROUNDS` | 5 | 2 to 10 | Prices submitted in one negotiation, offers and counter offers together (decision D8, US-017, US-076). |
| `NEGOTIATION_INACTIVITY_HOURS` | 48 | 6 to 168 | Hours without activity before a negotiation expires (US-017, US-080). |
| `NEGOTIATION_WARNING_BEFORE_HOURS` | 24 | 1 to 72 | The expiry warning is sent this long before expiry. Must be lower than `NEGOTIATION_INACTIVITY_HOURS` (cross-field rule). |
| `NEGOTIATION_MAX_LIFETIME_DAYS` | 14 | 2 to 60 | Absolute limit, however much activity there is (decision D8). |
| `PRICE_LOCK_HOURS` | 24 | 1 to 72 | How long an accepted price stays valid (US-018, US-076). |
| `NEGOTIATION_LOW_OFFER_PERCENT` | 50 | 10 to 90 | An offer below this percent of the listed price needs a confirmation (`WARNING_LOW_OFFER`). |
| `NEGOTIATION_REOFFER_COOLDOWN_HOURS` | 24 | 0 to 168 | After a seller rejects, the same buyer waits this long before a new offer on the same listing. Expiry has no cooldown (US-080). |
| `NEGOTIATION_OPEN_PER_BUYER_MAX` | 20 | 1 to 100 | Open negotiations one buyer can hold at once (mass negotiation guard, HLD 06). |
| `OFFERS_PER_MIN` | 20 | 5 to 120 | Offer, counter and respond calls per user per minute. |
| `BUY_NOW_RESERVATION_MINUTES` | 15 | 5 to 60 | How long Buy Now holds the item for the buyer (US-068). |
| `BUY_NOW_PER_HOUR` | 10 | 1 to 60 | Buy Now reservations one buyer can start per hour (hoarding guard, Part M). |

## 1.7 Data Model Overview

```mermaid
erDiagram
    USERS ||--o{ CHAT_THREADS : "buyer or seller"
    LISTINGS ||--o{ CHAT_THREADS : about
    CHAT_THREADS ||--o{ CHAT_MESSAGES : contains
    CHAT_THREADS ||--o{ CALL_SESSIONS : "calls in"
    CALL_SESSIONS ||--o{ CALL_EVENTS : logs
    CHAT_THREADS ||--o| NEGOTIATIONS : "price talk in"
    LISTINGS ||--o{ NEGOTIATIONS : about
    NEGOTIATIONS ||--o{ OFFERS : holds
    NEGOTIATIONS ||--o{ NEGOTIATION_STATUS_HISTORY : records
    NEGOTIATIONS ||--o| PRICE_AGREEMENTS : "locks price"
    LISTINGS ||--o{ PRICE_AGREEMENTS : reserves
    USERS ||--o{ USER_BLOCKS : blocks
    USERS ||--o{ COMMUNICATION_REPORTS : files
    USERS ||--o{ DEVICE_TOKENS : registers
    USERS ||--o{ CONTACT_ATTEMPTS : makes
    CHAT_THREADS {
        uuid id PK
        uuid listing_id FK
        uuid buyer_id FK
        uuid seller_id FK
        bigint last_seq
        timestamptz closed_at
        timestamptz purge_after
        boolean legal_hold
    }
    PRICE_AGREEMENTS {
        uuid id PK
        uuid listing_id FK
        uuid buyer_id FK
        varchar source
        numeric agreed_price
        varchar status
        timestamptz valid_until
    }
```

**Migrations** (provisional numbers; `main` is at V31, so each story takes the next free number when it is built, as Sprint 2 and 3 did):

| Provisional | Part | Content |
|---|---|---|
| `V32__device_tokens.sql` | B | `device_tokens` |
| `V33__user_blocks_and_reports.sql` | C | `user_blocks`, `communication_reports` |
| `V33__contact_attempts.sql` (built, US-069) | D | `contact_attempts` and the four contact `CommunicationSetting` seeds |
| `V34__chat.sql` (built, US-013) | E | `chat_threads`, `chat_messages` and the seven chat `CommunicationSetting` seeds; `MediaPurpose.CHAT_IMAGE` is a code change, the column has no CHECK. `communication_access_log` stays with Part H. |
| `V35__realtime_settings.sql` (built, US-130) | A | The nine `REALTIME_*` `CommunicationSetting` seeds; no table (state is in Redis) |
| `V43__call_sessions.sql` (planned; the number was `V36` and is the next free one when the call story starts) | F, G | `call_sessions` and `call_events` (no consent or transcript columns, no `call_transcript_segments`: deferred, D24), the `CALL_*` setting seeds |
| `V37__negotiation_and_price_agreements.sql` | I, J, K, L | `negotiations`, `offers`, `negotiation_status_history`, `price_agreements`, `NegotiationSetting` seeds |
| `V38__buy_now.sql` | M | `listings.buy_now_enabled`, `BUY_NOW_RESERVATION_MINUTES` seed |

## 1.8 External Integrations and Integration Patterns

| Integration | Purpose | Port and adapters | Failure handling |
|---|---|---|---|
| **In-app call media provider: LiveKit** (chosen 2026-11-22, closes O1; decision D4) | App-to-app voice and video media between the two phones over the internet; no phone network, no telephony or SIP bridging | `RtcProviderPort` (credentials, end call, list participants); `LiveKitRtcAdapter` (token signed by the backend, three HTTPS calls) and `MockRtcAdapter` (dev, CI); selected by `valuex.rtc.provider` | Credentials are made per user and per call. If the provider is down the media layer fails on the device and the app reports `ERROR_CALL_FAILED`; the server ends the call through the watchdog (`JOIN_FAILED`). Details: F.5 and the US-014 and US-015 plan. |
| ~~On-device speech-to-text~~ | **Deferred (D24):** not built in the MVP. | | The design is kept in G.5, G.7 and G.11 for the later story. |
| **Provider notifications (webhooks)** | LiveKit sends participant joined and left events | `POST /api/v1/webhooks/rtc`, public path; LiveKit signs the request with a JWT whose `sha256` claim is the hash of the body; idempotent by event id | Invalid signature returns 401 and is counted. LiveKit gives no delivery guarantee, so a missing webhook is covered by client acknowledgements and the watchdog. |
| **Firebase Cloud Messaging** | Push delivery | `PushPort`; `FcmPushAdapter` (Firebase Admin SDK), `NoopPushAdapter` | Transient errors retry three times (1 s, 4 s, 15 s); an invalid or unregistered token is revoked; the in-app notification and the WebSocket already carry the event, so a push failure loses no data. |
| **Object storage** | Chat images only (existing media API) | Existing `ObjectStoragePort` | Signed links only; see E.4 and H.5. No call audio or video is ever stored. |
| **Redis** | Pub/sub fan-out, presence, tickets, rate limits | `RedisRealtimeBus`, `PresenceService`, `RedisCacheService` | If Redis is down, realtime degrades to the local instance and polling; rate limits fail open (as in search); writes are unaffected. |

**Retry and circuit-breaker pattern.** Provider clients are built programmatically (the `AiGatewayConfig` style): a `TimeLimiter`, a `CircuitBreaker` (opens at 50 percent failures over 20 calls, half-open after 30 s) and a bounded `Retry` for idempotent calls only. Every outbound call has a metric `integration.calls{provider,outcome}` and never logs message text, tokens or credentials.

## 1.9 How this document maps to the LLD generator outline

The repository's LLDs are organised as one self-contained part per story. The generic outline of the LLD generator skill maps to it as follows.

| LLD generator section | Where it is in this document |
|---|---|
| 1 Overview | Header, story map, section 1 |
| 2 Database Design (ERD, tables, indexes, migrations) | 1.7 and each part's "Data Model" |
| 3 Backend API Design (endpoints, schemas, errors) | Each part's "API Contract" and "Validation Rules & Error Codes"; consolidated error list in 8.2 |
| 4 Backend Component Design (controllers, services, repositories, DTOs, security) | 1.3 and each part's "Backend Design" |
| 5 Mobile App Design (Flutter) | Each part's "Mobile Design"; shared structure in 8.4 |
| 6 Web App Design (React) | Not applicable in Sprint 4 (section 8.5) |
| 7 AI Services Design (Python) | Not applicable in Sprint 4 (section 8.5) |
| 8 Integration Flows (sequence diagrams, external integrations) | Each part's "Sequence Diagram" and 1.8 |
| 9 Non-Functional Requirements | Each part's "Security & NFR Notes" and section 8.1 |
| 10 Testing Strategy | Each part's "Testing Strategy" and section 8.6 |

---

# Part A - US-130: Realtime Gateway (new)

**Story Points:** 5 (proposed) | **Repos:** valuex-backend, valuex-mobile, infra
**Dependency:** S0-001 (backend skeleton), US-107 (access token refresh)
**Why this story exists:** US-013 needs messages to arrive in under one second (PRD non-functional requirement), US-014 and US-015 need a call to ring, and US-017, US-018 and US-076 want live state changes. HLD 02 and HLD 07 name `/ws/chat`, `/ws/notifications` and `/ws/video`, but the repository has no WebSocket dependency, endpoint, ticket or presence code. This story builds the one shared channel so the stories above do not each invent their own.

## A.1 Story Overview

**As a** signed-in user **I want** new messages, offers and incoming calls to reach me immediately **so that** a conversation feels live.

### A.1.1 Edge Cases Covered

| Edge case | Handling |
|---|---|
| Phone loses network or switches Wi-Fi to mobile data | Client reconnects with backoff; after reconnect it re-reads missed data over REST using sequence cursors (A.7). No event is required for correctness. |
| App in the background or killed | The socket is closed after 30 s in the background; push (Part B) covers delivery; opening the app reconnects and re-syncs. |
| Access token expires while connected (1 hour) | The server closes with 4401 shortly before expiry; the app refreshes the token (US-107) and reconnects with a new ticket. |
| Same account on two phones | Both receive events (up to `max-sessions-per-user`); a fourth session closes the oldest with 4409. |
| Account is suspended or banned | `UserStateChangedEvent` closes all of the user's sessions with 4403; a new ticket is refused. |
| Backend instance restarts during a deploy | Sessions close with 1001; clients reconnect to another instance; Redis fan-out means no sticky session is needed. |
| Slow or stalled client | Send buffer limit; the session is closed with 4408 so one device cannot hold server memory. |
| Redis unavailable | Events reach only sessions on the same instance; the app polls (A.7); REST writes are unaffected. |
| Replayed or stolen ticket | Single use, 30 s lifetime, bound to the user; consumed with an atomic get-and-delete. |

## A.2 Scope

**In scope:** the WebSocket endpoint, ticket issue and validation, the event envelope and type list, Redis fan-out, presence, close codes, limits, metrics, the mobile `RealtimeClient`, ingress configuration notes.
**Out of scope:** the content of chat, call and negotiation events (Parts E to L define them), a web client, push (Part B), message persistence (Part E).

## A.3 Data Model

No PostgreSQL table. Redis keys (all with a TTL):

| Key | Value | TTL | Purpose |
|---|---|---|---|
| `rt:ticket:{sha256(ticket)}` | JSON `{userId, tokenExp}` | 30 s | Single-use WebSocket ticket (consumed with `GETDEL`). |
| `rt:presence:{userId}` | sorted set, member `sessionId`, score = expiry epoch seconds | 120 s, refreshed | Foreground sessions heard from in the last 90 s. |
| `rt:u:{userId}` | pub/sub channel | none | Per-user fan-out between instances. |

`PresenceService.isOnline(userId)` removes expired members and returns `true` when at least one foreground session remains. A background session is not "online": push is the better route to a backgrounded app (A.5, B.5).

## A.4 API Contract

### A.4.1 Ticket

```http
POST /api/v1/realtime/tickets          -- authenticated; 200
```
```json
{ "success": true,
  "data": { "ticket": "q3...opaque, 43 chars", "expiresInSeconds": 30,
            "url": "wss://api.example.com/ws/v1", "pingIntervalSeconds": 25 } }
```
Errors: `ERROR_REALTIME_UNAVAILABLE` (503, `valuex.realtime.enabled=false`), the standard 401 for an invalid access token, `ERROR_ACCOUNT_NOT_ACTIVE` (403).

### A.4.2 Connection

```text
GET wss://host/ws/v1?ticket=<ticket>
```
The query string carries only the one-time ticket, never the access token (query strings reach access logs). The handshake is refused with HTTP 401 when the ticket is missing, unknown or used, and with 403 when the account is not `ACTIVE` or the `Origin` header is present and not in `valuex.realtime.allowed-origins`.

### A.4.3 Event types, server to client

| Type | `data` | Sent by |
|---|---|---|
| `chat.message.created` | the message exactly as the REST `MessageResponse` (E.4), at most about 3 KB | E |
| `chat.message.delivered` | `{threadId, upToSeq}` | E |
| `chat.read` | `{threadId, upToSeq}` | E |
| `chat.typing` | `{threadId, userId, typing}` | E |
| `chat.thread.updated` | `{threadId, canSend, readOnlyReason, lastSeq}` | E, C |
| `badge.updated` | `{chatsUnread, offersAwaiting}` | E, J |
| `notification.created` | `{notificationId, eventType}` | existing notifications |
| `negotiation.updated` | `{negotiationId, listingId, state, awaiting, round, expiresAt, agreedPrice}` | I, J, L |
| `agreement.updated` | `{agreementId, listingId, status, validUntil}` | I, K, L, M |
| `call.incoming` | `{callId, type, callerName, listing{id,title}, ringingExpiresAt}` | F, G |
| `call.updated` | `{callId, state, endReason}` | F, G |
| `error` | `{code}` | gateway |

### A.4.4 Client to server

| Type | `data` | Effect |
|---|---|---|
| `ping` | none | Server answers `pong`, refreshes presence. |
| `app.state` | `{foreground}` | Marks the session foreground or background for presence. |
| `chat.typing` | `{threadId, typing}` | Relayed to the other participant; never stored. |
| `chat.delivered` | `{threadId, upToSeq}` | Same service call as `POST /chats/{id}/delivered`. |
| `chat.read` | `{threadId, upToSeq}` | Same as `POST /chats/{id}/read`. |
| `call.heartbeat` | `{callId}` | Same as `POST /calls/{id}/heartbeat`. |

Unknown types are ignored and counted; frames above `max-inbound-message-bytes` close the session.

### A.4.5 Close codes

| Code | Name | Client action |
|---|---|---|
| 1001 | Going away (deploy) | Reconnect with backoff. |
| 4401 | Token expired or invalid | Refresh token, new ticket, reconnect. |
| 4403 | Account not active | Stop reconnecting; show the account state screen. |
| 4408 | Slow consumer | Reconnect and re-sync. |
| 4409 | Session replaced (too many sessions) | Reconnect only on user action. |
| 4413 | Frame too large | Log; reconnect. |
| 4429 | Inbound rate exceeded (more than 20 frames per second) | Back off 30 s. |

## A.5 Backend Design

- **Config.** `spring-boot-starter-websocket` is added to `pom.xml`. `WebSocketConfig` registers `RealtimeWebSocketHandler` on `/ws/v1` with `RealtimeHandshakeInterceptor`. `SecurityConfig` permits `/ws/v1` at the filter level (the ticket is the credential) and keeps everything else as it is.
- **`RealtimeTicketService`.** `issue(userId, tokenExp)` creates 32 random bytes (base64url), stores `sha256` of it with a 30 s TTL, returns the ticket. `consume(ticket)` does `GETDEL` and returns the user or empty. The ticket endpoint is rate limited to 30 calls per minute per user (`RATE_LIMIT_EXCEEDED`).
- **`RealtimeHandshakeInterceptor`.** Checks `Origin`, consumes the ticket, loads the account state through `ParticipantDirectoryPort` (must be `ACTIVE`), and stores `userId` and `sessionDeadline` (the access token's `exp`) in the session attributes.
- **`LocalSessionRegistry`.** `ConcurrentHashMap<UUID, Set<Session>>`; each session is wrapped in `ConcurrentWebSocketSessionDecorator(session, sendTimeLimit, bufferLimit)`. A scheduled sweep closes sessions past `sessionDeadline` with 4401 and idle sessions past `idle-timeout`.
- **`RealtimePublisher.publishToUser(userId, type, data)`.** Builds the envelope and `PUBLISH rt:u:{userId}`. It is called only from `AFTER_COMMIT` listeners (never inside a transaction), so a rolled-back write never produces an event. `RedisRealtimeBus` subscribes with a pattern (`rt:u:*`) on every instance and hands each message to `LocalSessionRegistry.deliver(userId, json)`. If Redis publish fails, the publisher falls back to local delivery and counts `realtime.publish.failures`.
- **`PresenceService`.** `touch(userId, sessionId, foreground)` on connect, ping and `app.state`; `remove` on close; `isOnline(userId)` as in A.3. Part B (push policy) and Part F (call reachability) read it.
- **Account state.** A listener on `UserStateChangedEvent` closes all sessions of the user when the new state is not `ACTIVE` (through the bus, so it reaches every instance).
- **Inbound handling.** `RealtimeWebSocketHandler` parses JSON frames, applies a token bucket of 20 frames per second per session, and forwards typed frames to `ChatService`, `CallService` and `PresenceService`. A handler failure is logged with the type only and answered with an `error` event; it never closes the session except for protocol violations.
- **Metrics.** `realtime.sessions.active` (gauge), `realtime.events.sent.total{type}`, `realtime.events.received.total{type}`, `realtime.send.failures{reason}`, `realtime.connect.total{outcome}`, `realtime.publish.failures`.
- **Infra.** The ingress or load balancer must allow WebSocket upgrade and an idle timeout of at least 75 s (the ping interval is 25 s). No sticky sessions are needed. `docker-compose.yml` needs no change (Redis already runs); the infra repository documents the ingress annotation and the `wss` TLS rule (HLD 06: TLS 1.3 everywhere).

## A.6 Sequence Diagram

```mermaid
sequenceDiagram
    participant App as Flutter app
    participant API as REST API
    participant R as Redis
    participant GW as Realtime Gateway (instance 1)
    participant GW2 as Realtime Gateway (instance 2)
    participant Svc as ChatService (instance 2)

    App->>API: POST /realtime/tickets (Bearer access token)
    API->>R: SET rt:ticket:{hash} TTL 30s
    API-->>App: ticket
    App->>GW: GET /ws/v1?ticket=...
    GW->>R: GETDEL rt:ticket:{hash}
    GW-->>App: 101 Switching Protocols
    App->>GW: app.state {foreground:true}
    GW->>R: ZADD rt:presence:{user}
    Note over Svc: another user sends a message
    Svc->>Svc: commit to PostgreSQL
    Svc->>R: PUBLISH rt:u:{user} chat.message.created
    R-->>GW: message (pattern subscription)
    GW-->>App: chat.message.created
    App->>GW: chat.delivered {threadId, upToSeq}
```

## A.7 Mobile Design (valuex-mobile)

- **`core/realtime/realtime_client.dart`** (new): an interface `RealtimeClient` with `Stream<RealtimeEvent> events`, `connect()`, `disconnect()`, `send(type, data)` and `ConnectionState state`; implementation `WebSocketRealtimeClient` over `web_socket_channel` (the version is pinned when the story is built). A Riverpod provider owns it for the signed-in session, so a sign-out disconnects it.
- **Connect flow.** `POST /realtime/tickets`, open the socket, send `app.state {foreground:true}`, then ping every `pingIntervalSeconds`. Backoff on failure: 1, 2, 4, 8, 16, 30 s with jitter, reset after a stable minute. 4403 stops reconnecting; 4401 refreshes the token first.
- **Lifecycle.** `WidgetsBindingObserver`: on pause send `app.state {foreground:false}` and close after 30 s; on resume reconnect and trigger a re-sync.
- **Re-sync after a gap.** On every (re)connect the chat list, the open thread (`afterSeq`), the offers lists and any active call are re-read once. Events are applied idempotently by `id` and by `seq`.
- **Fallback.** When the ticket call returns `ERROR_REALTIME_UNAVAILABLE` or the socket cannot be opened for 60 s, screens that need freshness poll every 15 s while visible (chat list, open thread, offers). This keeps the app usable and is covered by a widget test.
- **UI contract.** Features subscribe through typed providers (`chatEventsProvider`, `negotiationEventsProvider`, `callEventsProvider`) that filter the stream; widgets never read the raw socket.
- **Strings and accessibility.** A thin "Reconnecting..." banner (`realtimeReconnecting`) is shown only while a chat thread is open and the socket is down, with a live-region role; English and Hindi in the ARB files.

## A.8 Validation Rules & Error Codes

| Rule | Code | HTTP or close |
|---|---|---|
| Realtime switched off | `ERROR_REALTIME_UNAVAILABLE` | 503 |
| Account not active at ticket or handshake | `ERROR_ACCOUNT_NOT_ACTIVE` | 403, close 4403 |
| Ticket missing, unknown or already used | the standard 401 | 401 |
| Too many sessions for the user | none | close 4409 on the oldest |

## A.9 Security & NFR Notes

- The credential is a single-use, 30 s ticket; the access token never appears in a URL. The ticket is hashed in Redis. Origin is checked when present. Frames are size limited and rate limited per session.
- Authorisation is by `userId` of the session: a user receives only events published to `rt:u:{ownId}`. There is no subscribe-by-id message, so one user cannot listen to another's channel.
- Logs contain the event type, the session id and the user id, never the payload.
- Targets (PRD: under 1 s): server time from commit to socket write under 200 ms at p95 and under 500 ms at p99 on one instance; 10,000 concurrent sessions per instance on a 2 vCPU, 4 GB node (to be verified by the load test in A.10).
- Horizontal scaling: instances are stateless apart from their local sessions; Redis pub/sub carries the fan-out. If the pub/sub channel becomes a bottleneck, Redis Streams or a per-shard channel is the next step (not needed for the MVP).

## A.10 Testing Strategy

- **Unit:** ticket issue and single-use consume, expiry; presence math; envelope serialisation; the token bucket; origin check.
- **Integration (Testcontainers Redis, embedded server):** connect with a ticket, receive a published event, ticket reuse is refused, token expiry closes with 4401, suspension closes with 4403, a fourth session closes the first with 4409, a slow consumer closes with 4408, an event published on one "instance" (a second `RedisRealtimeBus`) reaches a session on the other.
- **Mobile:** `RealtimeClient` against a fake socket: backoff sequence, resume re-sync, idempotent event application, polling fallback, 4403 stops reconnecting.
- **Load:** a script opens 10,000 sessions and measures publish-to-receive latency (run once per release, not in CI).

## A.11 As built (2026-11-17)

Built with the chat wiring (US-130 plan, AC10). Where the build differs from A.1 to A.10:

| # | Design | As built | Why |
|---|---|---|---|
| 1 | Numbers in `ValuexProperties` (1.5). | Only `valuex.realtime.enabled` and `allowed-origins` are properties. The nine tunable numbers are `CommunicationSetting` keys seeded by `V35__realtime_settings.sql` (`REALTIME_MAX_SESSIONS_PER_USER`, `REALTIME_PING_INTERVAL_SECONDS`, `REALTIME_IDLE_TIMEOUT_SECONDS`, `REALTIME_TICKET_TTL_SECONDS`, `REALTIME_MAX_INBOUND_BYTES`, `REALTIME_SEND_BUFFER_BYTES`, `REALTIME_SEND_TIME_LIMIT_SECONDS`, `REALTIME_INBOUND_FRAMES_PER_SECOND`, `REALTIME_TICKET_REQUESTS_PER_MINUTE`), each with a range. `RealtimeLimits` reads them at every use, so a change applies to new sessions without a restart; if the idle timeout is not longer than the ping interval both fall back to their defaults and a warning is logged. The Admin screen is US-116: until then values change in `platform_settings`. | Decision G3, G12 of the plan. |
| 2 | Close all sessions of a user "through the bus". | The control message `session.close` with `data.code` on the user's own channel `rt:u:{userId}`; `RedisRealtimeBus` turns it into `closeAll` on every instance. An app cannot send it (inbound frames go only to registered handlers). No fourth Redis key. | A.3 lists three keys. |
| 3 | `GETDEL`, presence, pub/sub in `RedisCacheService`. | `StringRedisTemplate` and `RedisMessageListenerContainer` inside `com.valuex.realtime`; `RedisCacheService` unchanged except for its rate limit, reused by the ticket endpoint. | G4. |
| 4 | Inbound frames go to `ChatService`, `CallService`, `PresenceService`. | `InboundFrameHandler` registry (one bean per frame type). Registered now: `chat.delivered`, `chat.read` (the same `ChatMessageService` calls as REST) and `chat.typing`. `call.heartbeat` stays unregistered (counted as unknown) until US-014. A failing handler answers `error {code: ERROR_FRAME_FAILED}`; a frame that is not a JSON object with a type answers `ERROR_INVALID_FRAME`. | G2, G11. |
| 5 | `chat.message.created` carries the message exactly as REST. | `data = {threadId, message}` (the REST message shape needs the thread to be routed), built per viewer, so the sender's other devices get `fromMe = true`. A message over about 3 KB is not pushed; a `chat.thread.updated` hint is sent and the app re-reads with `afterSeq`. | The REST message has no thread id; LLD A.4.3 size limit. |
| 6 | `chat.message.delivered` and `chat.read` after `markDelivered` and `markRead`. | `ChatMessageService` publishes `ChatCursorMovedEvent` only when a cursor moved (a read that also moved the delivered cursor sends only `chat.read`); `ChatRealtimeListener` sends it to the other person after commit. | A.4.3. |
| 7 | `chat.thread.updated` after a block (E.11 row 5 said nothing listens to the block events). | The same listener turns `UserBlockedEvent`, `UserUnblockedEvent` and an Admin removal or rejection of the listing (`ListingStatusChangedEvent`) into `chat.thread.updated {threadId, canSend, readOnlyReason, lastSeq}` for both people, with the reason from `ChatAccessPolicy`. A change of account state does not send it (the next read shows it). `canSend` is still computed live; the event is only a hint. | AC10. |
| 8 | Test: slow consumer closed with 4408 in the integration test. | Unit-tested in `LocalSessionRegistryTest` (a `SessionLimitExceededException` closes with 4408). The other close codes (4401, 4403, 4409, 4413, 4429) and every handshake refusal are in `RealtimeIntegrationTest` with real PostgreSQL and Redis. | A real slow consumer cannot be produced reliably in a test. |
| 9 | Tomcat default frame limit. | `org.apache.tomcat.websocket.textBufferSize` is raised to 65536 so the Admin limit (up to 65536) decides with 4413; a frame above 65536 is closed by Tomcat with 1009 and the app reconnects. | The Admin limit must be able to exceed 8192. |
| 10 | `Origin` check by `allowed-origins`. | Checked by the handshake interceptor; a browser origin must also be in `valuex.cors.allowed-origins`, because the Spring Security CORS filter sees the upgrade request first and answers 403 for an origin it does not know. The mobile app sends no Origin. | Observed in the integration test. |
| 11 | Mobile: typed providers, polling helper. | `core/realtime/`: `RealtimeClient`, `WebSocketRealtimeClient` over `web_socket_channel`, a ticket repository, `realtimeClientProvider`, `realtimeConnectionProvider` (watched by `ValueXApp`; opens while the account is active, mirrors status and re-sync moments, forwards app lifecycle), `chatEventsProvider`, `negotiationEventsProvider`, `callEventsProvider`, `realtimeResyncProvider`. `chatPollIntervalProvider` is 15 seconds while the socket is not connected and null while it is; the chat list, thread and unread count re-read after every reconnect and when the app returns. No separate polling helper was needed. | A.7, G2. |
| 12 | "Reconnecting..." banner shown while a chat thread is open. | `RealtimeReconnectingBanner` in `ChatThreadScreen`, shown for `reconnecting` and `degraded`, with a static icon (no spinner) and a live-region label; English and Hindi. | A.7. |
| 13 | 4403 shows the account state screen. | The client stops, and the app reads the account state again (`SessionController.refreshStatus`), so the router shows the account screen. 4409 stops until the user returns to the app. | A.4.5. |
| 14 | Typing. | Sent at most once a second while the composer has text, stopped after 3 seconds of no typing, when the field empties and when the screen closes; shown for 4 seconds as "{name} is typing…" and hidden when the person's message arrives or the thread becomes read-only. Never stored or logged. | E.7. |

Load test (A.10): not run in this build; the script and the target stay as designed.

---

# Part B - US-131: Push Notification Channel (new)

**Story Points:** 5 (proposed) | **Repos:** valuex-backend, valuex-mobile, infra
**Dependency:** US-077 (notification dispatcher)
**Why this story exists:** US-013 says the seller "receives notification", US-017 and US-076 say the other party is notified of every offer, and US-014 and US-015 must ring a person whose app is closed. `NotificationChannelType` has `IN_APP`, `SMS` and `EMAIL` only (its own comment says push does not exist), Sprint 3 deferred push for saved-search alerts, and HLD 05 names Firebase Cloud Messaging. Without this story a message would sit unseen until the app is opened.

## B.1 Story Overview

**As a** user **I want** a notification on my phone when someone messages me, makes or answers an offer, or calls me **so that** I can respond without keeping the app open.

### B.1.1 Edge Cases Covered

| Edge case | Handling |
|---|---|
| User is looking at the app | No push when `PresenceService.isOnline` is true (the WebSocket already delivered it), except incoming calls, which always push. |
| Device token is stale or the app was uninstalled | FCM answers `UNREGISTERED` or `INVALID_ARGUMENT`; the token is revoked and the next dispatch skips it. |
| User signs out | The device's tokens are revoked at logout, so a signed-out phone never receives another user's messages. |
| Same user on two phones | Every active token gets the push; a read on one phone reaches the other through the WebSocket. |
| User denied notification permission | The token is still registered with `permission_granted=false`; no push is sent; the in-app notification still exists. |
| FCM is down | Three retries, then the failure is counted; the in-app notification and WebSocket are unaffected. |
| Lock-screen privacy | The push never contains message text, an offer amount or a phone number (decision D18). |
| Language | The device's locale is stored at registration; push copy is sent in English or Hindi. |

## B.2 Scope

**In scope:** `NotificationChannelType.PUSH`, `device_tokens`, register and unregister endpoints, `PushPort` with FCM and no-op adapters, the push policy per event type, token cleanup, mobile Firebase setup, permission timing, deep links, Android channels, iOS APNs configuration.
**Out of scope:** per-category user preferences (US-087, Sprint 12; the dispatcher already has `NotificationPreferences.shouldSend`), WhatsApp (US-086), marketing push, a native incoming-call screen with CallKit or ConnectionService (decision D15, post-MVP), web push.

## B.3 Data Model

Migration `V32__device_tokens.sql` (provisional number):

```sql
CREATE TABLE device_tokens (
    id                 UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id            UUID         NOT NULL REFERENCES users (id),
    device_id          VARCHAR(100) NOT NULL,           -- the install id the app keeps in secure storage
    platform           VARCHAR(10)  NOT NULL,           -- ANDROID | IOS
    fcm_token          VARCHAR(512) NOT NULL,
    locale             VARCHAR(10)  NOT NULL DEFAULT 'en',
    app_version        VARCHAR(30),
    permission_granted BOOLEAN      NOT NULL DEFAULT TRUE,
    created_at         TIMESTAMPTZ  NOT NULL DEFAULT now(),
    last_seen_at       TIMESTAMPTZ  NOT NULL DEFAULT now(),
    revoked_at         TIMESTAMPTZ,
    CONSTRAINT chk_device_tokens_platform CHECK (platform IN ('ANDROID', 'IOS')),
    CONSTRAINT uq_device_tokens_token UNIQUE (fcm_token)
);
CREATE INDEX idx_device_tokens_user_active ON device_tokens (user_id) WHERE revoked_at IS NULL;
CREATE INDEX idx_device_tokens_cleanup ON device_tokens (last_seen_at) WHERE revoked_at IS NULL;
```

`user_sessions` has no device column (V7 dropped it), so the app sends its own install id. A token that moves to another account (shared phone) is re-assigned by the upsert on `fcm_token`.

## B.4 API Contract

```http
PUT    /api/v1/devices/push-token      -- register or refresh; 204
DELETE /api/v1/devices/push-token      -- body {deviceId}; 204, idempotent
```
```json
{ "deviceId": "7c9e...", "platform": "ANDROID", "token": "fcm...", "locale": "hi",
  "appVersion": "0.4.0", "permissionGranted": true }
```
Both calls are authenticated and rate limited (30 per hour per user). `PUT` upserts by `fcm_token`, sets `user_id` to the caller, clears `revoked_at`, and revokes older tokens of the same user and `deviceId`.

**Push payload** (FCM `notification` block plus `data`):

```json
{ "notification": { "title": "New message from Asha", "body": "Open JustQlic to read it" },
  "data": { "eventType": "CHAT_MESSAGE", "deepLink": "/chats/8b3f...", "eventId": "b9c0...", "channel": "chat" },
  "android": { "priority": "HIGH", "notification": { "channelId": "chat" } },
  "apns": { "headers": { "apns-priority": "10" } } }
```

## B.5 Backend Design

- **`NotificationChannelType.PUSH`** is added (and its comment updated). `NotificationDispatcher` already stores one in-app row and fans out to channels; it now also calls `PushChannelSender` when the request's channel set contains `PUSH`.
- **`PushChannelSender.send(userId, notification)`:** applies `PushPolicy` (below), loads active tokens of the user, builds the payload from `PushCopy` in the token's locale, calls `PushPort.send` per token, and handles results: success counts `push.sent{eventType}`; `UNREGISTERED` and `INVALID_ARGUMENT` set `revoked_at`; transient errors retry through the Resilience4j policy of 1.8; a final failure counts `push.failed{reason}` and is logged without the token.
- **`PushPolicy`** (one table in code, so changing it is a one-line change):

| Event type | Channel set | Android channel | Priority | Skipped when user is online (foreground) |
|---|---|---|---|---|
| `CHAT_MESSAGE` | `IN_APP`, `PUSH` | `chat` | normal | yes |
| `OFFER_RECEIVED`, `OFFER_COUNTERED`, `OFFER_ACCEPTED`, `OFFER_REJECTED`, `OFFER_SUPERSEDED` | `IN_APP`, `PUSH` | `offers` | normal | yes |
| `NEGOTIATION_EXPIRING`, `NEGOTIATION_EXPIRED`, `AGREEMENT_EXPIRING`, `AGREEMENT_EXPIRED` | `IN_APP`, `PUSH` | `offers` | normal | yes |
| `CALL_INCOMING`, `VIDEO_CALL_REQUEST` | `PUSH` only (no inbox row; the call screen is the record) | `calls` | high | no (always sent) |
| `CALL_MISSED` | `IN_APP`, `PUSH` | `calls` | normal | yes |

- **Token lifecycle.** `DeviceTokenService.register/unregister`; the existing logout and account-close services call `revokeForDevice` and `revokeForUser`. `PushTokenCleanupJob` (daily) deletes rows revoked for more than 30 days or not seen for 60 days.
- **`PushPort`** has `FcmPushAdapter` (Firebase Admin SDK, credentials from the secret manager, one `FirebaseMessaging` bean) and `NoopPushAdapter` (logs the count only, used in dev and CI, selected by `valuex.push.provider`).
- **Dedupe.** The existing `dedupeKey` of the notification covers the in-app row; the push carries `eventId` = the notification id (or a generated id for calls) so the app can drop a push it already got over the socket.
- **Metrics.** `push.sent`, `push.failed`, `push.tokens.revoked`, `push.skipped{reason=online|no_token|permission}`.

## B.6 Sequence Diagram

```mermaid
sequenceDiagram
    participant Chat as ChatService
    participant N as NotificationDispatcher
    participant P as PushChannelSender
    participant Pr as PresenceService
    participant F as FCM
    participant App as Recipient phone

    Chat->>N: dispatch CHAT_MESSAGE (after commit)
    N->>N: store in-app notification (coalesced)
    N->>P: send(user, notification)
    P->>Pr: isOnline(user)?
    alt online in foreground
        P-->>N: skipped (WebSocket delivered it)
    else offline or background
        P->>F: send to each active token
        F-->>App: push (title only, no text)
    end
```

## B.7 Mobile Design (valuex-mobile)

- **Packages:** `firebase_core` and `firebase_messaging` (versions pinned during the story), a small `PushService` in `core/push/`. Firebase configuration files (`google-services.json`, `GoogleService-Info.plist`) are per environment and are not committed (listed in `.gitignore`); the infra story documents how CI injects them.
- **Permission timing.** The notification permission (Android 13 `POST_NOTIFICATIONS`, iOS) is requested the first time the user starts a chat, makes an offer or receives an offer, with a short explanation sheet before the system prompt, never at launch. A "no" is remembered; Profile > Notifications offers a shortcut to the system settings.
- **Token registration.** After sign-in and on every `onTokenRefresh`, `PUT /devices/push-token` with the install id (the existing secure-storage device id), platform, locale and app version. On sign-out, `DELETE` before the session is cleared.
- **Android channels:** `chat` (default importance), `offers` (default), `calls` (high importance with sound), `general`. Names are localised ARB strings.
- **Foreground behaviour.** A push that arrives while the app is open is ignored when its `eventId` was already received over the socket; otherwise a standard in-app banner is shown. A tap on a background notification routes through `notificationTargetFor(deepLink)` (the existing mapping gains `/chats/{id}`, `/offers/{id}`, `/calls/{id}`).
- **Incoming call push.** The `calls` channel shows a heads-up notification (full-screen intent on Android where permitted) that opens the incoming-call screen; if the ringing window has passed, the screen says "Missed call" and offers Chat (decision D15).
- **iOS.** APNs key uploaded to Firebase by infra; `remote-notification` background mode; the capability is documented in the manual testing guide because it needs a real device.

## B.8 Validation Rules & Error Codes

| Rule | Code | HTTP |
|---|---|---|
| Unknown platform or empty token | `ERROR_INVALID_PUSH_TOKEN` | 422 |
| Rate limit on token calls | `RATE_LIMIT_EXCEEDED` (existing code) | 429 |

## B.9 Security & NFR Notes

- A token is a credential to the device: it is never logged, never returned by any API, and is revoked at sign-out. A token can belong to one user at a time.
- Push content is generic by design (decision D18); the app fetches the detail over the authenticated API after the tap.
- FCM service account JSON lives only in the secret manager; the Admin SDK has the `firebase.messaging` role only.
- Delivery is best effort and never required for correctness. Target: dispatch to FCM within 2 s of the event at p95.

## B.10 Testing Strategy

- **Unit:** `PushPolicy` table (every event type), `PushCopy` in both locales, token upsert and re-assignment, revoke on `UNREGISTERED`, retry then give up, online skip, calls never skipped.
- **Integration:** `DeviceTokenController` (200 and 204 paths, rate limit, other user's token re-assigned), logout revokes tokens, cleanup job.
- **Mobile:** `PushService` with a fake messaging plugin: permission sheet timing, registration on refresh, deregistration at sign-out, deep link routing, duplicate suppression by `eventId`.
- **Manual (real devices):** Android 13+ and one iOS device, app killed, backgrounded and foreground; Hindi device language; call heads-up.

## B.11 As built (2026-11-19)

Built as US-131 (plan `US-Implementation-Plans/US-131-Implementation-Plan.md`). Android is built and covered by tests; real delivery through Firebase needs the Firebase files and the service account key, so it is a manual check. iOS is built and left ready, not verified (no Apple Developer account yet). Where the build differs from B.1 to B.10:

| # | Design | As built | Why |
|---|---|---|---|
| 1 | Migration `V32` (provisional). | `V40__device_tokens.sql`: the table of B.3 plus an index on `revoked_at` for the cleanup, and the three settings `DEVICE_TOKEN_CALLS_PER_HOUR` (30, 5 to 300), `PUSH_TOKEN_REVOKED_RETENTION_DAYS` (30, 1 to 365) and `PUSH_TOKEN_STALE_DAYS` (60, 7 to 365) as `CommunicationSetting` keys, so they are Admin-managed. | V32 to V39 were taken; G11. |
| 2 | Retry through the Resilience4j policy of 1.8. | `PushChannelSender` tries three times with a 200 ms and a 500 ms pause; no new library. A last failure counts `push.failed{reason=transient}`. | The project has the circuit breaker only; G5. |
| 3 | `PushChannelSender` is called by the dispatcher inside its transaction. | `PushDispatcher` queues the push on a bounded pool (2 to 8 threads, 500 queued, bean `pushExecutor`) and, inside a transaction, only after it commits. A full queue drops the push and counts `push.failed{reason=queue_full}`. | FCM is a network call; G6. |
| 4 | The chat push goes through the dispatcher. | The dispatcher dedupes, which would send one push per coalescing window. `ChatMessageListener` calls `PushDispatcher` directly for every message with the collapse key `chat:{threadId}` and the message id as `eventId`; the coalesced in-app notification is unchanged and the two are independent (a failure of one does not stop the other). | G4. |
| 5 | Offer pushes later (US-017 and the rest were not built). | They are built, so `NegotiationNotificationListener` adds `PUSH` to its channels and the dispatcher pushes after commit with generic text (`PushCopy`, no price and no item title). The policy also holds `OFFER_WITHDRAWN` and `NEGOTIATION_CANCELLED` (real event types of US-017); `BUY_NOW_PRICE_CHANGED` has no row and is not pushed. Offer pushes have no collapse key. | The events exist; D18. |
| 6 | A push-only mode of the dispatcher (no inbox row) for calls. | Not built in US-131: nothing sends calls until US-014 and US-015 are built, which add it together with a high-priority flag and a time-to-live on `PushRequest`. The call rows stay in `PushPolicy` and `PushCopy`. | Avoids unused code. |
| 7 | `PresenceService` used by the sender. | `UserPresencePort` in `notification/application/port` with `PresenceAdapter` in `realtime`; the notification module does not import the realtime package. | Module boundary. |
| 8 | Logout and account close "call `revokeForDevice` and `revokeForUser`". | The app calls `DELETE /devices/push-token` before the session is cleared (it waits 3 seconds at most) and then deletes its Firebase token, so even an expired session stops receiving. `AccountStatePushListener` revokes all tokens when an account state changes to anything but ACTIVE, in its own transaction (`REQUIRES_NEW`: a plain `@Transactional` after commit would not be saved). The auth module's `LogoutService` is unchanged. | G10; found by the integration test. |
| 9 | Sender checks `NotificationPreferences`. | Done (always true until US-087); `PushTokenCleanupJob` runs daily at 03:30 and deletes through `DeviceTokenService.purgeExpired`. | |
| 10 | Mobile registers after sign-in and on `onTokenRefresh`. | Also on every app start while the account is active and when the language changes (the start refreshes `last_seen_at`, so a phone in daily use is never deleted as stale). `PushRegistration`, `pushLifecycleProvider` (watched by `ValueXApp`) and `PushTapHandler` (ignores a second tap on the same `eventId`) are in `core/push/`. | AC1, AC8. |
| 11 | "The existing secure-storage device id". | There was none; `installIdProvider` makes a random id once, kept in secure storage across sign-outs. | G7. |
| 12 | The explanation sheet at the first chat or offer. | `maybeAskForPushPermission` runs when a conversation screen is first opened (it covers the buyer who starts a chat and the seller who opens one). The answer is remembered; where push is not available nothing is shown. The Notifications page shows `PushOffBanner` with an "Open Settings" button while notifications are off, and registers again when the person returns. Offers do not ask on their own. | AC7. |
| 13 | Android channels from Dart. | Native Kotlin in `MainActivity` creates `chat`, `offers`, `general` and `calls` (high, ringtone) at every start; names come from `values` and `values-hi`. `POST_NOTIFICATIONS` and the default channel meta-data are in the manifest. A push that arrives while the app is open is not shown (Android shows none for a notification message in the foreground; iOS options are set to none). | G8, G9. |
| 14 | The Firebase files are not committed. | Both are in `.gitignore`. The Gradle `google-services` plugin is applied only when `android/app/google-services.json` exists, and `FirebasePushService.create` falls back to `NoopPushService` when Firebase does not start, so the app builds and runs without the files, with push off. | G14. |
| 15 | iOS: remote notifications. | `UIBackgroundModes` `remote-notification`, `Runner.entitlements` (`aps-environment`) wired into the three build configurations by hand in `project.pbxproj`, and the foreground options set to none. Not opened in Xcode: check the project and the signing on a Mac before the first iOS build. The APNs key upload is the one remaining step (`valuex-infra/docs/push.md`). | G13. |
| 16 | Token from `FirebaseMessaging`. | The classic `getToken` and `onTokenRefresh` are used with `ignore: deprecated_member_use`. The new `register()`/`onRegistered` pair of `firebase_messaging` 17 returns a Firebase installation id, and this build has not checked that the HTTP v1 `token` field accepts it. | Open: re-check when the package removes the old calls. |
| 17 | Mobile deep link `/chats/{id}`. | Added to `notificationTargetFor` (the in-app list uses it too); `/negotiations/{id}` already existed. | AC8. |

Metrics: `push.sent{eventType}`, `push.failed{reason}`, `push.skipped{reason=online|no_token|permission|preferences|no_policy}`, `push.tokens.revoked`. Not run: a real push through Firebase, an iOS build, a load test.

---

# Part C - US-132: Block and Report User (new)

**Story Points:** 3 (proposed) | **Repos:** valuex-backend, valuex-mobile
**Dependency:** US-003 (profile)
**Why this story exists:** US-013 lists "User blocks seller" as an edge case, US-069 has "Seller has blocked buyer" and the error `ERROR_BLOCKED`, and US-015 lets a user "report inappropriate behavior during call". No block or report feature exists in the stories, the sprint plan or the code. Sprint 4 needs the minimum: block, unblock, report, and a stored report queue that the Admin stories (US-057 in Sprint 10, US-055 in Sprint 8) will consume.

## C.1 Story Overview

**As a** user **I want** to block someone who bothers me and report abusive behaviour **so that** I feel safe using chat, calls and offers.

### C.1.1 Edge Cases Covered

| Edge case | Handling |
|---|---|
| Blocking while a chat is open | The thread becomes read-only for both people (`ERROR_BLOCKED` on send); history stays visible to both until retention ends. |
| Blocked user tries to contact again | Chat, call, video and offer all refuse with `ERROR_BLOCKED` ("You cannot contact this seller"); the message does not say who blocked whom. |
| Blocking someone with an accepted price or an order | Blocking does not cancel an active price agreement or an order; it only stops new contact. Support or the dispute process handles those. |
| Blocking oneself | `ERROR_INVALID_BLOCK` (400 as built; see C.10). |
| Blocking twice, unblocking twice | Idempotent. |
| Report of a message, call, thread or user | One open report per reporter and target; a second report is accepted without creating a duplicate row. The containing thread (and, for a call report, that call) is put on hold so the evidence is not deleted before an Admin reviews it. |
| Report during a call | The report marks the call as flagged and puts the call and its call log on hold, so retention does not delete evidence before review (G.8). |
| False or abusive reporting | Rate limit and a counter; Admin review is Sprint 10. |

## C.2 Scope

**In scope:** `user_blocks`, `communication_reports`, block, unblock, list-blocked and report endpoints, the `BlockService.isBlockedEitherWay` check used by Parts D to M, system auto-reports from Part E, the mobile menu actions and Blocked Users screen.
**Out of scope:** Admin review UI and actions (US-057, US-055), penalties (US-051), seller-side listing hiding from blocked buyers in search (not requested).

## C.3 Data Model

Migration `V33__user_blocks_and_reports.sql` (provisional number):

```sql
CREATE TABLE user_blocks (
    blocker_id UUID        NOT NULL REFERENCES users (id),
    blocked_id UUID        NOT NULL REFERENCES users (id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (blocker_id, blocked_id),
    CONSTRAINT chk_user_blocks_self CHECK (blocker_id <> blocked_id)
);
CREATE INDEX idx_user_blocks_blocked ON user_blocks (blocked_id);

CREATE TABLE communication_reports (
    id               UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    reporter_id      UUID         REFERENCES users (id),            -- null for a system report
    reported_user_id UUID         NOT NULL REFERENCES users (id),
    target_type      VARCHAR(10)  NOT NULL,                         -- USER | THREAD | MESSAGE | CALL
    target_id        UUID         NOT NULL,
    reason           VARCHAR(30)  NOT NULL,
    details          VARCHAR(500),
    source           VARCHAR(10)  NOT NULL DEFAULT 'USER',          -- USER | SYSTEM
    status           VARCHAR(15)  NOT NULL DEFAULT 'OPEN',          -- OPEN | REVIEWING | CLOSED
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT now(),
    reviewed_by      UUID,
    reviewed_at      TIMESTAMPTZ,
    CONSTRAINT chk_reports_target CHECK (target_type IN ('USER', 'THREAD', 'MESSAGE', 'CALL')),
    CONSTRAINT chk_reports_reason CHECK (reason IN ('SPAM', 'HARASSMENT', 'SCAM_OR_FRAUD',
        'INAPPROPRIATE_CONTENT', 'OFFENSIVE_BEHAVIOUR', 'SHARING_CONTACT_DETAILS', 'OTHER'))
);
CREATE UNIQUE INDEX uq_reports_open_per_target
    ON communication_reports (reporter_id, target_type, target_id) WHERE status = 'OPEN' AND reporter_id IS NOT NULL;
CREATE INDEX idx_reports_status ON communication_reports (status, created_at);
```

## C.4 API Contract

```http
PUT    /api/v1/users/{userId}/block       -- 204, idempotent
DELETE /api/v1/users/{userId}/block       -- 204, idempotent
GET    /api/v1/users/me/blocks?page=0&size=20   -- blocked users: userId, displayName, blockedAt
POST   /api/v1/reports                    -- 201 {reportId}
```
```json
{ "targetType": "MESSAGE", "targetId": "5c1e...", "reason": "HARASSMENT", "details": "optional text up to 500 characters" }
```

## C.5 Backend Design

- **`BlockService`:** `block`, `unblock`, `isBlockedEitherWay(a, b)` (one indexed query on both directions, cached per request), `list`. After a block, a `ThreadReadOnlyChangedEvent` is published for the pair's threads so connected clients get `chat.thread.updated` with `readOnlyReason = BLOCKED`.
- **`ReportService.report`:** resolves `reported_user_id` from the target (message sender, call counterpart, thread counterpart) and refuses a target the reporter was not part of (`NotFoundException`, so ids cannot be probed). `details` is cleaned with `PlainText`. A report on a `CALL` also sets the call's `flagged` and `legal_hold` (Part G). Rate limit: 10 reports per day per user (a `CommunicationSetting` addition `REPORTS_PER_DAY`, range 1 to 50).
- **Evidence hold.** Every report puts the containing thread and its calls on hold (`CommunicationHoldPort`, Part H), so chat text, images and call logs are not deleted before an Admin reviews the report; closing the report releases the hold (US-057, Sprint 10). Until that console exists, the daily retention run exports the number of holds caused by reports (`retention.held{source=report}`) so a growing backlog is visible.
- **System reports** (`source = SYSTEM`) are created by `MessageScreeningService` when `CHAT_AUTO_REPORT_FLAGS` flagged messages from one sender appear within 24 hours (E.5).
- **Privacy.** A blocked person is never told. `ERROR_BLOCKED` is the same response whether the pair is blocked or the seller is simply unavailable for contact, apart from the code.

## C.6 Mobile Design

- Chat thread overflow menu: Block {name}, Report. Block shows a confirmation dialog explaining what changes; Report opens a bottom sheet with the reason list and an optional text field. Call screens (voice and video) have a Report action too.
- Profile > Account: "Blocked users" screen (`/blocked-users`) with unblock. Strings in English and Hindi; every action has a semantic label; touch targets 48 dp.
- After a block, the open thread shows a read-only banner and the composer is disabled.

## C.7 Validation Rules & Error Codes

| Rule | Code | HTTP |
|---|---|---|
| Contact attempt where either side blocked the other | `ERROR_BLOCKED`: "You cannot contact this seller" | 403 |
| Block yourself | `ERROR_INVALID_BLOCK` | 400 (built; the design said 422, see C.10) |
| Unknown or inaccessible report target | the not-found error | 404 |
| Unknown reason | `ERROR_INVALID_REPORT_REASON` | 400 (built; the design said 422, see C.10) |
| More than the daily report limit | `RATE_LIMIT_EXCEEDED` (existing code) | 429 |

## C.8 Security & NFR Notes

- Every query is scoped by the caller; the block list is never readable by the blocked person. Reports are write-only for users (no endpoint reads them back).
- Report details are plain text; they are never rendered as HTML.
- The block check is on the hot path of every contact and send; it uses the primary key and one secondary index and is covered by the 200 ms server-time target of Part A.

## C.9 Testing Strategy

- **Unit:** block and unblock idempotency, either-way check, self-block, report target resolution for each type, uniqueness of an open report, rate limit.
- **Integration (PostgreSQL):** blocked pair cannot create a thread, send, call or offer (once those parts exist, a shared contract test is run against each); block makes an existing thread read-only; unblock restores it.
- **Mobile:** menu actions, confirmation and error states, Blocked Users screen, read-only composer, Hindi and 200 percent text.

## C.10 As built (2026-11-16)

Built in `valuex-backend` and `valuex-mobile` on branch `feature/US-132-block-and-report-user`; the plan with its deviations is [US-132-Implementation-Plan.md](../US-Implementation-Plans/US-132-Implementation-Plan.md). Where the build differs from C.1 to C.9:

| # | Design | As built | Why |
|---|---|---|---|
| 1 | Migration `V33` (provisional). | `V32__user_blocks_and_reports.sql`, which also seeds `REPORTS_PER_DAY` = 10 and adds CHECKs on `source` and `status`. | Next free number on `main`. |
| 2 | Errors `ERROR_INVALID_BLOCK` and `ERROR_INVALID_REPORT_REASON` answer 422 (C.7). | They answer 400 through `ValidationException`. | The backend has no 422 handler; every validation error in the codebase is 400. |
| 3 | `isBlockedEitherWay` is "cached per request" (C.5). | One indexed query each call, no cache. | No caller exists yet; add a request-scoped cache when US-013 makes the guard hot. The shared guard is `BlockService.requireNotBlocked` (403 `ERROR_BLOCKED`). |
| 4 | `ParticipantDirectoryPort` "implemented in auth" (1.3). | `auth/infrastructure/communication/ParticipantDirectoryAdapter`: a user exists unless the account is `CLOSED`; names come back only for users who have one, and the list shows "ValueX user" for the rest. | Follows the adapter pattern of the other modules. |
| 5 | Report resolution and evidence hold are part of `ReportService` (C.5). | `ReportTargetResolver` (one per target type; only `USER` is built, a person who is not the reporter and not `CLOSED`) and `CommunicationHoldPort` (a no-op bean until US-016). A report on a thread, message or call answers `404 REPORT_TARGET_NOT_FOUND` until US-013 and US-014 add their resolvers. | Those tables do not exist yet (plan gap G2). A hold that fails is logged; the report is kept. The hold is requested only for a newly stored report. |
| 6 | `CommunicationSetting` registry (1.6). | `CommunicationSetting` and `CommunicationSettings` in `plans.domain` with `REPORTS_PER_DAY` only; `PlatformSettingsService.communication()` has its own cache and `evict()` clears both. `SettingValue` holds the shared parsing used by both registries. | First story that needs it; later stories add their keys. |
| 7 | Rate limit 10 reports per day. | A fixed 24 hour window from the first report (Redis counter), read from the Admin setting on every request; if Redis fails the request is allowed and a warning is logged. | Same behaviour as the other limits. |
| 8 | Block and unblock publish `ThreadReadOnlyChangedEvent`. | They publish `UserBlockedEvent` and `UserUnblockedEvent` only when the block actually changed; the chat story turns them into `chat.thread.updated`. | The threads do not exist yet. |
| 9 | A report on yourself is not described. | A report whose target is the reporter answers 404. | A person is not a party to themselves; avoids probing. |
| 10 | Menu entry points: chat overflow and call screens. | Block and Report are on the seller profile screen (hidden on your own profile), plus Profile > Account > Blocked users (`/profile/blocked-users`). The chat and call entries ship with US-013 and US-014. | No chat yet (plan gap G6). |

The shared widgets (`confirmBlockUser`, `showReportSheet`, `UserSafetyMenu`) in `features/communication_safety/` are what US-013 and US-014 reuse. Hindi texts are marked for native-speaker review (O5).

---

# Part D - US-069: Buyer Initiates Contact from Listing

**Story Points:** 3 | **Repos:** mobile, backend
**Dependency:** US-012 (listing details), US-132 (block check)
**Scope note (2026-10-25 update to the story):** For Real Estate listings contact leads to chat, calls, video calls and price negotiation only; Add to Cart and Buy Now are not applicable (US-118).

## D.1 Story Overview

**As a** buyer **I want** to contact the seller from the listing page **so that** I can ask about the item. The details page shows Chat, Call, Video Call and Make Offer; each opens the right flow with the listing as context.

### D.1.1 Edge Cases Covered

| Edge case | Handling |
|---|---|
| Seller offline | Chat works (delivered by push and when the seller opens the app). Call and video need a reachable seller (D.5); otherwise `ERROR_SELLER_UNAVAILABLE`. |
| Seller account suspended or not active | All contact options are disabled with reason `UNAVAILABLE`; a direct API call returns `ERROR_SELLER_UNAVAILABLE`. |
| Buyer account not active (for example signup not finished) | `ERROR_ACCOUNT_NOT_ACTIVE`; the app sends the buyer to the registration step they are on. Chat, call and video do not need Aadhaar; Make Offer and Buy Now do (decision D9). |
| Seller has blocked the buyer, or the buyer blocked the seller | `ERROR_BLOCKED` ("You cannot contact this seller"); the capability reason is the generic `UNAVAILABLE`, so a block is not revealed on the details page. |
| Many attempts in a short time | Per-pair and per-day limits (section 1.6); `WARNING_RATE_LIMIT`. |
| Buyer opens their own listing | Capability reason `OWN_LISTING` (already built); the API returns `ERROR_OWN_LISTING`. |
| Listing deleted, expired or sold while the details page is open | The next action returns the existing `ERROR_LISTING_NOT_AVAILABLE`; the page refreshes. |
| Buyer taps Chat twice quickly | The thread is unique per buyer and listing, so the second request returns the same thread. |
| Signed-out user | The listing route is already behind sign-in (route guard); a stale session gets the standard 401 and the "Please login to contact seller" message. |

## D.2 Scope

**In scope:** per-caller capabilities on the listing details response, the `contact` block (existing thread and negotiation), the eligibility guard shared by chat, call, video and offer, the contact-attempt log and limits, the mobile action bar.
**Out of scope:** the chat (E), calls (F, G), offers (I), Buy Now (M) themselves; they only call the guard.

## D.3 Data Model

Part of migration `V34__chat_and_contact.sql` (provisional):

```sql
CREATE TABLE contact_attempts (
    id         UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    buyer_id   UUID        NOT NULL REFERENCES users (id),
    seller_id  UUID        NOT NULL REFERENCES users (id),
    listing_id UUID        NOT NULL REFERENCES listings (id),
    channel    VARCHAR(10) NOT NULL,        -- CHAT | CALL | VIDEO | OFFER | BUY_NOW
    outcome    VARCHAR(25) NOT NULL,        -- ALLOWED | BLOCKED | RATE_LIMITED | SELLER_UNAVAILABLE | NOT_ELIGIBLE
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT chk_contact_attempts_channel CHECK (channel IN ('CHAT', 'CALL', 'VIDEO', 'OFFER', 'BUY_NOW'))
);
CREATE INDEX idx_contact_attempts_buyer ON contact_attempts (buyer_id, created_at DESC);
CREATE INDEX idx_contact_attempts_pair ON contact_attempts (buyer_id, seller_id, created_at DESC);
CREATE INDEX idx_contact_attempts_created ON contact_attempts (created_at);
```

Rows are kept `CONTACT_ATTEMPT_RETENTION_DAYS` (default 180) and then deleted by the retention job (Part H). The table holds ids and the outcome only, never message text.

## D.4 API Contract

No new endpoint. The existing `GET /api/v1/listings/{id}/public` response changes additively:

```json
"capabilities": {
  "chat":   { "available": true,  "reason": null },
  "call":   { "available": true,  "reason": null },
  "video":  { "available": true,  "reason": null },
  "offer":  { "available": true,  "reason": null },
  "cart":   { "available": false, "reason": "COMING_SOON" },
  "buyNow": { "available": false, "reason": "COMING_SOON" }
},
"contact": { "threadId": "8b3f...", "negotiationId": null }
```

`reason` values: `COMING_SOON`, `NOT_APPLICABLE`, `OWN_LISTING` (existing) and `UNAVAILABLE`, `NOT_NEGOTIABLE`, `DISABLED_BY_SELLER`, `RESERVED`, `IDENTITY_REQUIRED` (new). `contact` is `null` fields when the caller has no thread or open negotiation yet, and is always `null` for the owner. Older app versions ignore the new `offer` field and the new reasons (`CapabilityReason.other`). Part K adds one more optional member, `contact.agreement` (the caller's accepted price, if any).

**Per-channel rules** (first matching row wins, evaluated by `ContactEligibilityService`):

| Order | Condition | `chat`, `call`, `video` | `offer` | `buyNow` and `cart` |
|---|---|---|---|---|
| 1 | Caller owns the listing | `OWN_LISTING` | `OWN_LISTING` | `OWN_LISTING` |
| 2 | Seller account not `ACTIVE`, or either side blocked the other | `UNAVAILABLE` | `UNAVAILABLE` | `UNAVAILABLE` |
| 3 | Real Estate | available | by rows 4 and 5 | `NOT_APPLICABLE` |
| 4 | Listing is not negotiable or has no price | available | `NOT_NEGOTIABLE` | by Part M |
| 5 | Caller not Aadhaar verified | available | `IDENTITY_REQUIRED` | `IDENTITY_REQUIRED` |
| 6 | Listing is reserved for another buyer (Part I and M) | available | `RESERVED` | `RESERVED` |
| 7 | Otherwise | available | available | by Part M |

**Calls (decision D4).** While `valuex.calls.enabled` is false, `call` and `video` are `COMING_SOON` for every caller, whatever the rows above say, and the Call and Video buttons stay disabled exactly as they are today. The rules above, the reachability check and the call limits below take effect when calls are switched on (US-014, US-015).

## D.5 Backend Design

- **`ContactCapabilityPort`** (listing module) is implemented by `ContactEligibilityService` (communication module); **`OfferCapabilityPort`** is implemented by `OfferEligibilityService` (negotiation module, Part I) for `offer`, `buyNow` and `cart`. `PublicListingService.capabilities(...)` composes both. Each port has two methods: `capabilities(callerId, listing)` and a contact summary (`ContactCapabilityPort.existingThreadId`, `OfferCapabilityPort.openNegotiationId` and the caller's agreement, Part K), which are two indexed single-row queries behind the `contact` block. The block checks of a request (blocks, seller state, presence of an agreement) are read once per request, and neither port opens a transaction of its own.
- **`ContactGuard.require(channel, callerId, listingId)`** is the single entry used by `ChatService.openThread`, `CallService.create` and `NegotiationService.createOffer`. Checks in order: caller `ACTIVE` (`ERROR_ACCOUNT_NOT_ACTIVE`); listing live (`ERROR_LISTING_NOT_AVAILABLE`); caller is not the owner (`ERROR_OWN_LISTING`); seller `ACTIVE` (`ERROR_SELLER_UNAVAILABLE`); not blocked either way (`ERROR_BLOCKED`); the rate limits (`WARNING_RATE_LIMIT`, HTTP 429): `CONTACT_ATTEMPTS_PER_PAIR_PER_HOUR`, and for a new thread `CHAT_NEW_THREADS_PER_DAY`, and for calls `CALL_ATTEMPTS_PER_PAIR_PER_HOUR`. Channel-specific checks (call reachability, negotiability, identity) follow in the calling service.
- **Logging every attempt.** `ContactAttemptService.record(...)` runs in `REQUIRES_NEW`, so a refused attempt is stored even though the request fails. The outcome is the first failing check. Counters `contact.attempts{channel,outcome}` are exported.
- **Reachability for calls (decision D15).** The callee is reachable when `PresenceService.isOnline(calleeId)` is true or the callee has at least one active push token. With neither, the request fails at once with `ERROR_SELLER_UNAVAILABLE` instead of ringing nobody.
- **First message context (E.5).** The first contact of any kind creates the thread and a `LISTING_CONTEXT` system message holding the title, price and photo id at that moment.
- **`ListingEngagement.chatCount`** (built in Sprint 2 as the single place for chat counts, returning 0 today) now counts the listing's chat threads, so My Listings shows real numbers.

## D.6 Sequence Diagram

```mermaid
sequenceDiagram
    participant App as Flutter app
    participant API as ChatController
    participant G as ContactGuard
    participant C as ChatService
    participant DB as PostgreSQL
    participant R as Redis

    App->>API: POST /chats {listingId}
    API->>G: require(CHAT, caller, listing)
    G->>DB: caller, seller, listing, block checks
    G->>R: rate limit counters
    alt refused
        G->>DB: contact_attempts (REQUIRES_NEW, outcome)
        G-->>App: ERROR_BLOCKED / WARNING_RATE_LIMIT / ...
    else allowed
        G->>C: continue
        C->>DB: find or create thread and LISTING_CONTEXT message
        C->>DB: contact_attempts (ALLOWED)
        C-->>App: 200 or 201 thread
    end
```

## D.7 Mobile Design

- `ListingActions` (built in Sprint 3 Part C) reads the new capabilities. Chat, Call and Video use the shared `SingleToneButton` with leading icons (already in place); **Make Offer** is added as a fourth secondary control in the same wrap, ahead of Add to Cart and Buy Now. Disabled controls keep their semantic label with the reason spoken ("Chat, unavailable"); the visual "Coming soon" text stays hidden as built.
- `CapabilityReason` gains `unavailable`, `notNegotiable`, `disabledBySeller`, `reserved`, `identityRequired`; an unknown value still maps to `other`.
- **Actions.** Chat: `POST /chats` then push `/chats/:threadId`. Call and Video are built with US-014 and US-015 (decision D4): their buttons stay disabled while the capability is `COMING_SOON`; when calls are on, Call requests microphone permission (`permission_handler`) and then `POST /calls/voice`, and Video asks for camera and microphone permission and then `POST /calls/video` (no consent step, no transcript: D24). Make Offer: open the offer sheet (I.7). `IDENTITY_REQUIRED` opens the existing Aadhaar entry. A guard in each controller ignores a second tap while a request is running.
- **Existing conversation.** When `contact.threadId` is present, the Chat button is labelled "Open chat" and goes straight to the thread; when `contact.negotiationId` is present the Make Offer button becomes "View offer".
- **Errors** are mapped once in `contact_error_messages.dart` to ARB strings (English and Hindi): `ERROR_BLOCKED`, `ERROR_SELLER_UNAVAILABLE`, `WARNING_RATE_LIMIT`, `ERROR_LISTING_NOT_AVAILABLE`, `ERROR_OWN_LISTING`, `ERROR_ACCOUNT_NOT_ACTIVE`; network failures use the standard "Unable to connect. Retry".
- The listing details page stays within the Soft Luxe layout: no new colours, the action bar keeps its pinned and scrolling behaviour at large text sizes.

## D.8 Validation Rules & Error Codes

| Rule | Code | HTTP |
|---|---|---|
| Caller account not active | `ERROR_ACCOUNT_NOT_ACTIVE` | 403 |
| Not signed in | the standard 401 (message: "Please login to contact seller") | 401 |
| Seller not active, or call target unreachable | `ERROR_SELLER_UNAVAILABLE`: "Seller is currently unavailable" | 409 |
| Either side blocked | `ERROR_BLOCKED`: "You cannot contact this seller" | 403 |
| Too many attempts | `WARNING_RATE_LIMIT`: "Too many contact attempts. Try again later" | 429 |
| Own listing | `ERROR_OWN_LISTING` | 409 |
| Listing not live | `ERROR_LISTING_NOT_AVAILABLE` (existing) | 404 |
| Contact options only for signed-in users | enforced by authentication on every endpoint | 401 |

## D.9 Security & NFR Notes

- The capability response never says that a block exists; blocks and suspended sellers give the same `UNAVAILABLE`.
- No request or response field contains a phone number or email of either party.
- Attempts are rate limited per pair and per day; all refusals are logged for Trust & Safety (HLD 06: monitor spam messaging).
- Adds two indexed lookups to the details endpoint; the 120 requests-per-minute details limit is unchanged and the endpoint stays under its current latency target.

## D.10 Testing Strategy

- **Unit:** every row of the rule table (including real estate and own listing), guard order, rate limits (per pair, per day), outcome recorded for each refusal, existing-thread detection, chat count.
- **Integration (PostgreSQL):** details response for owner, buyer, blocked buyer, suspended seller, real estate; refused attempts persist after a rolled-back request.
- **Mobile:** action bar for each capability combination, reason spoken, double-tap guard, "Open chat" and "View offer" labels, error mapping in Hindi, 320 px width and 200 percent text.

## D.11 As built (2026-11-17)

Built together with US-013 on branch `feature/US-069-US-013-contact-and-chat` in `valuex-backend` and `valuex-mobile`; the plan is [US-069-US-013-Implementation-Plan.md](../US-Implementation-Plans/US-069-US-013-Implementation-Plan.md). Where the build differs from D.1 to D.10:

| # | Design | As built | Why |
|---|---|---|---|
| 1 | Migration inside `V34__chat_and_contact.sql`. | `V33__contact_attempts.sql` with the table, its CHECKs, the three indexes and the seeds `CONTACT_ATTEMPTS_PER_PAIR_PER_HOUR` 10, `CALL_ATTEMPTS_PER_PAIR_PER_HOUR` 3, `CHAT_NEW_THREADS_PER_DAY` 20, `CONTACT_ATTEMPT_RETENTION_DAYS` 180. Chat tables are `V34__chat.sql`. | Next free numbers on `main`; two stories, two migrations. |
| 2 | `ContactCapabilityPort.capabilities(callerId, listing)` returns the listing's `Capability`. | `ContactCapabilityPort.options(callerId, Subject)` returns its own `ContactOptions` (`Option(available, reason)` for chat, call, video, offer, and the caller's `threadId`); `PublicListingService` maps them. `ContactEligibilityService` implements it. | The communication module does not depend on a listing DTO. |
| 3 | The guard reads listing facts. | `ContactListingPort` (defined in communication, adapter `ContactListingAdapter` in the listing module). `live` means published, not deleted, not expired; the seller's account is checked on its own so the guard order of D.5 holds. `closedByAdmin` (removed or rejected) is what makes a chat read-only. | Keeps the module boundary and the error order. |
| 4 | `offer` is available when the rules pass. | `offer` was `COMING_SOON` until US-017 (reasons `NOT_NEGOTIABLE` and `IDENTITY_REQUIRED` are served first); **since US-017 it is available when the rules pass and `RESERVED` is produced (I.11 row 4)**. `call` and `video` are `COMING_SOON` while `valuex.calls.enabled=false` (default, env `CALLS_ENABLED`). `DISABLED_BY_SELLER` and `RESERVED` are not produced (no rule exists); **`DISABLED_BY_SELLER` is marked for removal if it stays unused** (decision G6). `cart` and `buyNow` are unchanged (`COMING_SOON`, `NOT_APPLICABLE` or `OWN_LISTING`). | Offers are built in US-017. |
| 5 | `contact` block `{threadId, negotiationId}`. | Always present on `GET /listings/{id}/public`; `threadId` is the caller's existing chat (null for the owner and when the seller is unavailable or a block exists, so a block is not revealed), `negotiationId` was null until US-017 and is now the caller's open negotiation (I.11 row 4). | D.9. |
| 6 | `ContactGuard.require(channel, caller, listing)`. | Two entry points: `require` (checks plus the per pair hourly limit, and the call limit for CALL and VIDEO) and `requireNewThread` (adds `CHAT_NEW_THREADS_PER_DAY`). Every attempt is logged, `ALLOWED` too, in `REQUIRES_NEW`; a failure to log never fails the request. Opening a chat that already exists uses `require`. The call reachability check is not wired until calls are built (US-014, US-015; D15). | New threads and existing ones need different limits. |
| 7 | `ERROR_LISTING_NOT_AVAILABLE` is package private in `PublicListingService`. | Shared as `common.exception.ErrorCodes.LISTING_NOT_AVAILABLE`. | One code for two modules. |
| 8 | Old attempts deleted by Part H. | `ContactAttemptRetentionJob` (daily 03:45, `valuex.communication.attempt-retention.cron`) deletes rows older than `CONTACT_ATTEMPT_RETENTION_DAYS`, read at every run. | Keeps the table bounded; US-016 may absorb it. |
| 9 | `ParticipantDirectoryPort` has two methods. | Adds `activeAmong(ids)` and `isIdentityVerified(id)`. | The guard and the offer rules need them. |
| 10 | Mobile: Make Offer is a fourth control in the contact wrap. | Make an Offer is the first control of the second row, ahead of Add to Cart and Buy Now (it is alone and full width for Real Estate). Chat opens the thread through `ChatLauncher` (a second tap is ignored while a request runs), reads "Open chat" when `contact.threadId` is set, and the listing page is read again when the user comes back. `contact_error_messages.dart` maps the codes; a stale session shows "Please login to contact seller". The Aadhaar entry for `IDENTITY_REQUIRED` is not wired because Make an Offer is not available yet. | 320 px width; offers come with US-017. |

---

# Part E - US-013: Chat with Seller

**Story Points:** 8 | **Repos:** backend, mobile
**Dependency:** US-069, US-130, US-131
**Scope note (2026-10-25 update to the story):** Real Estate listings use chat, calls, video calls and negotiation only; the flow ends when the owner marks the property closed (US-118).

## E.1 Story Overview

**As a** buyer **I want** to chat with the seller **so that** I can ask questions about the item. Messages are stored, the other person is notified, and the whole history is available with timestamps.

### E.1.1 Edge Cases Covered

| Edge case | Handling |
|---|---|
| Seller does not respond | Nothing blocks the buyer; the seller gets a coalesced in-app notification and a push; the thread shows "Sent" and "Delivered" states; no auto-message. |
| Spam or inappropriate messages | A message with restricted terms is **not delivered**: the sender is alerted and may remove the terms and resend, or choose "Deliver message" after accepting a policy agreement (decision D13); a delivered override is reported to Trust & Safety at once. Contact details, links, repeated text and off-platform payment words are flagged but delivered; `CHAT_MESSAGES_PER_MIN`; automatic report after `CHAT_AUTO_REPORT_FLAGS` flags in 24 hours (E.5). |
| Listing deleted, sold or expired after the chat started | The thread stays readable and writable while both accounts are active (people may be coordinating a deal); it is read-only only when an Admin removed or rejected the listing (the `canSend` rule in E.5). |
| Network interruption during chat | Send uses a client message id; the app retries the same id; the server returns the stored message instead of a duplicate. History is re-read by sequence after reconnect. |
| User blocks the seller (or the reverse) | The thread becomes read-only for both (`ERROR_BLOCKED`); history stays visible (Part C). |
| Message of 2000 characters or more | Rejected with `ERROR_MESSAGE_TOO_LONG` (limit `CHAT_MESSAGE_MAX_CHARS`, counted in Unicode characters, so Hindi text is not penalised). |
| Empty or whitespace-only message | `ERROR_EMPTY_MESSAGE`. |
| Image over the size limit or not an image | `ERROR_IMAGE_TOO_LARGE`, `ERROR_IMAGE_INVALID`. |
| Two messages sent at the same moment | Per-thread sequence assigned under a row lock; ordering is by `seq`, never by device time. |
| Same account on two phones | Both receive the realtime event; read state is shared through the thread cursor. |
| Account of the other person closed | `canSend=false`, reason `ACCOUNT_UNAVAILABLE`; history is kept until retention ends. |

## E.2 Scope

**In scope:** threads and messages, send, history, delivered and read state, typing, unread counts and the chat badge, image messages, system messages (listing context; offer and call cards from Parts I, F and G), message screening, notification coalescing, retention clocks (Part H), the chat list and thread screens, the Chats tab.
**Out of scope:** voice and video (F, G), group chat, message edit and delete, voice notes, link previews, translation, human-support chat (US-045 is separate).

## E.3 Data Model

Part of migration `V34__chat_and_contact.sql` (provisional). Also adds `CHAT_IMAGE` to `MediaPurpose` (private, owner = the sending user, visibility private; delivered only through signed links) and seeds the `CommunicationSetting` defaults of section 1.6.

```sql
CREATE TABLE chat_threads (
    id                   UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    listing_id           UUID          NOT NULL REFERENCES listings (id),
    buyer_id             UUID          NOT NULL REFERENCES users (id),
    seller_id            UUID          NOT NULL REFERENCES users (id),
    listing_title        VARCHAR(200)  NOT NULL,      -- snapshot: survives listing deletion and edits
    listing_price        NUMERIC(12,2),
    last_seq             BIGINT        NOT NULL DEFAULT 0,
    last_message_at      TIMESTAMPTZ,
    last_message_type    VARCHAR(20),
    last_message_preview VARCHAR(120),
    buyer_read_seq       BIGINT        NOT NULL DEFAULT 0,
    seller_read_seq      BIGINT        NOT NULL DEFAULT 0,
    buyer_delivered_seq  BIGINT        NOT NULL DEFAULT 0,
    seller_delivered_seq BIGINT        NOT NULL DEFAULT 0,
    buyer_unread_count   INTEGER       NOT NULL DEFAULT 0,
    seller_unread_count  INTEGER       NOT NULL DEFAULT 0,
    created_at           TIMESTAMPTZ   NOT NULL DEFAULT now(),
    last_activity_at     TIMESTAMPTZ   NOT NULL DEFAULT now(),
    closed_at            TIMESTAMPTZ,                -- starts the retention clocks (Part H)
    close_reason         VARCHAR(30),
    purge_after          TIMESTAMPTZ,
    legal_hold           BOOLEAN       NOT NULL DEFAULT FALSE,
    CONSTRAINT uq_chat_threads_pair UNIQUE (listing_id, buyer_id),
    CONSTRAINT chk_chat_threads_parties CHECK (buyer_id <> seller_id)
);
CREATE INDEX idx_chat_threads_buyer   ON chat_threads (buyer_id,  last_activity_at DESC);
CREATE INDEX idx_chat_threads_seller  ON chat_threads (seller_id, last_activity_at DESC);
CREATE INDEX idx_chat_threads_listing ON chat_threads (listing_id);
CREATE INDEX idx_chat_threads_open    ON chat_threads (last_activity_at) WHERE closed_at IS NULL;
CREATE INDEX idx_chat_threads_purge   ON chat_threads (purge_after) WHERE purge_after IS NOT NULL AND legal_hold = FALSE;

CREATE TABLE chat_messages (
    id                UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    thread_id         UUID         NOT NULL REFERENCES chat_threads (id) ON DELETE CASCADE,
    seq               BIGINT       NOT NULL,
    sender_id         UUID         REFERENCES users (id),          -- null for a system message
    message_type      VARCHAR(20)  NOT NULL,
    body              TEXT,
    media_asset_id    UUID         REFERENCES media_assets (id),
    payload           JSONB,                                        -- system card data (listing, offer, call)
    notify_user_id    UUID         REFERENCES users (id),          -- the person a system message counts as unread for
    client_message_id UUID,
    flagged           BOOLEAN      NOT NULL DEFAULT FALSE,
    flag_reasons      VARCHAR(100),                                 -- CONTACT_INFO,EXTERNAL_LINK,REPEATED,OFF_PLATFORM_PAYMENT,BLOCKED_TERM_OVERRIDE
    policy_override_at TIMESTAMPTZ,                                 -- set when the sender chose Deliver message after a block (D13)
    policy_agreement_version VARCHAR(30),                           -- the agreement text version the sender accepted
    created_at        TIMESTAMPTZ  NOT NULL DEFAULT now(),
    CONSTRAINT uq_chat_messages_seq UNIQUE (thread_id, seq),
    CONSTRAINT chk_chat_messages_type CHECK (message_type IN
        ('TEXT', 'IMAGE', 'LISTING_CONTEXT', 'OFFER_EVENT', 'CALL_SUMMARY')),
    CONSTRAINT chk_chat_messages_user CHECK (
        (message_type IN ('TEXT', 'IMAGE') AND sender_id IS NOT NULL)
        OR (message_type NOT IN ('TEXT', 'IMAGE') AND sender_id IS NULL)),
    CONSTRAINT chk_chat_messages_content CHECK (
        (message_type = 'TEXT'  AND body IS NOT NULL AND length(body) > 0)
        OR (message_type = 'IMAGE' AND media_asset_id IS NOT NULL)
        OR message_type NOT IN ('TEXT', 'IMAGE'))
);
CREATE UNIQUE INDEX uq_chat_messages_client ON chat_messages (thread_id, sender_id, client_message_id)
    WHERE client_message_id IS NOT NULL;
CREATE INDEX idx_chat_messages_flagged ON chat_messages (created_at) WHERE flagged;
```

Read and delivered state is a cursor per participant, not a row per message: a message is Delivered when the recipient's `*_delivered_seq` is at least its `seq`, Read when `*_read_seq` is. Unread counts are stored on the thread, incremented when a message is inserted and recomputed from the cursor when it moves (E.5), so the list and the badge never scan messages. The text of the last message is stored only as a 120-character preview; it is deleted with the thread. HLD 03 suggests monthly partitioning of chat messages; this design does not partition in the MVP (unique constraints on a partitioned table must include the partition key, and retention deletes whole threads), see conflict C16.

## E.4 API Contract

```http
POST /api/v1/chats                                  -- {listingId}; 201 new thread, 200 existing
GET  /api/v1/chats?role=ALL|BUYING|SELLING&page=0&size=20
GET  /api/v1/chats/{threadId}
GET  /api/v1/chats/{threadId}/messages?beforeSeq=&afterSeq=&limit=30
POST /api/v1/chats/{threadId}/messages              -- send; 201 (200 when the client message id was already stored)
POST /api/v1/chats/{threadId}/delivered             -- {upToSeq}; 204
POST /api/v1/chats/{threadId}/read                  -- {upToSeq}; 204
GET  /api/v1/chats/unread-count                     -- {chatsUnread}
```

All endpoints require authentication and the caller must be the thread's buyer or seller; any other user gets 404.

**Thread (list item and detail):**

```json
{ "threadId": "8b3f...", "role": "BUYER",
  "listing": { "listingId": "a1...", "title": "Apple Watch", "price": 14500, "thumbnailUrl": "https://...", "available": true },
  "counterpart": { "userId": "u2...", "displayName": "Asha K" },
  "lastMessage": { "type": "TEXT", "preview": "Is the box included?", "at": "2026-11-14T09:12:00Z", "fromMe": false },
  "unreadCount": 2, "canSend": true, "readOnlyReason": null,
  "negotiation": { "negotiationId": "n1...", "state": "SELLER_REVIEWING" } }
```

`readOnlyReason`: `BLOCKED`, `ACCOUNT_UNAVAILABLE`, `LISTING_REMOVED`. The thread detail adds `lastSeq`, `myReadSeq`, `otherReadSeq`, `otherDeliveredSeq` so the app can draw Sent, Delivered and Read.

**Message:**

```json
{ "id": "m9...", "seq": 42, "type": "TEXT", "fromMe": true, "body": "Is the box included?",
  "image": null, "payload": null, "flags": [], "status": "DELIVERED", "createdAt": "2026-11-14T09:12:00Z" }
```

`type` is `TEXT`, `IMAGE` (with `image: {url, width, height, expiresAt}`, a short-lived signed link), `LISTING_CONTEXT` (`payload {listingId, title, price, thumbnailUrl}`), `OFFER_EVENT` (`payload {negotiationId, event, amount, round, state}`, Part I) or `CALL_SUMMARY` (`payload {callId, callType, outcome, durationSeconds}`, Parts F and G). `status` is only present on the caller's own messages.

**Send request:**

```json
{ "clientMessageId": "6f0c...", "type": "TEXT", "body": "Is the box included?" }
{ "clientMessageId": "7d11...", "type": "IMAGE", "mediaId": "c4..." }
{ "clientMessageId": "6f0c...", "type": "TEXT", "body": "…the same text…",
  "policyAgreement": { "accepted": true, "version": "policy-override-v1" } }
```

A flagged but delivered message returns its `flags` in the response body so the app can show the safety tip.

**Restricted terms: block, alert, and Deliver message (decision D13).** When the text contains a restricted term the server does not store or deliver it and answers `422 WARNING_CONTENT_FLAGGED`:

```json
{ "success": false,
  "error": { "code": "WARNING_CONTENT_FLAGGED",
    "message": "We detected restricted terms in your message and blocked it. If you believe we've made a wrong call, please click 'Deliver message' else remove restricted terms and resubmit.",
    "details": { "terms": [ { "start": 12, "end": 17 } ], "agreementVersion": "policy-override-v1" } } }
```

`terms` are character ranges in the sender's own text so the app can highlight them. The sender can then (1) edit the text and send again as a new message, or (2) tap **Deliver message**, which opens the agreement popup: "I am confident that I'm not violating JustQlic policies. If any violation found, I understand my account may be blocked permanently." Only after the sender confirms, the app sends the same message again with `policyAgreement.accepted = true` and the version it showed. Without it the request fails again with `WARNING_CONTENT_FLAGGED`; a request that carries an agreement for a message with no restricted terms is simply delivered as a normal message; a wrong or old version returns `ERROR_POLICY_AGREEMENT_OUTDATED` (409) and the app refreshes the text.

**Image upload** uses the existing media API: the client asks for an upload authorisation with purpose `CHAT_IMAGE` and the content type and size, uploads straight to storage, completes the upload, and then sends the message with the `mediaId`. The server accepts the media only if it is `READY`, owned by the sender, of purpose `CHAT_IMAGE`, an image MIME type, within `CHAT_IMAGE_MAX_MB`, and not yet used in another message. Before the message is stored the server decodes the image and writes a sanitised copy (longest side 1600 px, JPEG, no EXIF or location data) through the existing `ImageVariantProcessor` port of the photo-variant story, with its size, pixel and time limits. The sanitised copy is the only version ever delivered and the uploaded original is deleted right after; an image that cannot be decoded is refused with `ERROR_IMAGE_INVALID`. A modified client therefore cannot leak its location through image metadata.

## E.5 Backend Design

- **`ChatService.openThread(callerId, listingId)`:** `ContactGuard.require(CHAT, ...)`; find the thread by `(listing_id, buyer_id)`; if missing, insert it with the listing snapshot (`listing_title`, `listing_price`) and a `LISTING_CONTEXT` system message with `seq = 1`; `INSERT ... ON CONFLICT DO NOTHING` plus a re-select makes two quick taps safe. Returns the thread.
- **`ChatService.send(callerId, threadId, request)`** (`@Transactional`):
  1. Rate limit `CHAT_MESSAGES_PER_MIN` per user (Redis); `RATE_LIMIT_EXCEEDED` when exceeded.
  2. `SELECT ... FROM chat_threads WHERE id = :id FOR UPDATE` and check that the caller is a participant (404 otherwise).
  3. `canSend`: both accounts `ACTIVE` (batch `ParticipantDirectoryPort`), not blocked (`BlockService`), listing not `REMOVED_BY_ADMIN` or `REJECTED` (through `ListingContextPort`). Otherwise `ERROR_BLOCKED`, `ERROR_SELLER_UNAVAILABLE` or `ERROR_THREAD_READ_ONLY`.
  4. Validate: type, trimmed body not empty (`ERROR_EMPTY_MESSAGE`), `codePointCount` not above `CHAT_MESSAGE_MAX_CHARS` (`ERROR_MESSAGE_TOO_LONG`); for images the media rules of E.4. The body is cleaned with `PlainText` (control characters and markup removed); it is never interpreted as HTML.
  5. **Idempotency:** if a row with the same `(thread_id, sender_id, client_message_id)` exists, return it with 200 and do nothing else.
  6. Screening (below). A message with restricted terms is refused with `WARNING_CONTENT_FLAGGED` (422) before anything is stored, unless the request carries a valid `policyAgreement` (decision D13); an accepted override is rate limited by `CHAT_POLICY_OVERRIDES_PER_DAY` (`RATE_LIMIT_EXCEEDED`), stores `policy_override_at`, `policy_agreement_version` and the flag `BLOCKED_TERM_OVERRIDE`, and creates a system report for Admin review in the same transaction.
  7. `seq = last_seq + 1`; insert the message; update the thread: `last_seq`, `last_message_*`, `last_activity_at`, and `unread_count` of the other participant `+ 1`. One statement each, same transaction.
  8. Publish `ChatMessageCreatedEvent` (AFTER_COMMIT) and return the message.
- **`ChatMessageListener` (AFTER_COMMIT, async):** sends `chat.message.created` to the recipient and the sender's other devices (A.4.3), updates the recipient's `badge.updated`, and dispatches a `CHAT_MESSAGE` notification: in-app at most once per `CHAT_NOTIFY_COALESCE_MINUTES` per thread (dedupe key `chat:{threadId}:{recipientId}:{bucket}`), push per `PushPolicy` with the FCM collapse key `chat:{threadId}` so the device shows only the latest. Copy: title "New message from {displayName}", body "Open JustQlic to read it" (decision D18). A failure is logged and never reaches the sender.
- **`MessageScreeningService.screen(body)`**, rule based, no AI:
  - *Block, unless the sender confirms (decision D13):* any term of the blocked-term lists (English, Hindi in Roman script and Devanagari; resource files `communication/blocked-terms-{en,hi}.txt`, owned by Trust & Safety, normalised by lower-casing, accent folding and a small leetspeak map). The message is not delivered; the response carries the matched ranges. If the sender confirms with the policy agreement, the message is delivered, flagged `BLOCKED_TERM_OVERRIDE`, and a system report (`source = SYSTEM`, reason `INAPPROPRIATE_CONTENT`, status `OPEN`) is raised at once, so Trust & Safety sees every overridden message; the agreement text and version are stored with the message as the sender's acknowledgement. Blocked attempts are counted (`chat.messages.refused{reason=restricted_terms}`, `chat.messages.overridden`) but the text of a refused message is never stored or logged. Penalties for a confirmed violation (up to a permanent block of the account, as the agreement says) belong to the penalty story (US-051); until then an Admin acts on the report manually.
  - *Flag, deliver:* `CONTACT_INFO` (an Indian mobile number in any spacing or with `+91`, an email address, a UPI id), `EXTERNAL_LINK` (a URL), `OFF_PLATFORM_PAYMENT` (a short word list such as "gpay", "phonepe", "paytm", "bank transfer" next to a number), `REPEATED` (the same text three times in 60 seconds).
  - A Redis counter per sender counts flagged messages for 24 hours; at `CHAT_AUTO_REPORT_FLAGS` a system report (`source = SYSTEM`, reason `SHARING_CONTACT_DETAILS` or `SPAM`) is created for Admin review (Part C). Flags are returned to both sides so the app shows "For your safety, keep chats and payments on JustQlic."
- **Delivered and read:** `markDelivered(userId, threadId, upToSeq)` and `markRead(...)` take the thread row lock, clamp `upToSeq` to the range from the caller's current cursor to `last_seq` (a client cannot deliver or read ahead of what exists) and move the cursor forward only. `markRead` then recomputes the caller's unread count from the new cursor: the messages after it that the other person sent, plus system messages whose `notify_user_id` is the caller. Both publish `chat.message.delivered` and `chat.read` to the other participant. Typing is relayed from the WebSocket and never stored.
- **History:** keyset pagination by `seq`: no cursor returns the latest `limit` messages (newest last); `beforeSeq` loads older; `afterSeq` loads what was missed after a reconnect. Image links are signed per response with a 10-minute lifetime (`ObjectStoragePort.createDownloadAuthorization`).
- **Thread list:** one query by `role`, ordered by `last_activity_at DESC`; listing thumbnails are fetched in one batch through `ListingPhotoLinkPort` (THUMBNAIL variant) and the `available` flag through `ListingEligibilityFilter.liveAmong`; both stay available for deleted listings through the stored snapshot, with the neutral placeholder.
- **System messages:** `postSystemMessage(threadId, type, payload)` takes the same row lock and sequence path; used by Parts F, G and I. A system message carries `notify_user_id`, the person it matters to (the receiver of an offer event, the callee of a missed call), and counts as unread for that person only; `LISTING_CONTEXT` and other cards have none.
- **Activity for other parts:** every user message publishes `ChatMessageCreatedEvent`; the negotiation module's `NegotiationActivityListener` (`BEFORE_COMMIT`, so it joins the same transaction) bumps the deadlines of the thread's open negotiations (Part L), which keeps an active conversation from expiring. The dependency points one way: negotiation listens to communication events and calls `ChatService.postSystemMessage`; communication reads a negotiation summary through the `ThreadNegotiationPort` it defines and negotiation implements.
- **Retention hooks:** `last_activity_at` feeds the inactivity close rule; `closed_at` and `purge_after` are set by `CommunicationClosureService` (Part H).
- **Badge:** `GET /chats/unread-count` sums the caller's unread counts by thread side; the same number rides in `badge.updated`.

## E.6 Sequence Diagram

```mermaid
sequenceDiagram
    participant A as Buyer app
    participant S as ChatService
    participant DB as PostgreSQL
    participant L as ChatMessageListener
    participant RT as Realtime and Push
    participant B as Seller app

    A->>S: POST /chats/{id}/messages {clientMessageId, body}
    S->>DB: lock thread, check canSend, screen
    S->>DB: insert message (seq n), update thread and unread count
    S-->>A: 201 message (status SENT)
    S-->>L: ChatMessageCreatedEvent (AFTER_COMMIT)
    L->>RT: chat.message.created to seller (and buyer's other devices)
    alt seller offline or in background
        L->>RT: coalesced in-app notification and push
    end
    B->>S: POST /chats/{id}/delivered {upToSeq n}
    S->>RT: chat.message.delivered to buyer
    B->>S: POST /chats/{id}/read {upToSeq n}
    S->>RT: chat.read to buyer
```

## E.7 Mobile Design (valuex-mobile)

- **Structure** (`features/chat/`): `data/chat_repository.dart` (REST over `ApiClient`), `domain/` (`ChatThread`, `ChatMessage`, `MessageStatus`, `ChatFlag`), `presentation/` with `chat_list_screen.dart`, `chat_thread_screen.dart`, widgets `message_bubble.dart`, `system_card.dart` (listing context, offer, call summary), `composer.dart`, `listing_header.dart`, `safety_banner.dart`, and providers `chat_list_controller`, `chat_thread_controller`, `chat_unread_provider` (Riverpod, generated, as in `saved_listings`).
- **Routes:** `/chats` (the Chats tab), `/chats/:threadId`; `RouteNames.chats`, `RouteNames.chatThread(id)` and the route guard (signed-in only). The bottom navigation `BottomNavItem.chats` stops calling `showComingSoon` and opens the list; its unread dot is driven by `chat_unread_provider` (the hard-coded `chatsHasUnread: true` placeholders on the Home and Search screens are removed).
- **Chat list:** rows with the listing thumbnail, title, counterpart name, last message preview, time, an unread count chip, and a "Selling" or "Buying" tag; filter chips All, Buying, Selling; pull to refresh; empty state ("No conversations yet. Start from a listing."); error state with Retry.
- **Thread screen:** the listing header card (tap opens the listing), a message list built newest first with date separators, own bubbles in brand blue and the other person's in the surface colour (contrast checked in the token test), system cards for listing context, offers and calls, status text under own messages (Sent, Delivered, Read) with a semantic label, typing indicator, the composer (multi-line field with a character counter near the limit, image attach through `image_picker` with a client-side resize to 1600 px to save data (the server sanitises every image anyway, E.4), Send). A first-open safety banner reminds users not to share OTPs, bank details or pay outside JustQlic (dismissible, remembered per install).
- **Sending states:** optimistic bubble with "Sending", failure state with Retry (same `clientMessageId`); an offline queue keeps unsent messages while the thread is open (HLD 05 "Chat Draft"). Scroll to the first unread on open; "New messages" chip when scrolled up.
- **Realtime:** `chatEventsProvider` applies `chat.message.created` (insert by `seq`, ignore duplicates), delivered and read cursors, typing (hidden after 4 seconds), `chat.thread.updated` (disable the composer with the read-only banner). After a reconnect it loads `afterSeq = last known`.
- **Accessibility and language:** every bubble has a spoken label with sender, text, time and status; touch targets 48 dp; 200 percent text and 320 px width must not overflow (as in the listing tests); all strings in English and Hindi ARB; long Hindi words wrap.
- **Errors:** `WARNING_CONTENT_FLAGGED` opens the **blocked-message sheet** (below) and keeps the text; `ERROR_MESSAGE_TOO_LONG` is prevented by the counter and also mapped; `ERROR_BLOCKED` and `ERROR_THREAD_READ_ONLY` switch the thread to read-only.
- **Blocked-message sheet (decision D13).** The message is shown highlighted at the matched ranges under the alert "We detected restricted terms in your message and blocked it. If you believe we've made a wrong call, please click 'Deliver message' else remove restricted terms and resubmit." with two actions: **Edit message** (returns to the composer with the terms highlighted) and **Deliver message**. Deliver message opens a confirmation dialog: "I am confident that I'm not violating JustQlic policies. If any violation found, I understand my account may be blocked permanently." with **I agree and deliver** and **Cancel**. Only I agree and deliver sends the request with `policyAgreement`; Cancel returns to the sheet. The dialog text and its version come from ARB (English and Hindi) with the version constant the server expects; both actions are 48 dp, have semantic labels, and work at 200 percent text and with a screen reader (the highlighted ranges are announced as "restricted term").

## E.8 Validation Rules & Error Codes

| Rule | Code | HTTP |
|---|---|---|
| Message longer than `CHAT_MESSAGE_MAX_CHARS` (2000) | `ERROR_MESSAGE_TOO_LONG`: "Message exceeds 2000 characters" | 422 |
| Empty or blank message | `ERROR_EMPTY_MESSAGE` | 422 |
| Restricted term found and no policy agreement | `WARNING_CONTENT_FLAGGED`: "We detected restricted terms in your message and blocked it. If you believe we've made a wrong call, please click 'Deliver message' else remove restricted terms and resubmit." (nothing stored or delivered; the matched ranges are returned) | 422 |
| Policy agreement version out of date | `ERROR_POLICY_AGREEMENT_OUTDATED` | 409 |
| More than `CHAT_POLICY_OVERRIDES_PER_DAY` overrides in a day | `RATE_LIMIT_EXCEEDED` (existing code) | 429 |
| Seller or buyer account not active | `ERROR_SELLER_UNAVAILABLE`: "Seller is currently unavailable" | 409 |
| Either side blocked | `ERROR_BLOCKED` | 403 |
| Listing removed by an Admin | `ERROR_THREAD_READ_ONLY` | 409 |
| Image larger than `CHAT_IMAGE_MAX_MB` (5 MB) | `ERROR_IMAGE_TOO_LARGE`: "Image exceeds 5 MB" | 422 |
| Not an image, not owned, not ready or already used | `ERROR_IMAGE_INVALID` | 422 |
| More than `CHAT_MESSAGES_PER_MIN` messages in a minute | `RATE_LIMIT_EXCEEDED` (existing code) | 429 |
| Thread not found or caller not a participant | the not-found error | 404 |

Retention: chat history is kept `CHAT_RETENTION_DAYS` (default 180) after the conversation closes (Part H, decision D12).

## E.9 Security & NFR Notes

- Every query is scoped by the caller being the buyer or seller of the thread; image links are signed per response and expire in 10 minutes; a blocked person gets no link to new images.
- Message text is plain text end to end: sanitised on write, rendered as text by the app. It is never logged, never put in a push or a metric label, and never indexed by OpenSearch.
- Encryption at rest is provided by the database volume and backups (KMS managed) and, for images, by the bucket; the Admin evidence path is audited (Part H, decision D14).
- Performance: one row lock and three small statements per send; the thread row is the only hot row and is contended only by the two participants. Targets: send API p95 under 150 ms server time; list under 200 ms for 20 threads; history page under 100 ms.
- Observability: `chat.messages.sent{type}`, `chat.messages.refused{reason}`, `chat.messages.flagged{reason}`, `chat.send.latency`; none carries user content.
- Real-time latency (PRD under 1 second) is met by Part A: commit, publish, socket write.

## E.10 Testing Strategy

- **Unit:** send validation (length in code points including Devanagari and emoji, empty, image rules), idempotent resend, `seq` assignment, `canSend` for each reason, screening (blocked terms with spacing and leetspeak variants, phone formats, UPI, URL, repeated text), the block-then-override flow (a blocked message is not stored or delivered; the same message with a valid agreement is delivered, flagged, reported to Admin and rate limited; a wrong or old agreement version is refused; an agreement on a clean message changes nothing; refused text is never logged), auto-report counter, coalescing key, delivered and read cursors, unread reset.
- **Integration (PostgreSQL, Redis, mocked storage):** two concurrent sends get distinct consecutive `seq`; duplicate `clientMessageId` returns one row; participant isolation (a third user gets 404); block makes the thread read-only; `afterSeq` returns exactly the missed messages; deleted listing keeps the thread readable; retention fields untouched by send.
- **Cursor and image safety:** `upToSeq` beyond `last_seq` is clamped and unread counts are recomputed correctly when messages arrive after the cursor; an uploaded JPEG with GPS metadata is delivered only as a sanitised copy without metadata, and an undecodable image is refused.
- **Controller:** all status codes of E.8, envelope shape, pagination bounds.
- **Mobile:** repository parsing, controller reducers (insert by `seq`, dedupe, status upgrade), composer states, offline retry with the same id, system cards, accessibility labels, Hindi, 320 px and 200 percent text, polling fallback.
- **Manual (two phones):** latency, background push, image send, block and report, flaky network (airplane mode toggle).

## E.11 As built (2026-11-17)

Built with US-069 (see D.11). Where the build differs from E.1 to E.10:

| # | Design | As built | Why |
|---|---|---|---|
| 1 | Tables in `V34__chat_and_contact.sql`. | `V34__chat.sql`, exactly E.3 plus `chat_threads.last_message_sender_id` (so the list can say "You:") and a unique index `uq_chat_messages_media` (a picture can be in one message only). Seeds: `CHAT_MESSAGE_MAX_CHARS`, `CHAT_IMAGE_MAX_MB`, `CHAT_MESSAGES_PER_MIN`, `CHAT_POLICY_OVERRIDES_PER_DAY`, `CHAT_NOTIFY_COALESCE_MINUTES`, `CHAT_AUTO_REPORT_FLAGS`, `CHAT_PAGE_SIZE`. The retention columns exist; nothing sets them until US-016. | Next free number. |
| 2 | `422` for `ERROR_MESSAGE_TOO_LONG`, `ERROR_EMPTY_MESSAGE`, `WARNING_CONTENT_FLAGGED`, `ERROR_IMAGE_TOO_LARGE`, `ERROR_IMAGE_INVALID`. | New `UnprocessableException` and a 422 handler. `ErrorResponse.details` is a string map, so `details.terms` is `"4-8,12-17"` (start-end character ranges, comma separated) and `details.agreementVersion` is `policy-override-v1`. Other codes as E.8: 400 invalid message type (`ERROR_INVALID_MESSAGE_TYPE`), 409 `ERROR_POLICY_AGREEMENT_OUTDATED`, `ERROR_SELLER_UNAVAILABLE`, `ERROR_THREAD_READ_ONLY`, 403 `ERROR_BLOCKED`, 429 `RATE_LIMIT_EXCEEDED`. | The backend had no 422; decision G11. |
| 3 | Realtime events, typing, push. | **Realtime and typing built in US-130 (see A.11); push built in US-131 (see B.11).** At the time of US-013 the app polled; since US-130 it polls only while the socket is not connected and reads again after every reconnect. `ChatMessageCreatedEvent` (ids only) is published after commit; `ChatMessageListener` makes the in-app `CHAT_MESSAGE` notification (dedupe key `chat:{thread}:{recipient}:{window}`, window `CHAT_NOTIFY_COALESCE_MINUTES`) in its own transaction and synchronously, and never fails the send; `ChatRealtimeListener` (US-130) listens to the same event. | Decision G10; US-130. |
| 4 | Send order of E.5 under one lock. | `ChatMessageService.send` rate limits, checks participant and `canSend`, validates, checks a repeated client id, screens and cleans pictures **before** `ChatMessageStore.storeUserMessage` takes the row lock for the short database write (it checks the client id and `canSend` again under the lock). Overrides and flag counters are counted before the write. | Picture work must not hold the thread lock. |
| 5 | `UserBlockedEvent` and `UserUnblockedEvent` update threads. | No listener: `canSend` is computed live from blocks, account state and the listing (`ChatAccessPolicy`), so a block or an unblock applies at once. | Nothing to keep in step. |
| 6 | Thread list for both sides. | A seller sees a thread only once something beyond the listing card was said in it (`last_seq > 1`); a buyer sees every thread they opened. | A buyer who opens a chat and leaves must not appear in the seller's list. |
| 7 | `ListingEngagement.chatCount` counts threads. | `ListingEngagement.chats(listingId)` through `ChatCountPort` counts threads with a message beyond the listing card. | Port instead of a module dependency. |
| 8 | Pictures through `ImageVariantProcessor` at 1600 px. | `media.port.ChatImagePort` implemented by `ChatImageService`: checks the upload (sender's, `READY`, `CHAT_IMAGE`, within `CHAT_IMAGE_MAX_MB`), writes one JPEG through `ImageVariantProcessor` (ZOOM spec, longest side `valuex.media.variant.chat-image-px`, default 1600, no metadata), points the asset at the clean copy and deletes the original; links are signed per response (10 minutes). Bucket `<prefix>-chat-media` (added to `docker-compose.yml` and the iPhone launcher; **production must create it**). The minimum side of 480 px does not apply to `CHAT_IMAGE`. HEIC is refused unless the `vips` processor is used; the app sends JPEG. | G12. |
| 9 | Blocked-term lists. | Starter files `communication/blocked-terms-en.txt` and `-hi.txt` (whole-word match ignoring case, accents, spacing and look-alikes, Devanagari included). **Trust & Safety must review them before production** (G13, with the agreement text, O7). Flag rules (contact details, links, off-platform payment words next to a long number, repeated text) and the auto report after `CHAT_AUTO_REPORT_FLAGS` flags in 24 hours are as E.5. | G13. |
| 10 | System reports. | `ReportService.reportBySystem` (no reporter, target `MESSAGE`) for an accepted override (`INAPPROPRIATE_CONTENT`) and for the flag limit (`SHARING_CONTACT_DETAILS` or `SPAM`); the override report is written in the same transaction as the message. Thread and message report resolvers (`THREAD`, `MESSAGE`) answer 404 for strangers, the reporter's own message and system cards. | E.5, C.5. |
| 11 | `LISTING_CONTEXT` holds the photo id. | The payload is `{listingId, title, price}`; the thread response carries the current thumbnail. | The design shows initials, not photos. |
| 12 | Mobile screens (E.7). | Built from the supplied designs (see the plan, "Design source"): `Messages` list with client-side search on names and listing titles (never message text), Buying and Selling chips, initial avatars, no online dot; thread with the listing title as tappable subtitle, Call and Video disabled with "Calls are coming soon", a dismissible safety banner remembered per install, gradient own bubbles, status under own messages, retry and delete for failed sends, picture send (1600 px from the phone), "New messages" chip, load earlier, read-only banner, the blocked-message sheet and the agreement dialog of D13, and a menu to block, report the person or report the conversation. Offer and call cards show "Conversation update" until Parts I, F and G. The Chats tab and its unread dot are live. | G14. |
| 13 | A typing indicator, push, an online dot. | Typing indicator built in US-130 (A.11 row 14). Push built in US-131 (B.11 row 4); an online dot is not built. | US-131 (push done). |

---

# Part F - US-014: In-App Voice Call

> **PLANNED ON LIVEKIT (product owner, 2026-11-22).** LiveKit is the call media provider (closes O1) and US-014 is built together with US-015 (Part G); the plan is `US-Implementation-Plans/US-014-US-015-Implementation-Plan.md`. `valuex.calls.enabled` stays `false` until an environment is ready (LiveKit project, keys, webhook), so the `call` and `video` capabilities report `COMING_SOON` and the buttons stay disabled until then. Calls are **app-to-app only** (no phone network, no telephony or SIP bridging, no phone numbers). **Nothing is recorded or transcribed in the MVP (decision D24):** the only thing kept about a call is its call log. Where this part says "consent" or "transcript" below, that text is struck out or marked deferred; the deferred design is in G.3 to G.11.

**Story Points:** 8 | **Repos:** backend, mobile
**Dependency:** US-013; LiveKit account and keys
**Scope note (2026-10-25 update to the story):** Included in the Real Estate flow (US-118).

## F.1 Story Overview

**As a** buyer **I want** to call the seller inside the app without revealing my number **so that** I can discuss details while keeping my privacy. The call is app-to-app over the internet (decision D4): there is no phone call, so no phone number of either person exists anywhere in it, numbers stay hidden by design, and the other person sees only a display name and the listing.

### F.1.1 Edge Cases Covered

| Edge case | Handling |
|---|---|
| Seller does not answer | The call rings `CALL_RING_SECONDS` (45 s), then ends as `NO_ANSWER`; the caller sees `ERROR_NO_ANSWER`; the seller gets a missed-call notification and a chat summary. |
| Call drops mid-conversation | Each side sends a heartbeat every 15 s; 45 s without one from either side ends the call as `DROPPED` at the last heartbeat time of the person who went quiet. Duration is kept up to that moment. |
| Poor network | The provider SDK's network-quality callback drives a quality indicator on the call screen (client only); the call is not ended for quality alone. |
| Microphone permission denied | The app asks before it calls the API; on refusal it shows `ERROR_MICROPHONE_PERMISSION` with a shortcut to settings; nothing is created. |
| Call service unavailable | If the app cannot join the media channel the call ends as `JOIN_FAILED` and the caller sees `ERROR_CALL_FAILED`. |
| Callee already on another call | `ERROR_USER_BUSY` ("The other person is on another call"). |
| Caller already in a call | `ERROR_CALL_IN_PROGRESS`. |
| Both call each other at once | The second request is refused with `ERROR_CALL_IN_PROGRESS` and the app shows the incoming call. |
| Caller hangs up while it rings | `CANCELLED`; the ringing stops on the callee's device. |
| Callee's app is closed | A high-priority push shows a heads-up notification; the ringing window still applies (B.7, decision D15). |
| One side blocks the other during the call | The call ends (`BLOCKED`) and no further call is possible (Part C). |
| Call longer than `CALL_MAX_MINUTES` (30) | Warned two minutes before; ended by the server at the limit (`MAX_DURATION`); the media token also expires then. |
| Caller ID | The callee sees "JustQlic call", the caller's display name and the listing title; no number. |

## F.2 Scope

**In scope:** call creation, accept, decline, cancel, join, connected confirmation, heartbeat, end, thread call history, the call state machine, the provider credential adapter (behind `RtcProviderPort`, LiveKit and mock), the provider notification receiver (webhook), the watchdog job, call summaries in chat, missed-call notifications, the mobile call screens and permissions, and, for video, the video-specific parts of Part G (camera, picture-in-picture, bandwidth banner).
**Out of scope:** any phone-network or telephony calling, SIP or PSTN bridging and any masked-number service (excluded by decision D4), recording of audio or video of any kind (decision D5), **any transcript, speech-to-text or consent step (decision D24; deferred design in G.3 to G.11)**, conference calls, native incoming-call UI (D15).

## F.3 Data Model

Part of migration `V43__call_sessions.sql` (the number was provisionally `V36`; use the next free one when the story starts). HLD 02 names `call_logs` and `video_sessions`; one table serves both because they share over 90 percent of their columns (conflict C15). **No column holds audio, video or text of a call, and (decision D24) there are no consent or transcript columns and no transcript table in the MVP**; their design is in G.3 and is added by a later migration if the transcript story is ever built.

```sql
CREATE TABLE call_sessions (
    id                     UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    call_type              VARCHAR(5)   NOT NULL,                  -- VOICE | VIDEO
    thread_id              UUID         REFERENCES chat_threads (id) ON DELETE SET NULL,
    listing_id             UUID         NOT NULL REFERENCES listings (id),
    caller_id              UUID         NOT NULL REFERENCES users (id),
    callee_id              UUID         NOT NULL REFERENCES users (id),
    state                  VARCHAR(10)  NOT NULL,                  -- RINGING | ACCEPTED | ACTIVE | ENDED
    end_reason             VARCHAR(20),
    rtc_channel            VARCHAR(64)  NOT NULL,                  -- the LiveKit room name
    requested_at           TIMESTAMPTZ  NOT NULL DEFAULT now(),
    ringing_expires_at     TIMESTAMPTZ  NOT NULL,
    accepted_at            TIMESTAMPTZ,
    caller_joined_at       TIMESTAMPTZ,
    callee_joined_at       TIMESTAMPTZ,
    connected_at           TIMESTAMPTZ,
    ended_at               TIMESTAMPTZ,
    duration_seconds       INTEGER,
    max_ends_at            TIMESTAMPTZ,
    last_heartbeat_caller_at TIMESTAMPTZ,
    last_heartbeat_callee_at TIMESTAMPTZ,
    flagged                BOOLEAN      NOT NULL DEFAULT FALSE,
    legal_hold             BOOLEAN      NOT NULL DEFAULT FALSE,
    purge_after            TIMESTAMPTZ,                           -- call-log retention (Part H)
    version                BIGINT       NOT NULL DEFAULT 0,
    created_at             TIMESTAMPTZ  NOT NULL DEFAULT now(),
    CONSTRAINT uq_call_sessions_channel UNIQUE (rtc_channel),
    CONSTRAINT chk_call_sessions_parties CHECK (caller_id <> callee_id),
    CONSTRAINT chk_call_sessions_type CHECK (call_type IN ('VOICE', 'VIDEO')),
    CONSTRAINT chk_call_sessions_state CHECK (state IN ('RINGING', 'ACCEPTED', 'ACTIVE', 'ENDED')),
    CONSTRAINT chk_call_sessions_end CHECK ((state = 'ENDED') = (end_reason IS NOT NULL))
);
CREATE INDEX idx_call_sessions_thread   ON call_sessions (thread_id, requested_at DESC);
CREATE INDEX idx_call_sessions_caller   ON call_sessions (caller_id, requested_at DESC);
CREATE INDEX idx_call_sessions_callee   ON call_sessions (callee_id, requested_at DESC);
CREATE INDEX idx_call_sessions_ringing  ON call_sessions (ringing_expires_at) WHERE state = 'RINGING';
CREATE INDEX idx_call_sessions_live     ON call_sessions (max_ends_at) WHERE state IN ('ACCEPTED', 'ACTIVE');
CREATE INDEX idx_call_sessions_purge    ON call_sessions (purge_after) WHERE purge_after IS NOT NULL AND legal_hold = FALSE;

CREATE TABLE call_events (
    id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id     UUID        NOT NULL REFERENCES call_sessions (id) ON DELETE CASCADE,
    event_type  VARCHAR(30) NOT NULL,   -- REQUESTED, PUSH_SENT, ACCEPTED, DECLINED, CANCELLED, JOINED, LEFT, CONNECTED,
                                        -- HEARTBEAT_LOST, ENDED, REPORTED, WEBHOOK
    actor_id    UUID,
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    detail      JSONB
);
CREATE INDEX idx_call_events_call ON call_events (call_id, occurred_at);
```

`rtc_channel` is `c_` plus 32 random hex characters, never derived from user or listing ids; it is the LiveKit room name (LiveKit logs room names and identities, so neither may hold personal data). `call_events` is the timestamped log US-016 asks for; heartbeats are kept in Redis (`call:hb:{callId}:{userId}`, value = the epoch time of the last beat, 300 s TTL so the time is still known when the 45 s rule fires) and both last times are copied to the row when the call ends.

**State machine** (`CallState` and `CallStateMachine extends StateMachine<CallState>`, as the other lifecycle modules; each transition writes a `call_events` row and publishes `CallStateChangedEvent`):

| From | To | Action | Trigger |
|---|---|---|---|
| `RINGING` | `ACCEPTED` | `ACCEPT` | Callee accepts |
| `RINGING` | `ENDED` | `DECLINE`, `CANCEL`, `TIMEOUT`, `BLOCK` | Callee declines, caller cancels, watchdog, block |
| `ACCEPTED` | `ACTIVE` | `BOTH_JOINED` | Both clients confirm they joined the channel |
| `ACCEPTED` | `ENDED` | `JOIN_TIMEOUT`, `CANCEL`, `FAIL`, `BLOCK` | `CALL_JOIN_SECONDS` passed, either side leaves, error |
| `ACTIVE` | `ENDED` | `END`, `MAX_DURATION`, `DROP`, `BLOCK`, `FAIL` | Hang up, limit reached, heartbeats lost, block, error |

End reasons stored in `end_reason`: `COMPLETED`, `DECLINED`, `CANCELLED`, `NO_ANSWER`, `JOIN_FAILED`, `DROPPED`, `MAX_DURATION`, `BLOCKED`, `SYSTEM_ERROR`.

## F.4 API Contract

```http
POST /api/v1/calls/voice            -- {listingId, threadId?}; 201 (503 ERROR_CALLS_UNAVAILABLE while calls are off)
POST /api/v1/calls/video            -- Part G, same body
GET  /api/v1/calls/{callId}         -- state for either participant
POST /api/v1/calls/{callId}/accept  -- callee; 200
POST /api/v1/calls/{callId}/decline -- callee; 200
POST /api/v1/calls/{callId}/cancel  -- caller, while ringing or accepted; 200
POST /api/v1/calls/{callId}/join    -- either participant once ACCEPTED or ACTIVE; 200 RtcCredentials
POST /api/v1/calls/{callId}/connected -- client confirms it joined the channel; 200
POST /api/v1/calls/{callId}/heartbeat -- 204 (also available as the WebSocket frame call.heartbeat)
POST /api/v1/calls/{callId}/end     -- either participant; 200, idempotent
GET  /api/v1/calls?threadId=&page=0&size=20   -- call history of a thread
POST /api/v1/webhooks/rtc           -- LiveKit notifications (participant joined and left); JWT signature with a sha256 claim of the body; public path
```

**Create response (201):**

```json
{ "callId": "c7...", "type": "VOICE", "state": "RINGING", "threadId": "8b3f...",
  "counterpart": { "userId": "u2...", "displayName": "Asha K" },
  "listing": { "listingId": "a1...", "title": "Apple Watch" },
  "ringingExpiresAt": "2026-11-14T09:13:00Z", "maxMinutes": 30, "serverTime": "2026-11-14T09:12:15Z" }
```

**Join response:** the credentials are issued only after the call is accepted, so a room name and token are never handed out for a call nobody agreed to (and the provider does not bill for waiting). The shape is neutral: the `credentials` object carries whatever the provider's SDK needs (for LiveKit the server URL and the access token), so changing provider changes the adapter, not the API.

```json
{ "provider": "…", "channel": "c_5f0b…", "identity": "caller", "credentials": { "url": "wss://example.livekit.cloud", "token": "…" },
  "expiresAt": "2026-11-14T09:45:00Z", "media": "AUDIO" }
```

`identity` is `caller` or `callee` (the room exists for one call only). LiveKit records identities and room names in its logs, so they are opaque role names and the participant `name` is never set; the app shows the other person's display name from our own API. This replaces the integer `uid` 1 and 2 of the first design (LiveKit identities are strings). The `mock` provider returns fixed values so the app and CI can run without any provider account.

**Call history item:** `callId`, `type`, `direction` (`OUTGOING` or `INCOMING`), `outcome` (`COMPLETED`, `MISSED`, `DECLINED`, `NO_ANSWER`, `FAILED`), `requestedAt`, `durationSeconds`.

## F.5 Backend Design

- **`CallService.create(callerId, request, type)`** (`@Transactional`): `ContactGuard.require(CALL, ...)` (Part D); `valuex.calls.enabled` (`ERROR_CALLS_UNAVAILABLE`, 503); take `pg_advisory_xact_lock` on the two user ids in ascending order, then check that neither user has a call in `RINGING`, `ACCEPTED` or `ACTIVE` (`ERROR_CALL_IN_PROGRESS` for the caller, `ERROR_USER_BUSY` for the callee); reachability of the callee (D.5, `ERROR_SELLER_UNAVAILABLE`); find or create the thread (`ChatService.openThread` logic); insert the call in `RINGING` with `ringing_expires_at = now + CALL_RING_SECONDS`; write the `REQUESTED` event. After commit: publish `call.incoming` to the callee over the WebSocket and send the high-priority push (`CALL_INCOMING`, B.5).
- **Accept, decline, cancel:** load by id with `FOR UPDATE` and the participant check (404 for others); run the transition through `CallStateMachine`; on accept set `accepted_at` and `max_ends_at = accepted_at + CALL_MAX_MINUTES + join allowance`. Each publishes `call.updated` to both parties.
- **Join:** valid only in `ACCEPTED` or `ACTIVE` for a participant; `RtcProviderPort.createCredentials(call, userId)` builds the provider credentials, which expire at `max_ends_at + valuex.rtc.token-grace`; writes `JOINED`. Joining twice returns fresh credentials (reconnect after a network change).
- **Connected:** records `caller_joined_at` or `callee_joined_at`; when both are set the call moves `ACCEPTED -> ACTIVE` (`BOTH_JOINED`), `connected_at = now()` (server clock), the heartbeat clocks start. LiveKit's `participant_joined` webhook also feeds this and wins when it disagrees with the client by more than 5 seconds (it is the less spoofable source).
- **Heartbeat:** `SET call:hb:{callId}:{userId} <epoch milliseconds> EX 300`; no database write per beat. The value is the last time that person was heard from; the key outlives the 45 second rule so the exact time is still available when the watchdog applies it.
- **End:** either participant; `duration_seconds = ended_at - connected_at` (0 when never connected); posts a `CALL_SUMMARY` system message to the thread (`COMPLETED` with the duration, or `MISSED` for the callee's view of `NO_ANSWER`, `CANCELLED`); idempotent (a second end returns the stored result). Whatever the end reason (hang up, no answer, timeout, limit, drop, block, error) the server then asks the provider to close the room and remove both participants (`RtcProviderPort.endCall`, best effort; the watchdog retries it), so a call can never run on after the log says it ended and a stale token cannot reopen the room.
- **`CallWatchdogJob`** (every `valuex.communication.job.watchdog-interval`, `FOR UPDATE SKIP LOCKED`, batch 200, safe on several instances): `RINGING` past `ringing_expires_at` becomes `NO_ANSWER` via `TIMEOUT`; `ACCEPTED` past `accepted_at + CALL_JOIN_SECONDS` becomes `JOIN_FAILED` via `JOIN_TIMEOUT`; `ACTIVE` where either participant's last heartbeat (the Redis value, or `connected_at` when none was ever recorded) is more than 45 seconds old becomes `DROPPED` via `DROP`, with `ended_at` set to the older of the two last-heartbeat times (the other person would otherwise be alone in the channel) and both times copied to the row; any call past `max_ends_at` becomes `MAX_DURATION`. Each is counted in `call.ended{reason}`.
- **Missed call:** when a call ends as `NO_ANSWER` or `CANCELLED` before it was answered, the callee gets a `CALL_MISSED` notification (in-app and push) and the chat summary says "Missed call".
- **Block interplay:** `BlockService` publishes an event; `CallService` ends any live call of the pair with `BLOCK`.
- **Provider adapter (LiveKit).** `RtcProviderPort` has one implementation per provider, chosen by `valuex.rtc.provider` (`livekit` or `mock`). `LiveKitRtcAdapter` signs the access token itself (HS256 with the API secret: `iss` = API key, `sub` = `caller` or `callee`, `exp` = the call limit plus `valuex.rtc.token-grace`, a `video` grant with `roomJoin`, the room name, publish rights limited to the microphone for voice and the microphone and camera for video, no data publishing, never `roomAdmin`, `roomCreate` or `roomRecord`, and a `roomConfig` of two participants and short empty and departure timeouts that LiveKit applies when the room is first created). It ends a call with the server API (`DeleteRoom`, then `RemoveParticipant` with `revoke_token_ts` for both identities, which revokes tokens on LiveKit Cloud) and can list a room's participants for reconciliation; these are three small JSON calls over HTTPS authenticated by a short-lived admin token, so no vendor SDK is added to the backend. Provider secrets are never logged or returned. Details and the reasons are in the US-014 and US-015 plan.
- **`RtcWebhookController`** (public path in `SecurityConfig`, not behind JWT): LiveKit sends `participant_joined`, `participant_left` and `participant_connection_aborted`. The request carries a JWT signed with the API secret whose `sha256` claim is the base64 SHA-256 of the raw body; the controller checks the signature, the expiry and that hash in constant time, de-duplicates by event id (a short Redis key), and hands joins and leaves to `CallService`. A leave is logged as a `LEFT` event and does **not** end the call (LiveKit may reconnect the person; the heartbeat rule decides). LiveKit does not guarantee delivery, so nothing depends on a webhook arriving. Unknown events (including any recording or egress event) are acknowledged and ignored. Invalid signatures return 401 and are counted (`rtc.webhook.rejected`).
- **Notifications:** event types `CALL_INCOMING` and `VIDEO_CALL_REQUEST` (push only), `CALL_MISSED`; copy in English and Hindi in `CommunicationNotificationCopy`, naming the caller's display name only.
- **Rate limits:** `CALL_ATTEMPTS_PER_PAIR_PER_HOUR` and the contact limits of Part D; heartbeat and join are not limited beyond a generous per-call ceiling (60 per minute).

## F.6 Sequence Diagram

```mermaid
sequenceDiagram
    participant A as Caller app
    participant S as CallService
    participant DB as PostgreSQL
    participant RT as Realtime and Push
    participant B as Callee app
    participant P as LiveKit (call media)

    A->>S: POST /calls/voice {listingId}
    S->>DB: guard, busy check, insert RINGING
    S-->>A: 201 {callId, ringingExpiresAt}
    S->>RT: call.incoming (socket) and high-priority push
    RT-->>B: ring
    B->>S: POST /calls/{id}/accept
    S->>DB: RINGING to ACCEPTED
    S->>RT: call.updated to both
    A->>S: POST /calls/{id}/join
    B->>S: POST /calls/{id}/join
    S-->>A: token (uid 1)
    S-->>B: token (uid 2)
    A->>P: join channel
    B->>P: join channel
    A->>S: POST /calls/{id}/connected
    B->>S: POST /calls/{id}/connected
    S->>DB: ACCEPTED to ACTIVE, connected_at
    S->>S: ACCEPTED to ACTIVE, connected_at set
        A->>S: heartbeat
        B->>S: heartbeat
    end
    A->>S: POST /calls/{id}/end
    S->>DB: ACTIVE to ENDED, duration, CALL_SUMMARY message
    S->>RT: call.updated to both
```

## F.7 Mobile Design (valuex-mobile)

- **Structure** (`features/calls/`): `data/call_repository.dart`; `domain/` (`Call`, `CallState`, `CallEndReason`, `RtcCredentials`); `data/rtc/rtc_client.dart` (an interface) with `LiveKitRtcClient` (over a thin gateway that wraps the `livekit_client` `Room`, so no controller or test imports the SDK) and a `FakeRtcClient` for tests; `presentation/` with `call_controller.dart` (Riverpod notifier: `idle`, `requesting`, `outgoingRinging`, `incomingRinging`, `joining`, `active`, `ended(reason)`), `incoming_call_screen.dart`, `in_call_screen.dart`, `call_ended_sheet.dart`, widgets `call_controls.dart` and `network_quality_chip.dart`.
- **Routes:** `/call/:callId` (full-screen, no bottom navigation). A global `CallOverlayListener` under the app shell listens to `call.incoming` and navigates to the incoming-call screen, even from another screen.
- **Outgoing flow:** tap Call, check microphone permission (`permission_handler`; on refusal `ERROR_MICROPHONE_PERMISSION` with an Open settings action), `POST /calls/voice`, show "Calling..." with a Cancel action and one line "This call is not recorded" (information only: no tick box, nothing is stored; D24), then on `ACCEPTED` call `join` and join the room through `RtcClient`, then `connected`. Ringing ends with the server state; the app never ends a call locally without telling the server.
- **Incoming flow:** full-screen ringing UI with the caller's display name, the listing title, Accept and Decline (48 dp minimum, large touch areas) and the same "This call is not recorded" line; a vibration and the system ringtone while the screen is open; a silent timeout when `ringingExpiresAt` passes.
- **In-call (voice):** initial avatar, name, listing title, the timer from `connected_at` (server time), Mute, Speaker, End, Report; a network-quality chip fed by the SDK callback; a two-minute warning banner before `max_ends_at`; a heartbeat timer (15 s) through the socket with REST fallback; audio route changes and phone interruptions end or pause the call as the platform dictates.
- **Platform setup:** Android `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`, `ACCESS_NETWORK_STATE`, `CHANGE_NETWORK_STATE`, Bluetooth permissions, `FOREGROUND_SERVICE` and `FOREGROUND_SERVICE_MICROPHONE` (an ongoing-call foreground service keeps the call alive in the background), `POST_NOTIFICATIONS`; iOS `NSMicrophoneUsageDescription` (localised) and the `audio` background mode.
- **Ended sheet:** outcome text (`ERROR_NO_ANSWER`: "Seller didn't answer. Try again later", declined, dropped, limit reached) with Call again and Chat actions.
- **Call history:** call summaries appear as system cards in the thread (E.7) and the thread has a Calls list via `GET /calls?threadId=`.
- **Accessibility and language:** controls have semantic labels and states ("Mute, on"); the timer is announced at intervals, not continuously; 200 percent text and 320 px width must not overflow; English and Hindi strings.

## F.8 Validation Rules & Error Codes

| Rule | Code | HTTP |
|---|---|---|
| Microphone permission refused | `ERROR_MICROPHONE_PERMISSION`: "Microphone access required for calls" (client side, before any request) | - |
| Cannot reach the media service, token or join failure | `ERROR_CALL_FAILED`: "Unable to connect call. Please try again" | 502 or client |
| Calls switched off (no provider yet) | `ERROR_CALLS_UNAVAILABLE`: "Calls are not available yet" | 503 |
| ~~Transcript consent missing or notice outdated~~ | ~~`ERROR_CONSENT_REQUIRED`, `ERROR_CONSENT_OUTDATED`~~ **Deferred (D24):** no consent step in the MVP (G.8 keeps the design) | - |
| No answer in the ringing window | `ERROR_NO_ANSWER`: "Seller didn't answer. Try again later" (end reason `NO_ANSWER`) | - |
| Seller or callee not reachable, or not active | `ERROR_SELLER_UNAVAILABLE` | 409 |
| Callee on another call | `ERROR_USER_BUSY` | 409 |
| Caller already in a call, or the pair already has one ringing | `ERROR_CALL_IN_PROGRESS` | 409 |
| Action not valid in the current state (for example accept after timeout) | `ERROR_CALL_NOT_ACTIVE` | 409 |
| Caller is not a participant | the not-found error | 404 |
| Blocked, rate limited, own listing | `ERROR_BLOCKED`, `WARNING_RATE_LIMIT`, `ERROR_OWN_LISTING` (Part D) | 403, 429, 409 |
| Duration | at most `CALL_MAX_MINUTES` (30) | ends the call |
| Retention | call logs kept `CALL_LOG_RETENTION_DAYS` (180) after the conversation closes (Part H) | - |

## F.9 Security & NFR Notes

- **Masking by construction.** Calls run app to app over the internet; no telephone number is used or needed. No DTO, event, push, notification, log line or token contains a phone number or email. The channel name is random and is revealed only to accepted participants. Credentials are per user and per call, expire at the call's limit plus 60 s, and give access to that channel only.
- Only participants can read a call or act on it; another user gets 404. Provider webhooks (if any) are authenticated by signature, not by network location.
- Provider secrets are held in the secret manager and never logged or returned.
- Performance: ringing starts within about 2 seconds of the tap at p95 (one insert, one publish, one push call after commit); the watchdog scans small partial indexes; heartbeats cost no database writes.
- Availability: a media-provider outage affects calls only (`ERROR_CALL_FAILED`); chat, offers and listing details continue.
- Cost control: credentials are issued only after acceptance, the call is capped at 30 minutes by both the server and the credentials, and nothing of the call is recorded or transcribed (D24).

## F.10 Testing Strategy

- **Unit:** `CallStateMachine` (every allowed and a sample of forbidden transitions), duration maths (never connected, dropped, completed, limit), end idempotency, busy and in-progress checks including the concurrent case, reachability rule, credential expiry maths and token grants (no admin or record grant, the identity is a role name), webhook signature, `sha256` body hash, expiry and replay, ending a room on every end reason, summary message content.
- **Integration (PostgreSQL, Redis, mock RTC adapter, fake clock):** full happy path, no answer, decline, cancel, join timeout, drop by missed heartbeat, limit reached, block ends the call, participant isolation, two simultaneous requests between the same users create one call, watchdog with two instances does not double-process.
- **Heartbeats:** the call drops when either participant is silent for 45 seconds, and `ended_at` equals the older last-heartbeat time.
- **Controller:** status codes and envelopes of F.8, public webhook path with and without a valid signature.
- **Mobile:** controller states with `FakeRtcClient` and a fake realtime stream, permission refusal, ringing timeout, cancel, accept, hang up, drop handling, two-minute warning, incoming call from another screen, Hindi and large-text layouts.
- **Manual (two real phones, different networks):** audio quality, Wi-Fi to mobile data switch, screen off, Bluetooth headset, app killed on the callee, 30-minute limit.

## F.11 As built (US-014 + US-015, 2026-11-22)

Built as designed, with these differences (the plan file lists them with the reason):

- **Errors:** `ERROR_CALL_FAILED` is a 503 (`ServiceUnavailableException`), not 502. `ERROR_CALLS_UNAVAILABLE` is the 503 while `valuex.calls.enabled` is false.
- **Create:** `POST /calls/voice` and `/video` take `{listingId}` only. The server finds or opens the buyer's thread itself. Only a buyer can call, and the callee is the listing's seller (`ContactGuard` channels `CALL` and `VIDEO`).
- **Join answer:** `{provider, channel, identity ("caller" or "callee"), credentials: {url, token}, expiresAt, media (AUDIO or VIDEO), video: {maxHeight, maxFps} or null}`. The video limits come from `CALL_VIDEO_MAX_HEIGHT` and `CALL_VIDEO_MAX_FPS` and the app applies them when it turns the camera on (heights snap to 360, 540, 720 or 1080).
- **Time limits:** at accept, `max_ends_at` is now plus `CALL_JOIN_SECONDS` plus `CALL_MAX_MINUTES` (this bounds the token life); when both are in the room it is tightened to `connected_at` plus `CALL_MAX_MINUTES`.
- **Heartbeats:** the app sends them over REST only (no socket frame): every 15 seconds. The server keeps them in Redis (`call:hb:{callId}:{userId}`, value epoch milliseconds, 300 s life) and never writes the database per beat. A Redis error on read leaves the call running; the next watchdog pass decides.
- **Ending:** `CallEnder.finish` is the only place a call becomes `ENDED`. It posts the `CALL_SUMMARY` card and publishes `CallStateChangedEvent`; after commit `CallRoomCloser` closes the room, and the watchdog retries after 30 seconds when `room_closed_at` is still null.
- **LiveKit facts found against the real project:** `DeleteRoom` needs the `roomCreate` grant (`roomAdmin` answers 401); `RemoveParticipant` needs `roomAdmin` plus `room`, and with `revoke_token_ts` it answers 200 even when the room is gone. The webhook `Authorization` header is the raw JWT (no `Bearer`), its `sha256` claim is the base64 SHA-256 of the raw body.
- **Not built because nothing uses it:** `CallRoomReconcileJob`, `listParticipants`.
- **Push:** the time-to-live (60 seconds, and the Apple `apns-expiration`) is applied by the FCM adapter to every high-priority push, not through a field of `PushRequest`.
- **Holds:** `CommunicationHolds` replaces the no-op `CommunicationHoldPort` and flags a reported call (`flagged`); US-016 extends it.
- **Mobile:** route `/call/:callId` for all states; a global listener opens it on `call.incoming`; the push deep link `/call/{id}` opens it; Android has a foreground service (types microphone, and camera for video) and a keep-screen-on flag through the channel `com.valuex.valuex_mobile/call`; iOS has the `audio` background mode and the usage texts but no keep-awake yet. The Android and iOS SDK constraint of the app is unchanged; `flutter_secure_storage` moved to 11.x and `livekit_client` 2.14 was added.

---

# Part G - US-015: In-App Video Call (transcript deferred)

**Story Points:** 8 | **Repos:** backend, mobile
**Status:** Planned on LiveKit and built together with US-014 (`US-Implementation-Plans/US-014-US-015-Implementation-Plan.md`). Everything is behind `valuex.calls.enabled`.
**Dependency:** US-014
**Decision D24 (2026-11-22):** **the MVP does not record and does not transcribe any voice or video call.** There is no consent step, no on-device speech-to-text, no transcript table, no transcript endpoint and no transcript setting. The earlier design (decisions D5 and D23 of 2026-11-15: a text transcript made on each phone, kept with consent) is **kept unchanged below as the deferred design** (G.3 to G.11) for a later story; it is not built, not in the migration and not tested. The video-specific MVP design is in G.1 to G.2a; where G.7 or G.8 differ from G.2a, G.2a wins.
**Scope note (2026-10-25 update to the story):** Included in the Real Estate flow (US-118).

## G.1 Story Overview

**As a** buyer **I want** to video call the seller inside the app to see the item **so that** I can check its condition before buying. The seller is asked to join, accepts, and the call connects over LiveKit; the ringing and in-call screens say "This call is not recorded". The call is not recorded or transcribed; only its call log (who, when, how long, how it ended) is kept (Part H).

### G.1.1 Edge Cases Covered (MVP)

| Edge case | Handling |
|---|---|
| User denies camera or microphone permission | The app asks before the request; refusal shows `ERROR_CAMERA_PERMISSION`; nothing is created. A person who only wants to talk can use a voice call. |
| Seller rejects the video call | End reason `DECLINED`; the buyer sees `ERROR_SELLER_DECLINED`; chat summary "Video call declined". |
| Poor network causes lag | Client-side `WARNING_LOW_BANDWIDTH` banner from the SDK connection-quality callback with a "Turn off video" option (turns the camera off and keeps audio); the call is not ended for quality alone. |
| Abuse during a call | A Report action marks the call `flagged` and puts a hold on the call and its log (Part C). |
| Call longer than 30 minutes | Ended by the server at `max_ends_at` (`MAX_DURATION`), warned two minutes before; the room is deleted. |
| Someone asks "was it recorded?" | No. Nothing is recorded or transcribed (D24): the server never records, the tokens never carry a record grant and the Egress service is never called. The screens say so. |
| A transcript or a copy of a call | Not offered in the MVP (D24). |
| Everything else (busy callee, no answer, drop, block, caller cancels, app closed, joining twice) | As Part F (F.1.1). |

## G.2 Scope

**In scope (MVP):** the video call on top of the voice call of Part F: `call_type = VIDEO`, the camera permission and camera grant, the picture-in-picture video screen, camera controls, the bandwidth banner, the video errors, the "not recorded" line.
**Out of scope (MVP):** any recording of audio or video, any transcript or speech recognition (deferred design in G.3 to G.11), a consent step, user download or sharing of anything from a call, screen sharing, blur or background effects, live streaming, Admin transcript UI.

## G.2a MVP design (what the video call adds to Part F)

- **API:** `POST /api/v1/calls/video` with `{listingId, threadId?}` and every other endpoint as in F.4. The create and join responses carry `"media": "VIDEO"`. There is no `consent`, `noticeVersion`, `transcriptStatus` or consent-notice endpoint.
- **Backend:** the same `CallService`, state machine, watchdog and webhook as voice. The only differences are `call_type = VIDEO`, the LiveKit grant (`canPublishSources` is `microphone` and `camera`) and the capability: `video` follows the same rules as `call` (D.5) and is `COMING_SOON` while `valuex.calls.enabled` is false.
- **Mobile:** permissions for camera and microphone (`permission_handler`); the in-call screen shows the remote video full screen, the local preview as a small draggable picture-in-picture, and the controls Mute, Camera on or off, Flip camera, Speaker, End and Report; the network-quality chip, the `WARNING_LOW_BANDWIDTH` banner with "Turn off video" and the two-minute warning banner; the timer from the server `connected_at`; one line "This call is not recorded" on the ringing and in-call screens (information only: nothing is stored about it). Portrait only; the screen stays awake during the call; Android foreground service types `camera` and `microphone`; iOS `NSCameraUsageDescription` and `NSMicrophoneUsageDescription` (localised) and the `audio` background mode; no VoIP push or CallKit in the MVP (D15). The camera is capped at 720p and 24 frames per second (settings, so they can change without a release). All controls have 48 dp targets and semantic labels; layouts hold at 200 percent text; strings in English and Hindi.
- **Errors:** `ERROR_CAMERA_PERMISSION` (client side), `ERROR_SELLER_DECLINED`, `WARNING_LOW_BANDWIDTH` (client side), and every code of F.8. The consent and transcript codes are deferred.
- **Tests:** F.10, plus the video grant in the token tests, the camera permission and Turn off video in the mobile tests, and a check that no code path calls the recording or egress APIs.

---

## Deferred design: call transcripts (post-MVP, decision D24)

> **Not built in the MVP.** Sections G.3 to G.11 are the design of 2026-11-15 (decisions D5 and D23), kept so a later story can pick it up. They describe a consent step, an on-device transcript and transcript storage, none of which exists in the MVP; the `call_sessions` columns and the `call_transcript_segments` table below are **not** in the MVP migration (F.3) and would be added by a later migration. The legal review of the consent wording (O7) and the user-copy question (O8) return with that story. One new fact for that story: the LiveKit Flutter documentation describes no access to the local microphone frames, so the fallback named in G.5 and G.11 is not documented and the microphone-sharing spike would decide whether the design is feasible at all.

### Deferred schema (was part of F.3)

```sql
-- added to call_sessions by the later migration
caller_consent_at       TIMESTAMPTZ,
callee_consent_at       TIMESTAMPTZ,
consent_notice_version  VARCHAR(30),
transcript_status       VARCHAR(10) NOT NULL DEFAULT 'NONE',  -- NONE | STARTING | ACTIVE | PARTIAL | COMPLETED | FAILED | DELETED
caller_transcript_state VARCHAR(10) NOT NULL DEFAULT 'NONE',  -- NONE | ACTIVE | FAILED | COMPLETED
callee_transcript_state VARCHAR(10) NOT NULL DEFAULT 'NONE',
transcript_language     VARCHAR(10),
transcript_started_at   TIMESTAMPTZ,
transcript_completed_at TIMESTAMPTZ,
transcript_segment_count INTEGER    NOT NULL DEFAULT 0,
transcript_delete_after TIMESTAMPTZ,
transcript_deleted_at   TIMESTAMPTZ
-- CONSTRAINT chk_call_sessions_transcript CHECK (transcript_status = 'NONE'
--     OR (caller_consent_at IS NOT NULL AND callee_consent_at IS NOT NULL))
-- CREATE INDEX idx_call_sessions_tr_del ON call_sessions (transcript_delete_after)
--     WHERE transcript_segment_count > 0 AND transcript_deleted_at IS NULL AND legal_hold = FALSE;
-- call_events.event_type also gains CONSENT_GIVEN and TRANSCRIPT_*

-- the only content of a call that would be stored: text, never audio or video.
-- Each row is uploaded by the phone of the person who spoke it (on-device speech-to-text).
CREATE TABLE call_transcript_segments (
    id         UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id    UUID         NOT NULL REFERENCES call_sessions (id) ON DELETE CASCADE,
    speaker    VARCHAR(6)   NOT NULL,                 -- CALLER | CALLEE: the authenticated uploader's side
    seq        INTEGER      NOT NULL,                 -- numbered per speaker by that phone
    started_ms INTEGER      NOT NULL,                 -- offset from connected_at
    ended_ms   INTEGER      NOT NULL,
    text       VARCHAR(1000) NOT NULL,
    language   VARCHAR(10),
    confidence NUMERIC(4,3),
    flags      VARCHAR(100),                          -- CONTACT_INFO, EXTERNAL_LINK, ...: same rules as chat, never blocking
    created_at TIMESTAMPTZ  NOT NULL DEFAULT now(),   -- server receive time
    CONSTRAINT uq_call_transcript_seq UNIQUE (call_id, speaker, seq),
    CONSTRAINT chk_call_transcript_speaker CHECK (speaker IN ('CALLER', 'CALLEE')),
    CONSTRAINT chk_call_transcript_time CHECK (ended_ms >= started_ms)
);
```

### Deferred edge cases (was G.1.1)

| Edge case | Handling |
|---|---|
| Transcript fails but the call proceeds | That person's side state is `FAILED` and `transcript_status` becomes `PARTIAL` or `FAILED`; that person sees "Transcript unavailable but call can proceed" (`ERROR_TRANSCRIPT_FAILED` as an information message); the call is not stopped. |
| User wants a copy of the transcript | Not offered; only an Admin can read a transcript for a dispute (Part H). A person who needs a copy goes through support (O8). |
| Consent not given | The server refuses to create or accept a call without consent from that side (`ERROR_CONSENT_REQUIRED`), and the database refuses any transcript status other than `NONE` without both consents. |
| Consent text changes | The server's current notice version must match; otherwise `ERROR_CONSENT_OUTDATED` and the app refreshes the notice. |
| Abuse during a call | A Report action marks the call `flagged` and puts a hold on its transcript (Part C, G.5). |
| Phone cannot recognise speech on the device (no language pack, speech permission refused, recogniser error, a phone that is too old) | That person's side is `FAILED` with a reason, no audio is ever sent to a cloud recogniser instead, and the call continues; the other person's side is still transcribed. |
| Phone loses network during the call | Segments wait in a small on-device queue (up to 200) and upload when the network returns, within the flush grace after the call ends; older ones beyond the queue are dropped and the side is marked partial. |
| App killed or backgrounded mid-call | Android keeps the call and recogniser alive with the ongoing-call foreground service; on iOS the recogniser may stop in the background. Segments already uploaded are kept and the transcript is `PARTIAL`. |
| Someone alters their app to send false or missing text | The server cannot verify the words (G.9 evidence limit): the transcript is labelled device-reported, a person can only write their own side, and the app-integrity checks of US-109 are the planned control. |
| Call longer than 30 minutes | Ended by the server; the apps flush and the transcript is finalised. |
| Consent withdrawn during the call | There is no mid-call opt-out: the person ends the call, and transcription stops at the end (stated in the notice). |
| Someone asks "was it recorded?" | No: audio and video are never saved anywhere. The phone turns speech into text on the device and only the text is uploaded. |

### Deferred scope (was G.2)

**In scope:** video call creation with consent, accept with consent, on-device transcription in the app, text upload, finalisation and storage, failure handling, retention deletion of transcripts, reporting, video call screens and permissions, the consent notice endpoint. The transcript design here also serves voice calls (Part F).
**Out of scope:** any recording of audio or video, any server-side or cloud speech recognition, user download or sharing of transcripts, live captions shown to users (a possible later story), live streaming, screen sharing, blur or background effects, Admin transcript UI (Sprint 10).

## G.3 Data Model (deferred)

The consent and transcript columns are in `call_sessions` (see "Deferred schema" above), with the database rule that `transcript_status` can only be other than `NONE` when both consent timestamps are set. The transcript text is stored in `call_transcript_segments` (same place): one row per utterance with the speaker (`CALLER` or `CALLEE`), the time offset from the call's `connected_at`, the text, the language and optional flags.

- No audio or video is stored in any form, and no audio is sent to the server: each phone converts its own user's speech to text on the device and uploads only the text (decision D23). There is no recordings bucket and no object storage for calls.
- **Speaker identity is the authenticated uploader.** A device can only upload segments for its own side of the call, so one person's phone never writes the other person's words.
- Each side keeps its own sequence: the unique key is `(call_id, speaker, seq)`, which also makes a retried upload safe.
- Each side reports its own state (`caller_transcript_state`, `callee_transcript_state`: `NONE`, `ACTIVE`, `FAILED`, `COMPLETED`); `transcript_status` is derived from them (G.5).
- `transcript_segment_count` is kept on the call row so listings and retention need not count rows.
- Rows are deleted by the retention job (hold-aware); the cascade from `call_sessions` removes them when a call row is purged.

## G.4 API Contract (deferred)
```http
GET  /api/v1/calls/consent-notice              -- {version, text: {en, hi}}
POST /api/v1/calls/video                       -- {listingId, threadId?, consent: true, noticeVersion}; 201
POST /api/v1/calls/{callId}/accept             -- {consent: true, noticeVersion}; 200
POST /api/v1/calls/{callId}/transcript/segments -- caller or callee; own speech only; 204
POST /api/v1/calls/{callId}/transcript/state    -- caller or callee; {state: ACTIVE|FAILED|COMPLETED, reason?}; 204
POST /api/v1/reports                           -- {targetType: "CALL", targetId, reason}; reports during or after a call
```

**Upload segments body:** `{ "language": "hi-IN", "segments": [ { "seq": 17, "startedMs": 41200, "endedMs": 44850, "text": "...", "confidence": 0.91 } ] }`. Limits (settings, see 1.5): at most `valuex.transcription.max-batch` (50) segments per request, `valuex.transcription.max-text-length` (1,000 characters) per segment, plain text only, `endedMs >= startedMs`, offsets within the call's duration plus 5 seconds, and `seq` strictly greater than the highest `seq` already stored for that speaker unless it is an exact resend of a stored one (ignored, not an error). Uploads are accepted while the call is `ACTIVE` and for `valuex.transcription.flush-grace` (120 s) after it ends, so a phone on a poor network can still deliver its last segments. After that: `ERROR_CALL_NOT_ACTIVE` (409). A caller who is not a participant gets 404. Both endpoints are rate limited per call and per user (60 requests per minute) and return `ERROR_CONSENT_REQUIRED` if the call has no consent on both sides.

The remaining lifecycle (`decline`, `cancel`, `join`, `connected`, `heartbeat`, `end`, `GET`, history) is Part F. A video call response adds `"media": "VIDEO"`, `"transcriptStatus"` (`NONE`, `STARTING`, `ACTIVE`, `PARTIAL`, `COMPLETED`, `FAILED`) and `"consentNoticeVersion"`. The `call.updated` event carries `transcriptStatus` so the in-call "Transcript on" indicator is accurate: it shows only when the person's own device reports `ACTIVE` (never claimed without working speech recognition), and the "Transcript unavailable" message appears when it reports `FAILED`.

**Consent notice.** One notice serves voice and video. The text lives on the server (English and Hindi) with a version such as `call-transcript-v1`, so wording can change after legal review (O7) without an app release. It states: the call is **not recorded**, each person's own phone converts their speech to text on the phone itself and only the text is sent to ValueX, who can read the transcript (only authorised Trust & Safety staff when needed), how long it is kept (`CALL_TRANSCRIPT_RETENTION_DAYS` after the conversation closes), and that ending the call stops the transcript.

## G.5 Backend Design (deferred)
- **Create and accept.** `CallService.create(..., VIDEO)` requires `consent = true` and the current `noticeVersion` (`ERROR_CONSENT_REQUIRED`, `ERROR_CONSENT_OUTDATED`) and stores `caller_consent_at` and `consent_notice_version`; the callee's `accept` requires the same and stores `callee_consent_at`. A decline stores no consent. Consent is also written to `call_events` (`CONSENT_GIVEN`) with the notice version. The same rules apply to voice calls (Part F).
- **No server-side speech recognition.** The server never receives call audio. `TranscriptService` only validates, stores and summarises text that the two apps upload (decision D23), so there is no speech-to-text vendor, no per-minute cost and no audio-processing data-protection exposure.
- **Start.** When the call becomes `ACTIVE` (both consents are on the row; the invariant is also checked in code) and `valuex.transcription.enabled`, `transcript_status` becomes `STARTING` and each app starts its recogniser (G.7). When an app reports `ACTIVE` (`transcript/state`) its side state is stored, `transcript_started_at` is set on the first report, and `transcript_status` becomes `ACTIVE`.
- **Segments.** `TranscriptService.ingest(callId, userId, batch)` (`@Transactional`) checks participation, consent, call state and the limits of G.4, derives the speaker from the caller's role in the call, inserts the rows (`ON CONFLICT (call_id, speaker, seq) DO NOTHING`) and updates `transcript_segment_count`. Chat's contact-info and link detectors (Part E) run on each segment to fill `flags`; transcripts are never blocked or redacted by them, since they are evidence. Each row also carries the server time it was received (`created_at`), so an Admin can see how late it was uploaded. Texts are never logged.
- **Derived status.** `ACTIVE` while either side is `ACTIVE`; `PARTIAL` when one side is `FAILED` or never started and the other has content; `FAILED` when both sides failed or never started; `COMPLETED` when the call has ended and each side that started is `COMPLETED` or the grace period passed. A side that fails (`LANGUAGE_UNSUPPORTED`, `PERMISSION_DENIED`, `RECOGNISER_ERROR`, `ON_DEVICE_UNAVAILABLE`) records a `TRANSCRIPT_FAILED` event with that reason, `call.updated` is published, and the call continues. **There is no cloud fallback:** if the phone cannot recognise speech on the device, no transcript is made for that person, rather than sending audio to a cloud service.
- **Stop and finalise.** When the call ends (any reason) the apps flush their pending segments and report `COMPLETED`. `TranscriptReconcileJob` (every 10 minutes) finalises calls that ended more than the flush grace ago and still show `STARTING` or `ACTIVE` (a phone that never reported, for example because the app was killed): it sets the derived status, `transcript_completed_at` and the final `transcript_segment_count`.
- **Retention.** `transcript_delete_after` is set when the conversation closes (`closed_at + CALL_TRANSCRIPT_RETENTION_DAYS`, Part H). `CommunicationRetentionJob` deletes the segment rows, sets `transcript_deleted_at` and `DELETED`, and skips rows with `legal_hold`. A transcript whose conversation never closes is still bounded by the inactivity close rule (D12). The retention period is an Admin-managed setting (decision D17, US-116), changeable without a release.
- **Reporting.** `ReportService` on a `CALL` target sets `flagged = true` and `legal_hold = true` on the call, so a reported transcript is not auto-deleted before review (Part C).
- **Access.** There is no user-facing transcript endpoint. The only access is the Admin evidence endpoint of Part H, which writes an access log row and labels the transcript "device-reported" (see the evidence limit in G.9).
- **Spike (half a day, before this part is built, on real phones):** the on-device recogniser (platform speech recognition on Android and iOS, through the pinned Flutter package) for Hindi, Indian English and mixed Hindi-English speech: whether an offline language pack is available and how a person installs it, accuracy on typical phones, battery and heat over 30 minutes, and **whether the recogniser can run at the same time as the call SDK on the microphone** (the main risk; the fallback is to feed the recogniser from the call SDK's local audio frames, if the chosen provider offers them). The result decides how many languages and devices are supported at launch.

## G.6 Sequence Diagram (deferred)
```mermaid
sequenceDiagram
    participant A as Buyer app
    participant S as CallService
    participant R as TranscriptService
    participant P as Call media provider (not chosen)
    participant B as Seller app

    A->>S: POST /calls/video {consent, noticeVersion}
    S-->>A: 201 RINGING (caller consent stored)
    S->>B: call.incoming (consentRequired) and push
    B->>S: POST /calls/{id}/accept {consent, noticeVersion}
    S->>S: RINGING to ACCEPTED (callee consent stored)
    A->>P: join (credentials)
    B->>P: join (credentials)
    A->>S: connected
    B->>S: connected
    S->>S: ACCEPTED to ACTIVE, transcript STARTING
    Note over A,B: each phone turns its own user's speech into text on the phone (no audio leaves the phone)
    A->>R: POST transcript/state ACTIVE
    B->>R: POST transcript/state ACTIVE
    R-->>S: status ACTIVE
    S-->>A: call.updated (Transcript on)
    loop every few seconds
        A->>R: POST transcript/segments (own speech)
        B->>R: POST transcript/segments (own speech)
        R->>R: validate, flag, store (speaker = uploader)
    end
    A->>S: end
    A->>R: final segments and state COMPLETED
    B->>R: final segments and state COMPLETED
    R->>S: derived status COMPLETED, segment count stored
```

## G.7 Mobile Design (valuex-mobile; transcript and consent parts deferred, the video screen is in G.2a)
- **Consent sheet** (caller, before the request, voice and video) and **incoming screen** (callee): the server-provided notice text in the user's language (it says the call is not recorded and a text transcript is saved), a single primary button ("I agree, start call" or "Accept and join") and a clear Cancel or Decline; no pre-ticked box and no way to skip. The notice version is sent back with the action.
- **Transcription on the device** (`features/calls/data/transcription/`): a `LocalTranscriber` interface with a platform implementation (Flutter `speech_to_text` or equivalent, package and version pinned in the spike, G.5) and a `FakeLocalTranscriber` for tests. It starts when the call becomes `ACTIVE` and recognises **only the local microphone**, in on-device mode only (never the cloud mode of the platform recogniser; if on-device recognition is not available for the language, it reports `FAILED` with `ON_DEVICE_UNAVAILABLE`). It keeps final results only, numbers them per side, offsets them from the server's `connected_at`, and a `TranscriptUploader` sends batches of up to 20 segments or every 5 seconds through `POST transcript/segments`, with a bounded on-device queue (200) and retry with backoff. It reports `ACTIVE`, `FAILED` and `COMPLETED` through `transcript/state`. The language is the app language with the other of Hindi or English as fallback (`valuex.transcription.languages`). Nothing is written to disk beyond the in-memory queue, and segments are discarded after a successful upload.
- **Permissions:** camera and microphone through `permission_handler`; refusal shows `ERROR_CAMERA_PERMISSION` and the Open settings shortcut. A video call needs both permissions; a person who only wants to talk uses a voice call. Speech recognition needs a further permission on iOS (`NSSpeechRecognitionUsageDescription`, localised); refusing it only turns the transcript off for that person (`PERMISSION_DENIED`), not the call.
- **In-call screen:** remote video full screen, local preview as a small draggable picture-in-picture, controls Mute, Camera on or off, Flip camera, Speaker, End, Report; a "Transcript on" chip with a semantic label (and a note that the call is not recorded), shown only while the person's own recogniser is running; the "Transcript unavailable but call can proceed" banner when it has failed; the network-quality chip and the `WARNING_LOW_BANDWIDTH` banner with "Turn off video" (turns the camera off and keeps audio); the two-minute warning banner; the timer from the server `connected_at`. While Mute is on, the recogniser pauses with the microphone.
- **Report** opens the report sheet (Part C) and does not interrupt the call.
- **Rendering and platform:** the SDK's platform view for video inside the design-system scaffold; portrait only; the screen stays awake during the call; Android foreground service types `camera` and `microphone`; iOS `NSCameraUsageDescription` and `NSMicrophoneUsageDescription` (localised) with the `audio` background mode, and no VoIP push or CallKit in the MVP (decision D15). The app cannot prevent a person from capturing their own screen; the notice is the disclosure.
- **Strings** (English and Hindi ARB): consent texts come from the server; labels, banners and errors are ARB entries. All controls have 48 dp targets and semantic labels; layouts hold at 200 percent text.

## G.8 Validation Rules & Error Codes (the video rows are MVP, see G.2a; consent and transcript rows deferred)
| Rule | Code | HTTP |
|---|---|---|
| Camera or microphone permission refused | `ERROR_CAMERA_PERMISSION`: "Camera and microphone access required" (client side) | - |
| Seller declines | `ERROR_SELLER_DECLINED`: "Seller declined video call" (end reason `DECLINED`) | - |
| Transcript could not start or finish | `ERROR_TRANSCRIPT_FAILED`: "Transcript unavailable but call can proceed" (information, shown from that person's side state `FAILED`; reasons `LANGUAGE_UNSUPPORTED`, `PERMISSION_DENIED`, `RECOGNISER_ERROR`, `ON_DEVICE_UNAVAILABLE`) | - |
| Poor connection | `WARNING_LOW_BANDWIDTH`: "Poor connection. Video quality may be affected" (client side) | - |
| Missing consent on create or accept | `ERROR_CONSENT_REQUIRED` | 422 |
| Notice version out of date | `ERROR_CONSENT_OUTDATED` | 409 |
| Transcript upload invalid (batch too large, text too long, offsets or `seq` out of order) | the standard validation error with field details | 422 |
| Transcript upload after the call and its grace period | `ERROR_CALL_NOT_ACTIVE` | 409 |
| Duration | at most `CALL_MAX_MINUTES` (30) | ends the call |
| Transcript kept | `CALL_TRANSCRIPT_RETENTION_DAYS` (180 by default, set in the Admin settings screen) after the conversation closes; deleted by the retention job unless on hold | - |
| Reported call | `flagged` and `legal_hold` until an Admin clears it | - |
| All other call errors | as Part F.8 (`ERROR_SELLER_UNAVAILABLE`, `ERROR_USER_BUSY`, `ERROR_CALL_IN_PROGRESS`, `ERROR_BLOCKED`, ...) | - |

## G.9 Security & NFR Notes (deferred)
- **Consent is evidence:** timestamps and the notice version are stored per call and per party, and are visible to the dispute process; a transcript cannot exist without them (database rule plus code check).
- **Encrypted at rest:** the database and backups are encrypted by the platform (decision D14); transcript text is ordinary rows, so no separate store, key or bucket is needed. In transit: TLS to the API; the provider's media is encrypted on the wire.
- **Least privilege:** no user-facing transcript endpoint; only the Admin evidence endpoint (Part H) reads transcripts, and each read writes an audit row. The upload endpoints accept only a participant of an active call and only for that person's own side.
- **Privacy:** only call participants are transcribed, only with consent, with a defined retention and a hold for reports. **No audio leaves the phone**: recognition runs on the device in on-device mode only, with no cloud fallback, and only text is uploaded. Legal review of the consent text and of retention under Indian data-protection law (the Digital Personal Data Protection Act, 2023) is an open item (O7) and is **marked for review by the legal team before release**.
- **Evidence limit (consequence of decision D23).** The text is produced by each person's own app, so the server cannot check that it matches what was said, and a modified app could change or omit that person's own words. Mitigations: a person can write only their own side; the server stores its own receive time and checks the offsets against the call's real duration; the Admin view labels the transcript "device-reported"; the call log (who, when, how long) is server-recorded and unaffected; and app-integrity checks (US-109) can later reject modified apps. In a dispute the transcript is supporting information, not proof.
- **Cost and capacity:** no speech-to-text vendor and no per-minute cost; the cost is a few small uploads per minute per call, bounded by the 30-minute cap and the rate limit. A global kill switch (`valuex.transcription.enabled`) lets operations stop transcription without stopping calls. A 30-minute call yields roughly 3,000 to 5,000 words, tens of kilobytes, so storage is negligible. Phone battery and heat are the real cost and are measured in the spike (G.5).
- Failure of transcription never ends a call and never blocks listing, chat or negotiation.

## G.10 Testing Strategy (deferred)
- **Unit:** consent rules (missing, outdated, one side only), the database rule (a transcript status without consent is refused), derived status (both sides active, one failed, both failed, completed, never reported), upload validation (batch size, text length, offsets, `seq` order, exact resend ignored, wrong user 404, upload after grace 409), speaker taken from the uploader, finalisation by the reconcile job, deletion eligibility (past date, hold, already deleted), report sets hold.
- **Integration (PostgreSQL):** full video call with both sides uploading, one side failing while the call continues, upload after the call within the grace period, partial transcript kept, reconcile finalises a stuck call, retention deletes only eligible transcripts and never a held one, no audio or video data written anywhere.
- **Controller:** consent notice endpoint, create and accept payloads, upload endpoints (status codes, rate limit, error codes).
- **Mobile:** consent sheet and incoming screen content from a fake notice, no way to proceed without the button, `FakeLocalTranscriber` driving segment batching, queue limit and retry, "Transcript on" chip shown only while the recogniser runs, no cloud fallback when on-device is unavailable, speech permission refusal, mute pauses the recogniser, failure banner, low-bandwidth banner and "Turn off video", report during a call, Hindi and large text.
- **Manual (two real phones, once a provider is chosen):** recogniser and call running together on the microphone, accuracy in Hindi, English and mixed speech, battery and heat over 30 minutes, network loss and recovery, app in the background, deletion after the retention window using a shortened setting, report-and-hold.

## G.11 Call Transcription: Options and Decision (D23; deferred by D24)
The product owner asked how to obtain transcripts when calls are not recorded. Three ways were compared; **on 2026-11-15 the product owner chose option 2, on-device speech-to-text.**

| # | Approach | How it works | Strengths | Weaknesses |
|---|---|---|---|---|
| 1 | Server-side live speech-to-text on each participant's audio stream (the earlier recommendation) | The server receives each person's audio, sends it to a speech-to-text service and keeps only the text. | The server produces the text, so users cannot alter it; the speaker label comes free. | Needs a provider with server-side media access and a speech-to-text vendor; per-minute cost; audio leaves the phone. Not chosen. |
| 2 | **On-device speech-to-text (chosen)** | Each phone transcribes its own user's speech and uploads only the text. | No audio leaves the phone; no vendor or per-minute cost; works with any call provider; simpler privacy story. | The server cannot verify the words, so a modified app could send false or missing text (supporting evidence, not proof; see the evidence limit in G.9); accuracy varies by phone and language; the recogniser may compete with the call SDK for the microphone; text is lost if the app is killed. |
| 3 | Provider recording, then transcribe, then delete the audio | The provider records, a batch job transcribes, the file is deleted. | Best accuracy. | Audio exists for a time, which contradicts decision D5. Rejected. |

**Decision:** option 2, with the transcript text stored as in G.3 and the upload design of G.4 and G.5. Because no speech vendor is needed, the provider choice (O1) now depends only on the call media provider itself (app-to-app audio and video, India performance, price, an SDK for Flutter) and, ideally, access to the local audio frames as a fallback for the microphone-sharing risk. The weaknesses above are accepted by the product owner, and the on-device spike (G.5) must pass on target phones before this part is built. If the spike shows the recogniser cannot share the microphone with the call SDK, the choices are the SDK audio-frame route or revisiting this decision.

---

# Part H - US-016: Communication History Storage

**Story Points:** 5 | **Repos:** backend
**Dependency:** US-013 (chat), US-014 (call logs)

## H.1 Story Overview

**As a** platform **I want** to store all communication history **so that** disputes can be resolved with evidence. Chats and call logs (no audio, video or text of a call is ever recorded or kept, decisions D5 and D24) are logged with timestamps, stored encrypted, retrievable by Admins for a case, and deleted on schedule. The call-log part follows the calls of US-014 and US-015 (F, G); the chat parts are active. Call transcripts are deferred (D24); where this part still mentions them, that text is the deferred design and is not built.

### H.1.1 Edge Cases Covered

| Edge case | Handling |
|---|---|
| Storage limit exceeded | Chat images fail through the existing media errors; the metric `chat.media.bytes` and an alert warn before the limit. Calls store no media and no text, so they add no storage. |
| User asks for their data to be deleted | Recommended behaviour in H.5 (anonymise the user's messages unless a hold or open dispute applies); the service method is built, its trigger depends on the account-closure rules (O9). |
| Inappropriate content | The auto-report and the Admin report queue of Part C reach the evidence service; flagged messages are findable (`flagged` index). |
| Very old logs | After retention the data is deleted for good; there is no archive tier. Data under legal hold is kept until the hold is lifted. |
| A dispute is raised just before the retention date | `CommunicationHoldPort.hold(...)` (called by the dispute module, Sprint 8) sets `legal_hold` on the thread and its calls; the job skips held rows. |
| Conversation never leads to a transaction | The inactivity close rule (D12) starts the retention clocks after `COMM_INACTIVE_CLOSE_DAYS`. |
| Listing deleted | Threads and calls are kept (they reference the listing) and the snapshot title survives; deletion of the listing closes the conversation and starts retention. |
| Backups | Purged data remains in encrypted backups until they expire (HLD 03 section 12); a restore re-applies the purge (O12). |
| An Admin reads a conversation | Every retrieval writes an immutable access log row with a case reference and a reason. |

## H.2 Scope

**In scope:** the closure rules that start retention clocks, the retention job for chat, calls (the call log only; transcripts are deferred, D24) and contact attempts, legal holds, the evidence service and the Admin endpoints, the access log, anonymisation of a user's messages, metrics.
**Out of scope:** the Admin console screens (US-057, Sprint 10), the dispute workflow (US-047, US-055, Sprint 8; it calls the hold and evidence ports built here), user-facing export, legal discovery tooling.

## H.3 Data Model

Part of migration `V34__chat_and_contact.sql` (provisional):

```sql
CREATE TABLE communication_access_log (
    id             UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    admin_id       UUID         NOT NULL REFERENCES users (id),
    access_type    VARCHAR(30)  NOT NULL,      -- LIST_THREADS | READ_MESSAGES | READ_CALL | HOLD | RELEASE_HOLD   (READ_TRANSCRIPT returns with the transcript story)
    target_type    VARCHAR(10)  NOT NULL,      -- THREAD | CALL | USER
    target_id      UUID,
    case_reference VARCHAR(60)  NOT NULL,
    reason         VARCHAR(300) NOT NULL,
    accessed_at    TIMESTAMPTZ  NOT NULL DEFAULT now()
);
CREATE INDEX idx_comm_access_log_target ON communication_access_log (target_type, target_id, accessed_at);
CREATE INDEX idx_comm_access_log_admin  ON communication_access_log (admin_id, accessed_at);

-- append-only: updates and deletes are refused (the same rule as the financial ledgers)
CREATE FUNCTION trg_comm_access_log_immutable() RETURNS trigger AS $$
BEGIN RAISE EXCEPTION 'communication_access_log is append-only'; END; $$ LANGUAGE plpgsql;
CREATE TRIGGER comm_access_log_no_update BEFORE UPDATE OR DELETE ON communication_access_log
    FOR EACH ROW EXECUTE FUNCTION trg_comm_access_log_immutable();
```

The retention fields already exist: `chat_threads.closed_at`, `close_reason`, `purge_after`, `legal_hold` (E.3) and `call_sessions.purge_after` and `legal_hold` (F.3). Settings used: `CHAT_RETENTION_DAYS`, `CALL_LOG_RETENTION_DAYS`, `COMM_INACTIVE_CLOSE_DAYS`, `CONTACT_ATTEMPT_RETENTION_DAYS` (section 1.6).

**Retention summary (HLD 03 sections 9 and 14 made concrete):**

| Data | Kept | Clock starts |
|---|---|---|
| Chat messages and threads | `CHAT_RETENTION_DAYS` (180, about 6 months) | `closed_at` |
| Call logs (`call_sessions`, `call_events`) | `CALL_LOG_RETENTION_DAYS` (180) | `closed_at` of the thread |
| ~~Call transcripts~~ | Deferred (D24): nothing is stored, so there is no rule | - |
| Chat images | with the thread | `closed_at` |
| Contact attempts | `CONTACT_ATTEMPT_RETENTION_DAYS` (180) | created time |
| Access log | 7 years (audit class in HLD 03 section 14) | created time |
| Anything under `legal_hold` | until the hold is lifted | - |

## H.4 API Contract

All paths are under `/api/v1/admin/**`, which `SecurityConfig` already limits to `ADMIN` and `SUPER_ADMIN`; every read is logged (the earlier `SUPER_ADMIN`-only rule belonged to recording links, which no longer exist; finer roles are O11). Every request must carry the header `X-Case-Reference` (for example a dispute id) and a `reason` query parameter or body field of at least 10 characters; without them the call fails with `ERROR_CASE_REFERENCE_REQUIRED`.

```http
GET    /api/v1/admin/communications/threads?listingId=&userId=&page=0&size=20
GET    /api/v1/admin/communications/threads/{threadId}/messages?afterSeq=&limit=100
GET    /api/v1/admin/communications/calls/{callId}
GET    /api/v1/admin/communications/calls/{callId}/transcript?afterSeq=&limit=500   -- deferred (D24): no transcript exists in the MVP
POST   /api/v1/admin/communications/holds        -- {targetType: THREAD|CALL, targetId}; 201
DELETE /api/v1/admin/communications/holds/{targetType}/{targetId}
GET    /api/v1/admin/communications/access-log?targetId=&page=0&size=50
```

Thread and message responses include both participants' user ids, display names and roles (`BUYER`, `SELLER`), the full timeline with system messages, flags, and the call list; they never include a phone number or email. (The transcript response of the deferred design, ordered segments plus `transcriptStatus`, is not built in the MVP.)

## H.5 Backend Design

- **Closure (`CommunicationClosureService.close(threadId, reason)`).** Sets `closed_at`, `close_reason`, `purge_after = closed_at + CHAT_RETENTION_DAYS`; for the thread's calls `purge_after = closed_at + CALL_LOG_RETENTION_DAYS`. It publishes `ThreadClosedEvent`. Triggers:
  1. `ListingStatusChangedEvent` to `SOLD` (this includes the US-118 property close), `REMOVED_BY_ADMIN`, `REJECTED` or `DEACTIVATED_BY_SELLER`, and `ListingDeletedEvent`. `EXPIRED` is not a closure because a listing can be renewed.
  2. An order closing (Sprint 5 and 6): the order lifecycle publishes `OrderClosedEvent(listingId, buyerId, sellerId)` and communication closes the matching thread. Until that event exists, trigger 1 covers a sale.
  3. Inactivity: `CommunicationInactivityJob` (daily) closes threads with `last_activity_at` older than `COMM_INACTIVE_CLOSE_DAYS` that have no open negotiation, no `ACTIVE` price agreement and no live call (reason `INACTIVE`).
  4. A new message in a thread closed as `INACTIVE` reopens it: `closed_at` and `purge_after` are cleared.
- **`CommunicationRetentionJob`** (daily at 02:30; batches of 500 with `FOR UPDATE SKIP LOCKED`; metrics `retention.deleted{type}`, counts and durations only, no content in logs): (a) threads with `purge_after <= now()` and no hold: delete the chat images through `MediaAssetService.delete`, then the thread (messages cascade; its calls keep their own dates because `thread_id` is `ON DELETE SET NULL`); (b) calls with `purge_after <= now()` and no hold: delete the row (events cascade); (c) contact attempts older than the setting. Each batch runs in its own transaction; a failure in one thread is logged with its id and does not stop the batch.
- **Holds.** `CommunicationHoldPort.hold(targetType, targetId, caseReference)` sets `legal_hold` (on a thread it also holds all of the thread's calls) and writes an access log row; `release` clears it, and if the retention date has passed the next job run deletes. The dispute module calls the port when a dispute opens (Sprint 8). A report on any target holds the containing thread and its calls (Part C); closing the report releases that hold.
- **Evidence service (`CommunicationEvidenceService`).** Each method checks the headers, writes one `communication_access_log` row (and an `AuditLogger` entry) before returning data, reads through the repositories, and maps to the Admin DTOs. The case reference is checked through `CaseReferencePort.isOpenAndAuthorised(adminId, caseReference)`, implemented by the dispute module in Sprint 8; until then the default implementation checks only the format, so Sprint 4 relies on the role check (`ADMIN` or `SUPER_ADMIN`), the mandatory reason, the immutable access log and an alert on unusual volume (`communication.evidence.reads{admin}`). The audit row is written even when retrieval then fails (`ERROR_RETRIEVAL_FAILED`).
- **Anonymisation (`CommunicationErasureService.anonymiseUser(userId)`).** Replaces the user's message bodies with a removed marker, deletes their chat images and clears flags and previews, in threads that have no hold, open dispute or active agreement; held threads are processed when the hold ends. The method is built and tested here; it is called by the account-closure flow once that flow defines when (O9).
- **Encryption.** At rest by the platform (database volume, backups, and the bucket KMS key for chat images, decision D14); the evidence endpoints are the only read path besides the participants' own APIs.

## H.6 Sequence Diagram

```mermaid
sequenceDiagram
    participant L as Listing or Order events
    participant C as CommunicationClosureService
    participant DB as PostgreSQL
    participant J as CommunicationRetentionJob
    participant K as Chat image storage
    participant Ad as Admin
    participant E as CommunicationEvidenceService

    L-->>C: listing SOLD / order closed / inactivity
    C->>DB: closed_at, purge_after
    Note over J: daily, skips legal_hold
    J->>DB: threads, calls, attempts past their dates
    J->>K: delete chat images of purged threads
    Ad->>E: GET messages (X-Case-Reference, reason)
    E->>DB: insert access log row
    E-->>Ad: timeline (no phone, no email)
    Ad->>E: GET call log
    E->>DB: insert access log row
    E-->>Ad: call log entries
```

## H.7 Mobile Design

None: this is a backend story. The user-facing disclosures it depends on are part of Parts E and G: the chat safety banner and the "this call is not recorded" line on the call screens. The privacy policy and the in-app help text are updated by the product team (O7).

## H.8 Validation Rules & Error Codes

| Rule | Code | HTTP |
|---|---|---|
| Missing case reference or reason | `ERROR_CASE_REFERENCE_REQUIRED` | 422 |
| Conversation or call cannot be read | `ERROR_RETRIEVAL_FAILED`: "Unable to load conversation history" | 502 |
| Hold target not found | the not-found error | 404 |
| Retention | chat 6 months, call logs 6 months after the conversation closes (`CHAT_RETENTION_DAYS`, `CALL_LOG_RETENTION_DAYS`) | - |

## H.9 Security & NFR Notes

- Only `ADMIN` and `SUPER_ADMIN` reach the evidence endpoints; a real case registry check arrives with the dispute module (Sprint 8) and finer roles (for example read-only analysts) with the Admin console (Sprint 10, O11). Participants never read other people's history.
- Reading evidence is always logged in an append-only table (database trigger), with who, what, which case and why; the log itself is kept for 7 years.
- Messages are encrypted at rest (platform) and in transit; there is no downloadable call file of any kind.
- Logs and metrics from the jobs contain counts and ids only.
- Performance: the retention job works in batches over partial indexes (`purge_after`, `closed_at IS NULL`); one pass over a million threads stays inside its maintenance window because only rows past their date are touched.

## H.10 Testing Strategy

- **Unit:** closure date maths for each trigger and setting, reopen rule, hold propagation (thread to calls), job selection (past date, held, already deleted), erasure scope, evidence header validation, access-log write before retrieval and on failure, the trigger refusing updates and deletes (integration).
- **Integration (PostgreSQL, mock storage, fake clock):** SOLD closes the thread, the job deletes after the retention window, a held thread survives, a released hold is deleted on the next run, inactivity close respects open negotiations and live calls, Admin endpoints return the timeline and write the log, non-admin users get 403. The call-log parts run once calls are enabled.
- **Holds from reports:** a report on a message holds its thread and calls; closing the report lets the next retention run delete; a held call's log survives.
- **Controller:** Admin role enforcement and header requirements.
- **Operational check:** a staging run with shortened settings proves messages, call logs and images disappear on schedule and that held items stay.

---

# Part I - US-017: Price Negotiation

**Story Points:** 8 | **Repos:** backend, mobile
**Dependency:** US-013
**Scope note (2026-10-25 update to the story, and the US-118 update of 2026-11-13):** For Real Estate the offer is made against the normalised listing price (sale price, monthly rent or "starting from" price) and the flow ends after negotiation, with no checkout. A negotiated price stays private to its buyer-seller pair and never changes the shared listing price.

## I.1 Story Overview

**As a** buyer **I want** to negotiate the price with the seller **so that** I can get a better deal. The buyer taps Make Offer and enters a price; the seller accepts, counters or rejects; a counter can be accepted, countered again or declined; an accepted price is locked so the buyer can check out at it.

### I.1.1 Edge Cases Covered

| Edge case | Handling |
|---|---|
| Absurdly low offer (for example 90 percent off) | Below `NEGOTIATION_LOW_OFFER_PERCENT` (50) of the asking price the server answers `WARNING_LOW_OFFER`; the buyer confirms with `confirmLowOffer = true` to send it. |
| Offer above the asking price, zero or negative | `ERROR_INVALID_OFFER` with the allowed range. |
| Several buyers negotiating on one listing | Each buyer has their own negotiation; the listing stays live. Exclusivity starts when the seller accepts one (Part J). |
| Seller changes mind after accepting | The accepted price cannot be reversed by the seller (decision D20). If both agree to change it, the buyer cancels and makes a new offer. |
| Negotiation inactive for days | Expires automatically (Part L). |
| Buyer makes an offer and disappears | The seller's offer expires after `NEGOTIATION_INACTIVITY_HOURS` (48); nothing else is blocked. |
| Seller lowers or raises the asking price during a negotiation | Offers stay as made; at acceptance the agreed price is the lower of the offer and the current asking price; counter ranges use the current asking price. |
| Listing sold, removed, deleted or expired meanwhile | Open negotiations are cancelled (`LISTING_UNAVAILABLE`) and both people are told. |
| Offer on a listing marked not negotiable, or without a price | `ERROR_NOT_NEGOTIABLE`. |
| Double tap or retry after a network error | `clientRequestId` makes the call idempotent; only one open negotiation per buyer and listing exists (partial unique index). |
| Answering an offer that was already countered, cancelled or expired | `ERROR_OFFER_NOT_CURRENT` or `ERROR_NEGOTIATION_EXPIRED`; the app refreshes. |
| Buyer re-offers right after a rejection | Refused for `NEGOTIATION_REOFFER_COOLDOWN_HOURS` (24); no cooldown after an expiry. |
| Too many negotiations by one buyer | `NEGOTIATION_OPEN_PER_BUYER_MAX` (20) and `OFFERS_PER_MIN` (HLD 06: mass negotiation monitoring). |
| Blocked, unverified, or the seller's own listing | `ERROR_BLOCKED`, `AADHAAR_VERIFICATION_REQUIRED` (existing gating code, decision D9), `ERROR_OWN_LISTING`. |

## I.2 Scope

**In scope:** the negotiation, offer, history and price agreement tables; the extended state machine; create offer, accept, reject, counter, cancel and read endpoints; rules for amounts, rounds and corridors; price lock through `price_agreements`; reaction to listing and account changes; notifications and chat cards; the buyer-side mobile screens.
**Out of scope:** the seller's offers inbox, the exclusivity rule and auto-reject of other offers (Part J), the checkout guard (Part K), expiry jobs (Part L), Buy Now (Part M), counter-offer chat messages typed by users (offers are structured; free talk stays in chat), automatic acceptance (the story forbids it).

## I.3 Data Model

Migration `V37__negotiation_and_price_agreements.sql` (provisional); also seeds `NegotiationSetting` defaults.

```sql
CREATE TABLE negotiations (
    id                UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    listing_id        UUID          NOT NULL REFERENCES listings (id),
    buyer_id          UUID          NOT NULL REFERENCES users (id),
    seller_id         UUID          NOT NULL REFERENCES users (id),
    thread_id         UUID          REFERENCES chat_threads (id) ON DELETE SET NULL,
    state             VARCHAR(30)   NOT NULL,       -- see the state table below
    listed_price      NUMERIC(12,2) NOT NULL,       -- asking price when the negotiation started
    real_estate       BOOLEAN       NOT NULL DEFAULT FALSE,
    round_count       INTEGER       NOT NULL DEFAULT 0,
    last_offer_by     VARCHAR(6),                   -- BUYER | SELLER
    last_offer_amount NUMERIC(12,2),
    agreed_price      NUMERIC(12,2),
    agreed_at         TIMESTAMPTZ,
    last_activity_at  TIMESTAMPTZ   NOT NULL DEFAULT now(),
    expires_at        TIMESTAMPTZ,                  -- inactivity deadline while a response is awaited
    max_lifetime_at   TIMESTAMPTZ   NOT NULL,
    warning_sent_at   TIMESTAMPTZ,
    closed_at         TIMESTAMPTZ,
    closed_reason     VARCHAR(30),
    version           BIGINT        NOT NULL DEFAULT 0,
    created_at        TIMESTAMPTZ   NOT NULL DEFAULT now(),
    CONSTRAINT chk_negotiations_parties CHECK (buyer_id <> seller_id),
    CONSTRAINT chk_negotiations_rounds CHECK (round_count >= 0)
);
-- one open negotiation per buyer and listing
CREATE UNIQUE INDEX uq_negotiations_open ON negotiations (listing_id, buyer_id)
    WHERE state IN ('SELLER_REVIEWING', 'BUYER_REVIEWING', 'OFFER_ACCEPTED');
CREATE INDEX idx_negotiations_buyer   ON negotiations (buyer_id, last_activity_at DESC);
CREATE INDEX idx_negotiations_seller  ON negotiations (seller_id, last_activity_at DESC);
CREATE INDEX idx_negotiations_listing ON negotiations (listing_id, state);
CREATE INDEX idx_negotiations_expiry  ON negotiations (expires_at)
    WHERE state IN ('SELLER_REVIEWING', 'BUYER_REVIEWING');
CREATE INDEX idx_negotiations_thread  ON negotiations (thread_id) WHERE thread_id IS NOT NULL;

CREATE TABLE offers (
    id                  UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    negotiation_id      UUID          NOT NULL REFERENCES negotiations (id) ON DELETE CASCADE,
    offered_by          UUID          NOT NULL REFERENCES users (id),
    party               VARCHAR(6)    NOT NULL,     -- BUYER | SELLER
    amount              NUMERIC(12,2) NOT NULL,
    round_no            INTEGER       NOT NULL,
    status              VARCHAR(12)   NOT NULL DEFAULT 'PENDING', -- PENDING|SUPERSEDED|ACCEPTED|REJECTED|EXPIRED|CANCELLED
    low_offer_confirmed BOOLEAN       NOT NULL DEFAULT FALSE,
    client_request_id   UUID,
    created_at          TIMESTAMPTZ   NOT NULL DEFAULT now(),
    responded_at        TIMESTAMPTZ,
    CONSTRAINT chk_offers_amount CHECK (amount > 0),
    CONSTRAINT uq_offers_round UNIQUE (negotiation_id, round_no)
);
CREATE UNIQUE INDEX uq_offers_client ON offers (negotiation_id, client_request_id) WHERE client_request_id IS NOT NULL;

-- HLD 02 calls this offer_status_history; it records every state transition of the negotiation
CREATE TABLE negotiation_status_history (
    id             UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    negotiation_id UUID          NOT NULL REFERENCES negotiations (id) ON DELETE CASCADE,
    from_state     VARCHAR(30),
    to_state       VARCHAR(30)   NOT NULL,
    action         VARCHAR(30)   NOT NULL,
    actor_id       UUID,                            -- null for the system (jobs, listing events)
    reason         VARCHAR(30),
    amount         NUMERIC(12,2),
    created_at     TIMESTAMPTZ   NOT NULL DEFAULT now()
);
CREATE INDEX idx_negotiation_history_neg ON negotiation_status_history (negotiation_id, created_at);

CREATE TABLE price_agreements (
    id             UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    listing_id     UUID          NOT NULL REFERENCES listings (id),
    buyer_id       UUID          NOT NULL REFERENCES users (id),
    seller_id      UUID          NOT NULL REFERENCES users (id),
    negotiation_id UUID          REFERENCES negotiations (id),
    source         VARCHAR(8)    NOT NULL,          -- OFFER | BUY_NOW
    agreed_price   NUMERIC(12,2) NOT NULL,
    status         VARCHAR(10)   NOT NULL DEFAULT 'ACTIVE', -- ACTIVE|CONSUMED|EXPIRED|CANCELLED|SUPERSEDED
    valid_until    TIMESTAMPTZ   NOT NULL,
    created_at     TIMESTAMPTZ   NOT NULL DEFAULT now(),
    ended_at       TIMESTAMPTZ,
    ended_reason   VARCHAR(30),                     -- EXPIRED, CANCELLED_BY_BUYER, PRICE_CHANGED, LISTING_UNAVAILABLE, CONSUMED, ...
    consumed_ref   UUID,                            -- the order id, set by Sprint 5
    CONSTRAINT chk_price_agreements_source CHECK (source IN ('OFFER', 'BUY_NOW')),
    CONSTRAINT chk_price_agreements_price CHECK (agreed_price > 0)
);
-- exclusivity: at most one active agreement per listing
CREATE UNIQUE INDEX uq_price_agreements_active ON price_agreements (listing_id) WHERE status = 'ACTIVE';
CREATE INDEX idx_price_agreements_buyer  ON price_agreements (buyer_id, status);
CREATE INDEX idx_price_agreements_expiry ON price_agreements (valid_until) WHERE status = 'ACTIVE';
```

**State machine.** `NegotiationState` and `NegotiationStateMachine` exist from Sprint 0. The service uses them as they are for the buyer and seller flow and adds four states or transitions that the skeleton lacks (conflict C17). `BUYER_OFFER_SENT` and `SELLER_COUNTERED` are transient: the service performs `NOTIFY_SELLER` and `NOTIFY_BUYER` in the same transaction, so a stored negotiation is always in one of `SELLER_REVIEWING`, `BUYER_REVIEWING`, `OFFER_ACCEPTED` or a closed state; each transition, including the transient ones, writes a `negotiation_status_history` row.

| From | To | Action | Status |
|---|---|---|---|
| `NEGOTIATION_STARTED` | `BUYER_OFFER_SENT` | `SEND_OFFER` | existing |
| `BUYER_OFFER_SENT` | `SELLER_REVIEWING` | `NOTIFY_SELLER` | existing |
| `SELLER_REVIEWING` | `OFFER_ACCEPTED` / `OFFER_REJECTED` / `SELLER_COUNTERED` | `ACCEPT_OFFER` / `REJECT_OFFER` / `COUNTER_OFFER` | existing |
| `SELLER_COUNTERED` | `BUYER_REVIEWING` | `NOTIFY_BUYER` | existing |
| `BUYER_REVIEWING` | `OFFER_ACCEPTED` / `OFFER_REJECTED` / `BUYER_OFFER_SENT` | `ACCEPT_OFFER` / `REJECT_OFFER` / `COUNTER_OFFER` | existing |
| `SELLER_REVIEWING`, `BUYER_REVIEWING` | `NEGOTIATION_EXPIRED` | `EXPIRE` | existing |
| `NEGOTIATION_STARTED`, `BUYER_OFFER_SENT`, `SELLER_REVIEWING` | `NEGOTIATION_CANCELLED` | `CANCEL` | existing |
| `BUYER_REVIEWING` | `NEGOTIATION_CANCELLED` | `CANCEL` | **new** (listing unavailable, account closed) |
| `OFFER_ACCEPTED` | `NEGOTIATION_EXPIRED` | `EXPIRE_ACCEPTANCE` | **new** (price lock ended, Part L) |
| `OFFER_ACCEPTED` | `NEGOTIATION_CANCELLED` | `CANCEL` | **new** (buyer walks away, listing unavailable) |
| `OFFER_ACCEPTED` | `NEGOTIATION_CONVERTED` (new state) | `CONSUME_ACCEPTANCE` | **new** (used by Sprint 5 when the order is created) |

`closed_reason` values: `REJECTED_BY_SELLER`, `DECLINED_BY_BUYER`, `CANCELLED_BY_BUYER`, `EXPIRED`, `ACCEPTANCE_EXPIRED`, `SUPERSEDED`, `LISTING_UNAVAILABLE`, `ACCOUNT_UNAVAILABLE`, `REPLACED_BY_BUY_NOW`, `CONVERTED`.

**Listing lifecycle (decision D6).** The listing state machine is not changed. `BUYER_INQUIRY_PENDING` and `NEGOTIATION_IN_PROGRESS` stay unused for per-pair negotiations and `ListingState.isLiveForBuyers()` stays `PUBLISHED` only. This answers the open question of Sprint 3 (section 8, item 3, and its conflict C9): chats and negotiations do not hide a listing; only an active price agreement does (Parts J and M), and that is applied at search time (M.5).

## I.4 API Contract

```http
POST /api/v1/listings/{listingId}/offers     -- make an offer; 201 (200 when clientRequestId repeats)
GET  /api/v1/negotiations?role=BUYER|SELLER&status=OPEN|CLOSED&page=0&size=20
GET  /api/v1/negotiations/{negotiationId}
POST /api/v1/offers/{offerId}/accept         -- the party whose turn it is
POST /api/v1/offers/{offerId}/reject
POST /api/v1/offers/{offerId}/counter        -- {amount, clientRequestId}
POST /api/v1/negotiations/{negotiationId}/cancel   -- buyer withdraws
```

`POST .../offers` requires an Aadhaar-verified caller (`@RequiresIdentityVerification`, decision D9). All endpoints are authenticated; a user who is not the buyer or seller of a negotiation gets 404.

```json
{ "amount": 12000.00, "clientRequestId": "9a3c...", "confirmLowOffer": false }
```

**Negotiation response (the same shape for the buyer and the seller; `role` tells whose view it is):**

```json
{ "negotiationId": "n1...", "role": "BUYER", "state": "SELLER_REVIEWING", "awaiting": "SELLER",
  "listing": { "listingId": "a1...", "title": "Apple Watch", "thumbnailUrl": "https://...", "askingPrice": 14500, "available": true },
  "buyer":  { "userId": "u1...", "displayName": "Ravi", "rating": null },
  "seller": { "userId": "u2...", "displayName": "Asha K", "rating": 4.8 },
  "round": 1, "maxRounds": 5,
  "offers": [ { "offerId": "o1...", "party": "BUYER", "amount": 12000.00, "round": 1, "status": "PENDING",
                "createdAt": "2026-11-14T09:12:00Z" } ],
  "agreedPrice": null, "priceLockExpiresAt": null,
  "expiresAt": "2026-11-16T09:12:00Z", "warnAt": "2026-11-15T09:12:00Z",
  "actions": { "canAccept": false, "canReject": false, "canCounter": false, "canCancel": true },
  "counterRange": null, "threadId": "8b3f...", "serverTime": "2026-11-14T09:12:01Z" }
```

`awaiting` is `BUYER`, `SELLER` or `NONE` (closed or accepted). `actions` is computed for the caller so the app never guesses. `counterRange` is `{min, max}` for the party who may counter, otherwise null.

## I.5 Backend Design

**Rules (`OfferRulesService`):**

| Who and when | Allowed amount |
|---|---|
| Buyer, first offer | more than 0 and not above the asking price |
| Seller counter | above the buyer's last offer and not above the asking price |
| Buyer counter | not below the buyer's previous offer and below the seller's last counter |
| Accept | the responder accepts the other party's last offer at its amount |

Amounts have at most two decimals and never exceed the asking price of the listing at that moment. A counter equal to the other party's last price is refused with a hint to use Accept. Every submitted price (offer or counter) counts as one round; at `NEGOTIATION_MAX_ROUNDS` (5) no further price can be submitted (`ERROR_MAX_NEGOTIATIONS` for the buyer, `WARNING_MAX_NEGOTIATIONS` for the seller), and the responder can only accept or reject (decision D8). A buyer's first offer below `NEGOTIATION_LOW_OFFER_PERCENT` of the asking price needs `confirmLowOffer = true`.

**`NegotiationService.createOffer`** (`@Transactional`): `ContactGuard.require(OFFER, ...)`; `OfferEligibilityService` checks (live, `negotiable`, price present, not reserved by another buyer's active agreement, `ERROR_ITEM_RESERVED`); rate limit `OFFERS_PER_MIN`; open negotiations of the buyer under `NEGOTIATION_OPEN_PER_BUYER_MAX`; reoffer cooldown after `REJECTED_BY_SELLER`; an existing open negotiation for the pair returns it when the `clientRequestId` matches its first offer (200) or `ERROR_NEGOTIATION_EXISTS` (409) with its id otherwise; rules and low-offer confirmation; find or create the chat thread (decision D16); insert the negotiation directly in its first stored state (`SELLER_REVIEWING`, so the unique index on open negotiations applies from the first insert) and the offer, validate `NEGOTIATION_STARTED -> BUYER_OFFER_SENT -> SELLER_REVIEWING` (`SEND_OFFER`, `NOTIFY_SELLER`) through the state machine and write both history rows, set `expires_at = now + NEGOTIATION_INACTIVITY_HOURS`, `max_lifetime_at = now + NEGOTIATION_MAX_LIFETIME_DAYS`, write history rows and the `OFFER_EVENT` system message in the thread. After commit: `negotiation.updated` to both, notification `OFFER_RECEIVED` to the seller.

**`NegotiationService.respond`** (accept, reject, counter): lock the negotiation row (`FOR UPDATE`); the caller must be the party whose turn it is (`awaiting`); the offer must be the latest `PENDING` one (`ERROR_OFFER_NOT_CURRENT`); the negotiation must not be past `expires_at` or `max_lifetime_at` (`ERROR_NEGOTIATION_EXPIRED`; the expiry job closes it within a minute, L.5); the listing must still be live (`ERROR_ITEM_UNAVAILABLE`).
- *Accept:* `agreed_price = MIN(offer amount, current asking price)`; offer `ACCEPTED`; transition `ACCEPT_OFFER`. For goods `PriceAgreementService.createFromOffer(...)` creates the agreement valid for `PRICE_LOCK_HOURS` and applies the exclusivity rule of Part J; for Real Estate no agreement is created (decision D7). `expires_at` is cleared for goods (the lock deadline lives on the agreement) and set to `max_lifetime_at` for property.
- *Reject:* transition `REJECT_OFFER`, `closed_reason` `REJECTED_BY_SELLER` or `DECLINED_BY_BUYER`, offer `REJECTED`.
- *Counter:* corridor check (rules above and `ERROR_INVALID_COUNTER`), previous offer `SUPERSEDED`, new offer row, the two-step transition (`COUNTER_OFFER` then `NOTIFY_*`), `expires_at` reset.
- Every action updates `last_activity_at` and `expires_at = LEAST(now + inactivity, max_lifetime_at)` and clears `warning_sent_at`.

**`cancel` (buyer):** allowed from `SELLER_REVIEWING`, `BUYER_REVIEWING` and `OFFER_ACCEPTED`; transition `CANCEL`, `CANCELLED_BY_BUYER`; for `OFFER_ACCEPTED` the agreement becomes `CANCELLED` and the listing is available to others again. This is also how "both parties agree to change the price" works (decision D20).

**Reacting to the world (`NegotiationListingEventListener`, AFTER_COMMIT):** on `ListingStatusChangedEvent` to `SOLD`, `REMOVED_BY_ADMIN`, `REJECTED`, `DEACTIVATED_BY_SELLER` or `EXPIRED`, and on `ListingDeletedEvent`: every open negotiation of the listing is cancelled (`LISTING_UNAVAILABLE`), its agreement is ended, and the buyer gets `OFFER_REJECTED`-style information ("This item is no longer available"). On `UserStateChangedEvent` of either party to a non-active state: cancel with `ACCOUNT_UNAVAILABLE`. A property closed through US-118 therefore ends its negotiations; a negotiated price is never written to the listing.

**Notifications (`NegotiationNotificationService`).** In-app and push, copy in English and Hindi in `NegotiationNotificationCopy`; push text is generic (decision D18); the in-app notification may name the item and amount because it is shown inside the authenticated app. Event types: `OFFER_RECEIVED`, `OFFER_COUNTERED`, `OFFER_ACCEPTED`, `OFFER_REJECTED`, `OFFER_WITHDRAWN` (in-app only, to the seller), `OFFER_SUPERSEDED` (Part J), `NEGOTIATION_EXPIRING`, `NEGOTIATION_EXPIRED`, `AGREEMENT_EXPIRED` (Part L). Dedupe key: `neg:{negotiationId}:{eventType}:{round}`. The mobile category mapping already treats `OFFER_` and `NEGOTIATION_` prefixes as Messages.

**Audit and logs.** The history table, the offers table and `AuditLogger` record who did what and when. Logs never contain amounts or user text; amounts are visible only to the two parties and to Admin evidence tools.

## I.6 Sequence Diagram

```mermaid
sequenceDiagram
    participant B as Buyer app
    participant N as NegotiationService
    participant DB as PostgreSQL
    participant RT as Realtime, Notifications
    participant S as Seller app

    B->>N: POST /listings/{id}/offers {amount, clientRequestId}
    N->>DB: guard, eligibility, rules, thread
    N->>DB: negotiation SELLER_REVIEWING, offer round 1, history, chat card
    N-->>B: 201 negotiation
    N-->>RT: AFTER_COMMIT negotiation.updated, OFFER_RECEIVED
    RT-->>S: realtime and push
    S->>N: POST /offers/{o1}/counter {amount}
    N->>DB: offer 1 SUPERSEDED, offer 2, state BUYER_REVIEWING
    N-->>RT: OFFER_COUNTERED to buyer
    B->>N: POST /offers/{o2}/accept
    N->>DB: lock row, check turn and expiry
    N->>DB: OFFER_ACCEPTED, agreement ACTIVE (goods)
    N-->>RT: OFFER_ACCEPTED to seller, agreement.updated
```

## I.7 Mobile Design (valuex-mobile)

- **Structure** (`features/negotiation/`): `data/negotiation_repository.dart`; `domain/` (`Negotiation`, `Offer`, `NegotiationState`, `NegotiationActions`, `PriceAgreement`); `presentation/` with `offer_sheet.dart` (Make Offer), `negotiation_screen.dart`, `offers_screen.dart` (Part J), widgets `offer_timeline.dart`, `offer_card.dart`, `expiry_chip.dart`, `price_lock_banner.dart`, providers `negotiation_controller`, `negotiations_list_controller`, `negotiation_events_provider`.
- **Routes:** `/negotiations/:id` and `/offers` (Part J); notification deep links `/offers/{id}` map to the negotiation screen.
- **Make Offer sheet:** a rupee amount field formatted with `Formatters.money`, the asking price and the allowed range as helper text ("You can offer up to ₹14,500"), live validation using the same rules as the server, the low-offer confirmation dialog when `WARNING_LOW_OFFER` arrives (the text and amount are kept), a clear Submit button with a progress state, and a link "Chat with seller" for questions. For rent and lease listings the wording follows the transaction intent (monthly rent) already used on the details page.
- **Negotiation screen:** listing header; a status chip and one-line explanation per state ("Waiting for the seller", "Seller countered ₹13,500", "Accepted: price locked until 9:10 pm", "Expired", "Declined"); the timeline of offers (round, who, amount, time) with the current one emphasised; an expiry countdown chip (from `expiresAt` and `serverTime`, so the device clock does not matter); actions Accept, Counter and Decline when it is the buyer's turn, and Cancel offer while waiting; a counter sheet with the corridor; after acceptance the lock banner with a countdown. The **Proceed to checkout** control exists in the layout (US-018: disabled with "Waiting for seller to accept your offer" until accepted, enabled after) but is shown only when the `cart` or `buyNow` capability is on, which is false until Sprint 5 (decision D10).
- **Chat integration:** `OFFER_EVENT` cards in the thread show who did what and the amount, with a View offer action; the Make Offer button on the thread header opens the sheet when no negotiation is open.
- **Realtime:** `negotiation.updated` and `agreement.updated` refresh the screen; a poll every 15 seconds replaces them when the socket is down (A.7).
- **Errors** map to ARB strings in English and Hindi (section I.8); `WARNING_LOW_OFFER` is a confirmation, not an error. Accessibility: amounts are announced as currency, countdowns are announced at intervals, 48 dp targets, 320 px and 200 percent text.

## I.8 Validation Rules & Error Codes

| Rule | Code | HTTP |
|---|---|---|
| Offer 0 or less, above the asking price, or outside the counter corridor | `ERROR_INVALID_OFFER`: "Offer must be between ₹1 and ₹[listed_price]" (the range in `error.details`) | 422 |
| Seller counter outside its range | `ERROR_INVALID_COUNTER`: "Counter offer must be between ₹X and ₹Y" | 422 |
| Offer far below the asking price | `WARNING_LOW_OFFER`: "Your offer is significantly lower than asking price" (request not applied; resend with `confirmLowOffer`) | 422 |
| Round cap reached | `ERROR_MAX_NEGOTIATIONS`: "Maximum negotiation attempts reached" (buyer); `WARNING_MAX_NEGOTIATIONS`: "Maximum negotiation rounds reached" (seller) | 409 |
| Negotiation past its deadline | `ERROR_NEGOTIATION_EXPIRED`: "This negotiation has expired" | 409 |
| Listing not negotiable or no price | `ERROR_NOT_NEGOTIABLE` | 409 |
| Open negotiation already exists | `ERROR_NEGOTIATION_EXISTS` (with the existing id) | 409 |
| Re-offer inside the cooldown | `ERROR_NEGOTIATION_COOLDOWN` | 409 |
| Too many open negotiations | `ERROR_TOO_MANY_NEGOTIATIONS` | 409 |
| Offer is not the latest, or not your turn | `ERROR_OFFER_NOT_CURRENT` | 409 |
| Listing reserved for another buyer | `ERROR_ITEM_RESERVED` | 409 |
| Listing no longer live | `ERROR_ITEM_UNAVAILABLE` | 409 |
| Not Aadhaar verified | `AADHAAR_VERIFICATION_REQUIRED` (existing) | 403 |
| Blocked, own listing, rate limit | `ERROR_BLOCKED`, `ERROR_OWN_LISTING`, `RATE_LIMIT_EXCEEDED` | 403, 409, 429 |
| Not a participant | the not-found error | 404 |
| Accepted price is locked | `PRICE_LOCK_HOURS` (24) | - |
| History | every action is logged in the history table and offers | - |

## I.9 Security & NFR Notes

- A negotiation is visible only to its buyer and seller (404 for anyone else); amounts never appear in logs, metric labels, push text or any shared listing field.
- Concurrency: the negotiation row lock and the `version` column serialise actions; the partial unique indexes enforce one open negotiation per pair and one active agreement per listing even if code is wrong.
- Money uses `BigDecimal` and `NUMERIC(12,2)` throughout; the mobile app sends a decimal string and never a floating-point number.
- Abuse controls from HLD 06 (mass negotiations): open negotiation cap, offers per minute, reoffer cooldown, Aadhaar gating, contact attempt log.
- Performance: every action is one row lock plus a few small writes; reads are by the indexes above; target API p95 under 150 ms.

## I.10 Testing Strategy

- **Unit:** corridor and rounds for every actor and boundary (equal, one paisa inside and outside), low-offer threshold, agreed price `MIN`, state machine rows including the new ones, idempotent offers, cooldown and open cap, listing-event cancellations, notification dedupe keys.
- **Integration (PostgreSQL):** full flow offer, counter, counter, accept; two buyers on one listing; two simultaneous first offers by one buyer create one negotiation; stale offer id after a counter; accept after expiry; cancel from each state; listing sold cancels negotiations; the partial unique indexes are enforced.
- **Controller:** statuses and envelopes, 404 for strangers, the Aadhaar gate.
- **Mobile:** sheet validation and the low-offer dialog, screen states for every `state` and `actions` combination, countdown from server time, realtime and polling updates, Hindi, 320 px and 200 percent text.

## I.11 As built (2026-11-17)

Built on branch `feature/US-017-price-negotiation` in `valuex-backend` and `valuex-mobile`; the plan is [US-017-Implementation-Plan.md](../US-Implementation-Plans/US-017-Implementation-Plan.md). Where the build differs from I.1 to I.10:

| # | Design | As built | Why |
|---|---|---|---|
| 1 | Migration `V37__negotiation_and_price_agreements.sql`; seeds all `NegotiationSetting` keys. | `V36__negotiation_and_price_agreements.sql` (next free number on `main`): the four tables of I.3 plus CHECKs on `state`, `party` and `status`, an index on `price_agreements (negotiation_id)`, and the seeds of the 8 keys this story uses (`NEGOTIATION_MAX_ROUNDS`, `NEGOTIATION_INACTIVITY_HOURS`, `NEGOTIATION_MAX_LIFETIME_DAYS`, `PRICE_LOCK_HOURS`, `NEGOTIATION_LOW_OFFER_PERCENT`, `NEGOTIATION_REOFFER_COOLDOWN_HOURS`, `NEGOTIATION_OPEN_PER_BUYER_MAX`, `OFFERS_PER_MIN`). `NegotiationSetting` and `PlatformSettingsService.negotiation()` are new. | Number taken by US-130 (V35); the warning and Buy Now keys belong to US-080 and US-068. |
| 2 | Entities with `@Version`. | Plain JDBC repositories and record rows, like the chat tables; `version` is raised by every update and the row lock (`FOR UPDATE`) serialises actions. | Matches the communication module. |
| 3 | `ListingContextPort` and a thread service call. | `negotiation.application.port.ListingFactsPort` (adapter `ListingFactsAdapter` in `listing`) and `NegotiationChatPort` (adapter `NegotiationChatAdapter` in `communication`: finds or creates the thread with its listing card, writes the offer cards). The listing page asks `communication.application.port.OfferAvailabilityPort` (adapter `OfferAvailabilityAdapter` in `negotiation`). | Keeps the module boundaries; no cycle between `communication` and `negotiation`. |
| 4 | Capability `offer` and `contact.negotiationId` (D.11 rows 4 and 5). | `offer` is available when the item has a price and is negotiable, the caller is Aadhaar verified and no other buyer's price reserves it; `RESERVED` is now produced. `ContactOptions` gained `negotiationId`, filled from the caller's open negotiation. | The offer is built. |
| 5 | Accept applies the exclusivity rule of Part J. | `PriceAgreementService.createFromOffer` takes the advisory lock, clears lapsed agreements (moving their negotiation to `NEGOTIATION_EXPIRED` through `EXPIRE_ACCEPTANCE`, so the buyer can offer again) and answers `ERROR_ALREADY_ACCEPTED` when another price reserves the item. Auto-reject of other buyers' offers and `OFFER_SUPERSEDED` were built later in US-076 (J.11 row 3). `reservedForOther` only reads, because the listing page calls it in a read-only transaction. | Plan gap G5; a write there made the listing page fail. |
| 6 | Validation codes answer 422 and conflicts 409. | As designed: `UnprocessableException` (422) for `ERROR_INVALID_OFFER` and `ERROR_INVALID_COUNTER` (details `min`, `max`) and `WARNING_LOW_OFFER`; `ConflictException` (409) for the rest, including `ERROR_NEGOTIATION_EXISTS` with `details.negotiationId`. A stranger or unknown id answers 404 `ERROR_NEGOTIATION_NOT_FOUND`. | As D.11 row 2 of E.11. |
| 7 | Events `negotiation.updated`, `agreement.updated`, `badge.updated`; push. | `NegotiationUpdatedEvent` (ids and kind only) drives `NegotiationRealtimeListener` (`negotiation.updated` to both people) and `NegotiationNotificationListener` (in-app notifications `OFFER_RECEIVED`, `OFFER_COUNTERED`, `OFFER_ACCEPTED`, `OFFER_REJECTED`, `OFFER_WITHDRAWN`, `NEGOTIATION_CANCELLED`, dedupe key `neg:{id}:{type}:{round}:{recipient}`; params `listingTitle`, `amount`). `badge.updated` and `OFFER_SUPERSEDED` came with US-076 (J.11); `agreement.updated` comes with US-018; `NEGOTIATION_EXPIRING`, `NEGOTIATION_EXPIRED` and `AGREEMENT_EXPIRED` came with US-080 (L.11); push with US-131. | Scope of this story. |
| 8 | `warnAt` in the response. | Always null in US-017; US-076 seeds `NEGOTIATION_WARNING_BEFORE_HOURS` and fills it (J.11 row 2). | Setting not seeded yet. |
| 9 | Cancellation listener on `ListingStatusChangedEvent`, `ListingDeletedEvent`, `UserStateChangedEvent`. | `NegotiationWorldEventListener` calls `NegotiationCancellationService` (row locks, price lock released, pending offer `CANCELLED`, neutral card, both people told) for `SOLD`, `REMOVED_BY_ADMIN`, `REJECTED`, `DEACTIVATED_BY_SELLER`, `EXPIRED`, deletion, and a non-active account. | As designed. |
| 10 | Mobile `features/negotiation` with a list screen, `offers_screen` and `negotiations_list_controller`. | Built: domain, repository, `NegotiationController`, `OfferSheet`, `CounterSheet`, `NegotiationScreen` (buyer and seller view from the same response), `OfferTimeline`, `ExpiryChip`, `PriceLockBanner`, offer cards in the thread (`SystemCard`), `View offer` on the listing page, the `/negotiations/:id` route and deep link, English and Hindi texts, Hindi notification texts. The list screen, the seller inbox and badges were built in US-076 (J.11 rows 6 to 8). The countdown rounds up to whole minutes. | Plan G6 (Option A). |
| 11 | Make Offer on the chat thread header; Proceed to checkout in the layout. | Neither is built. The thread already shows offer cards with `View offer` and the listing page has the button; the checkout control belongs to Sprint 5 (capabilities off, D10) and US-018. | Plan scope; reported as open items to the product owner. |
| 12 | Integration tests only for the database rules. | `NegotiationIntegrationTest` (Testcontainers) runs the full flow, two buyers, the price lock, stale and expired answers, cancel, a sold listing, concurrency and the constraints; 13 tests, passing. | Docker engine was available. |

---

# Part J - US-076: Seller Negotiation Management

**Story Points:** 5 | **Repos:** backend, mobile
**Dependency:** US-017
**Scope note (2026-10-25 update to the story):** For Real Estate the owner can mark the property Sold or Rented after an agreed price (US-118); that action is separate and unchanged.

## J.1 Story Overview

**As a** seller **I want** to manage buyer offers efficiently **so that** I can accept, reject or counter them quickly. An Offers list shows every pending offer with the buyer, item, offered and asking price and time; accepting one locks the price for 24 hours, rejects the others for the same item and tells the buyer.

### J.1.1 Edge Cases Covered

| Edge case | Handling |
|---|---|
| Several buyers offer at once | Listed together, soonest-to-expire first; each can be handled separately. |
| Seller accepts one offer while others are pending | The other open negotiations for that goods listing are rejected automatically (`SUPERSEDED`) and their buyers are told neutrally ("The seller accepted another offer"). |
| Seller tries to accept a second offer | `ERROR_ALREADY_ACCEPTED` while a price agreement is active for the listing. |
| Offer expires while the seller is reviewing it | The action fails with `ERROR_OFFER_EXPIRED`; the list refreshes and shows it as expired. |
| Buyer cancels before the seller responds | The offer closes as withdrawn; a later accept gets `ERROR_OFFER_NOT_CURRENT`. |
| Counter at the round cap | `WARNING_MAX_NEGOTIATIONS`; only accept and reject remain. |
| Counter outside the allowed range | `ERROR_INVALID_COUNTER` with the range. |
| Real Estate | Accepting does not lock the property or reject other offers (decision D7); the owner closes the deal with US-118 when it happens. |
| Agreement expires without checkout | The price lock ends (Part L), the listing is open to everyone again and the seller can accept another offer. |
| Seller deletes or sells the listing | Open offers are cancelled (Part I listener). |

## J.2 Scope

**In scope:** the seller's offers list and summary, the exclusivity rule, auto-reject of other offers, neutral notifications to the other buyers, profile badges, the seller screens (Offers, offer detail with Accept, Reject and Counter), the counter sheet.
**Out of scope:** the create, respond and cancel endpoints (Part I), expiry (Part L), analytics on offers, bulk actions.

## J.3 Data Model

No new table. The partial unique index `uq_price_agreements_active` and the open-negotiation index (I.3) provide the rules. One index is added for the seller's list:

```sql
CREATE INDEX idx_negotiations_seller_open ON negotiations (seller_id, expires_at)
    WHERE state IN ('SELLER_REVIEWING', 'BUYER_REVIEWING', 'OFFER_ACCEPTED');
```

## J.4 API Contract

```http
GET /api/v1/offers/received?status=PENDING|ACCEPTED|CLOSED|ALL&page=0&size=20
GET /api/v1/offers/received/summary
```

`status` defaults to `PENDING` (negotiations awaiting the seller's response), sorted by `expiresAt` ascending; `ACCEPTED` lists accepted offers with a live price lock; `CLOSED` lists the rest, newest first. Paging fields are `page`, `size`, `totalItems`, `hasNext`.

```json
{ "items": [ { "negotiationId": "n1...", "offerId": "o2...", "state": "SELLER_REVIEWING",
    "buyer": { "userId": "u1...", "displayName": "Ravi", "rating": null, "ratingCount": 0 },
    "listing": { "listingId": "a1...", "title": "Apple Watch", "thumbnailUrl": "https://...", "askingPrice": 14500 },
    "offeredPrice": 12000.00, "offeredAt": "2026-11-14T09:12:00Z", "round": 1,
    "expiresAt": "2026-11-16T09:12:00Z", "priceLockExpiresAt": null } ],
  "page": 0, "size": 20, "totalItems": 3, "hasNext": false, "serverTime": "2026-11-14T10:00:00Z" }
```
`summary`: `{ "pending": 3, "accepted": 1, "expiringSoon": 1 }` (`expiringSoon` counts offers inside the warning window).

The buyer's own list is `GET /api/v1/negotiations?role=BUYER` (Part I). Accept, reject and counter use the Part I endpoints.

## J.5 Backend Design

- **`OffersReceivedQuery`:** one query over `negotiations`, the latest `offers` row, and listing and user data through the ports, with `awaiting = SELLER` for `PENDING`; buyer ratings come from `SellerReputationPort` in one batch (null until the rating module exists, so the app shows "No ratings yet" and no number is invented).
- **Exclusivity on accept (goods)**, inside the Part I accept transaction:
  1. `pg_advisory_xact_lock(hashtext('agree:' || listingId))` serialises accepts and Buy Now on the listing.
  2. Expire stale rows first: `PriceAgreementService.expireDue(listingId)` marks any `ACTIVE` agreement of the listing whose `valid_until <= now()` as `EXPIRED` (and its negotiation as expired, exactly as the expiry job does in bulk). A **reserving** agreement is always `status = 'ACTIVE' AND valid_until > now()`, so the lateness of a job never blocks a sale. Then, if a reserving agreement exists that belongs to another negotiation or to Buy Now: `ERROR_ALREADY_ACCEPTED` (for the seller's accept) and nothing changes. (The unique index is the backstop if the lock were ever bypassed.)
  3. Create the agreement; then lock and reject every other negotiation of the listing in `SELLER_REVIEWING` or `BUYER_REVIEWING` (`REJECT_OFFER`, `closed_reason = SUPERSEDED`, their offers `REJECTED`) in the same transaction.
  4. After commit: `OFFER_ACCEPTED` to the accepted buyer; `OFFER_SUPERSEDED` to each other buyer ("The seller accepted another offer for {item}. You can make a new offer if it becomes available again"); a neutral `OFFER_EVENT` card in their threads; `negotiation.updated` for all; `badge.updated` for the seller.
- **Real Estate:** steps 1 to 3 are skipped; only the accepted negotiation changes state.
- **Counter corridor for the UI:** `counterRange` for the seller is `{min: last buyer offer + 0.01, max: current asking price}` and, at the round cap, null.
- **Badges:** `OffersBadgeProvider implements ProfileMenuBadgeProvider` (the existing profile hub port) returns `OFFERS_RECEIVED` (negotiations awaiting the seller) and `MY_OFFERS` (awaiting the buyer); the same sums travel in `badge.updated`.
- **Seller-initiated noise control:** the in-app notification for a new offer is not coalesced (each offer matters), but push is collapsed per negotiation with `collapse_key = neg:{id}`.

## J.6 Sequence Diagram

```mermaid
sequenceDiagram
    participant S as Seller app
    participant N as NegotiationService
    participant P as PriceAgreementService
    participant DB as PostgreSQL
    participant RT as Realtime, Notifications

    S->>N: POST /offers/{o}/accept
    N->>DB: lock negotiation, check turn and expiry
    N->>P: createFromOffer(listing, buyer, price)
    P->>DB: advisory lock on listing
    alt another agreement is active
        P-->>S: 409 ERROR_ALREADY_ACCEPTED
    else free
        P->>DB: INSERT agreement ACTIVE (valid 24 h)
        N->>DB: other open negotiations to OFFER_REJECTED (SUPERSEDED)
        N-->>S: 200 negotiation (accepted, price locked)
        N-->>RT: OFFER_ACCEPTED to buyer, OFFER_SUPERSEDED to the others
    end
```

## J.7 Mobile Design (valuex-mobile)

- **Entry points:** a new Profile > Activity row "Offers" with a badge (`ProfileMenuKeys.offersReceived`, `ProfileMenuKeys.myOffers`; keys appear only when the server sends them, as the existing badge model allows), the notification deep link, and the Offers tab inside the chat list when the user has offers.
- **`offers_screen.dart`** (`/offers`): two tabs, **Received** (as seller) and **Sent** (as buyer); filter chips Pending, Accepted, Closed; cards with the buyer's name and rating chip ("No ratings yet" when absent), the item thumbnail and title, "Offered ₹12,000 of ₹14,500", time, and an expiry countdown chip; Pending sorted by soonest expiry; empty, loading and error states with Retry; pull to refresh; realtime updates.
- **Offer detail** is the negotiation screen of Part I in the seller's role: three actions **Accept**, **Reject**, **Counter**. Accept asks for confirmation and explains that the price is locked for 24 hours and other offers on the item will be declined. Reject asks for confirmation. Counter opens a bottom sheet with a slider between the buyer's offer and the asking price (steps of ₹1) and a numeric field (up to two decimals) that stay in sync, the range text, and Send; at the round cap the sheet is replaced by a banner explaining that only Accept or Reject remain.
- **After accepting,** the screen shows "Price locked until {time}" and that the buyer can now check out (the checkout itself arrives in Sprint 5).
- **Strings and accessibility:** English and Hindi ARB entries, semantic labels on countdowns, slider semantics with the value spoken as rupees, 48 dp targets, no overflow at 200 percent text.

## J.8 Validation Rules & Error Codes

| Rule | Code | HTTP |
|---|---|---|
| Offer past its deadline | `ERROR_OFFER_EXPIRED`: "This offer has expired" (same condition as `ERROR_NEGOTIATION_EXPIRED`, shown with seller wording) | 409 |
| Another price is already accepted for the listing | `ERROR_ALREADY_ACCEPTED`: "You've already accepted another offer for this item" | 409 |
| Counter outside the range | `ERROR_INVALID_COUNTER`: "Counter offer must be between ₹X and ₹Y" | 422 |
| Round cap | `WARNING_MAX_NEGOTIATIONS`: "Maximum negotiation rounds reached" | 409 |
| Offer not the latest | `ERROR_OFFER_NOT_CURRENT` | 409 |
| Offers expire after 48 hours without a seller response | `NEGOTIATION_INACTIVITY_HOURS` (Part L) | - |
| Accepting one offer auto-rejects the others | goods only (decision D7) | - |
| Price locked after accepting | `PRICE_LOCK_HOURS` (24) | - |

## J.9 Security & NFR Notes

- The list is scoped to `seller_id = caller`; offer ids from other sellers return 404. Buyer data shown is the display name and rating only.
- The auto-reject message to other buyers does not say who won or at what price.
- The accept path is the only place two buyers can collide; it is serialised by the advisory lock and the unique index, and covered by a concurrent test.
- Performance: the list query is bounded by `idx_negotiations_seller_open`; page size at most 50; p95 under 200 ms.

## J.10 Testing Strategy

- **Unit:** accept with and without an existing agreement, auto-reject set (only open states of the same listing), property exception, counter corridor, badge counts, list filtering and sorting, expired-while-reviewing.
- **Integration (PostgreSQL):** three buyers offer, seller accepts one, the others become `OFFER_REJECTED`/`SUPERSEDED`; a second accept returns `ERROR_ALREADY_ACCEPTED`; two simultaneous accepts leave exactly one active agreement; lock expiry frees the listing; Real Estate acceptance leaves other negotiations open.
- **Mobile:** Received and Sent tabs, sort order, countdown chips, confirmation dialogs, counter sheet (slider and field stay in sync, range limits, cap banner), accessibility, Hindi, large text.

## J.11 As built (2026-11-18)

Built on branch `feature/US-076-seller-negotiation-management` in `valuex-backend` and `valuex-mobile`; the plan is [US-076-Implementation-Plan.md](../US-Implementation-Plans/US-076-Implementation-Plan.md). Where the build differs from J.1 to J.10:

| # | Design | As built | Why |
|---|---|---|---|
| 1 | `idx_negotiations_seller_open`; no other schema change. | `V37__offers_received.sql`: that index exactly as J.3, and the seed `NEGOTIATION_WARNING_BEFORE_HOURS = 24` (`ON CONFLICT DO NOTHING`). | The setting was to come with US-080; "expiring soon" needs it now (plan G4). |
| 2 | `warnAt` and `expiringSoon` use the warning window of US-080. | `NegotiationSetting.NEGOTIATION_WARNING_BEFORE_HOURS` (default 24, range 1 to 72, Admin managed). Cross-field rule: it must stay below `NEGOTIATION_INACTIVITY_HOURS`; if stored values break it, both return to their defaults and `settings.invalid{key=CROSS_FIELD}` is counted (like `DiscoverySettings`). `warnAt` in the negotiation response is `expiresAt` minus the window while an answer is awaited, otherwise null. US-080 now only adds the warning job. | Plan G4. |
| 3 | Exclusivity inside the accept transaction in the order advisory lock, expire stale rows, create the agreement, reject others. | Same steps, built as `NegotiationSupersedeService.supersedeOthers`, called after `PriceAgreementService.createFromOffer`, for goods only. It locks the open negotiations of the listing, rejects the pending offers of those in `SELLER_REVIEWING` or `BUYER_REVIEWING` (`REJECT_OFFER`, `closed_reason = SUPERSEDED`), leaves an `OFFER_ACCEPTED` one alone, writes a neutral `OFFER_SUPERSEDED` card and publishes a `NegotiationUpdatedEvent` of that kind (actor: the seller). **The listing advisory lock is now taken before the negotiation row lock** (`NegotiationService.lockListingOfGoods`, only for a participant and only for goods), because the winner then locks the other rows and two accepts taking row locks first would deadlock. | Concurrency; found while designing the integration test for two simultaneous accepts. |
| 4 | `OFFER_SUPERSEDED` text names the item and no price. | Notification event `OFFER_SUPERSEDED` ("Offer closed for {item}", "The seller accepted another offer for this item. You can make a new offer if it becomes available again"), in-app only, dedupe key `neg:{id}:OFFER_SUPERSEDED:{round}:{buyer}`, no `amount` parameter. The chat card carries `kind`, `negotiationId` and `round` only. | J.9: no winner and no price. |
| 5 | `GET /offers/received?status=PENDING\|ACCEPTED\|CLOSED\|ALL`. | As designed, with the item shape of J.4. `PENDING` lists negotiations in `SELLER_REVIEWING` and also `BUYER_REVIEWING` (offers still in play; the card says whose answer is awaited), soonest expiry first; `ACCEPTED` lists accepted prices that are still locked (always for a property); `CLOSED` the rest; `ALL` everything, newest first. An unknown `status` means `PENDING`; size is clamped to 1 to 50. An offer past its deadline that the expiry job has not closed yet stays listed with a past `expiresAt`, and the app shows it as expired. `summary.pending` counts `SELLER_REVIEWING` only (what needs the seller), `accepted` the locked ones, `expiringSoon` the pending ones that run out within `NEGOTIATION_WARNING_BEFORE_HOURS`. `buyer.rating` is null and `ratingCount` 0 (no rating module; `SellerReputationPort` is not used). | Plan G8; the pending list shows counters too so the seller sees the whole negotiation. |
| 6 | Badge keys `OFFERS_RECEIVED` and `MY_OFFERS`. | One key `OFFERS` (Sprint 1 LLD 8.3): negotiations waiting for the person, as seller in `SELLER_REVIEWING` and as buyer in `BUYER_REVIEWING`, not past their deadline (`OffersBadgeProvider`, two indexed counts). `badge.updated` carries `{offersAwaiting}` with the same number to both people after every negotiation event, after commit; `chatsUnread` is not sent (the app still reads it over REST). | Plan G3 and G7. |
| 7 | `ERROR_OFFER_EXPIRED` is the same condition as `ERROR_NEGOTIATION_EXPIRED`. | The seller gets `ERROR_OFFER_EXPIRED` ("This offer has expired"), the buyer keeps `ERROR_NEGOTIATION_EXPIRED`; both are in the app's list of answers that re-read the negotiation. | Plan G6. |
| 8 | Offers tab in the chat list. | Not built: the Offers row of the profile, the notification link and the offer cards in the thread are the entry points. | Plan G5. |
| 9 | Row "Offers" in Profile > Activity. | The app's Profile has the sections Buying, Selling and Account, so the row is the first one under **Selling**, with the badge from `offersBadgeProvider` (profile menu summary, then `badge.updated`). | The Activity group of 8.3 is not a section of the app. |
| 10 | Accept explains that the price is locked for 24 hours. | The confirmation says the price is locked for the buyer and the other offers will be declined (property: the other offers stay open); the lock end is shown on the screen after accepting. The number of hours is left out because `PRICE_LOCK_HOURS` is an Admin setting. After accepting, the seller sees "The buyer has been told and can now go to checkout" for goods. | Avoids a wrong number when the setting changes. |
| 11 | Sent tab. | Built from `GET /negotiations?role=BUYER` (`OPEN` for pending and accepted, `CLOSED` for closed) split in the app; a buyer holds at most `NEGOTIATION_OPEN_PER_BUYER_MAX` open negotiations, so the open list fits one page. | No second endpoint needed. |
| 12 | Counter sheet with a slider in steps of ₹1. | The slider moves in whole rupees between the rounded-in ends of the corridor and is not shown when the corridor holds no whole rupee; the field still takes paise. At the round cap the negotiation screen shows "This is the last round. You can only accept or decline." above the actions (the counter button is already gone). | Matches J.7; the server checks the corridor again. |

Tests: 5 new unit test classes and extensions of 6 existing ones on the backend, and 6 integration tests added to `NegotiationIntegrationTest` (three buyers, the race of two accepts, lock lapse, property, the list and summary, the badge); on mobile the Offers screen, controllers, badge, domain and repository, the counter slider, the accept confirmation and the profile row.

---

# Part K - US-018: Prevent Checkout Without Price Acceptance

**Story Points:** 3 | **Repos:** backend
**Dependency:** US-017
**Hand-off:** Cart and checkout are Sprint 5 stories (US-019 to US-021). This story delivers the server-side rule and the contract they must call (conflict C4).

## K.1 Story Overview

**As a** platform **I want** to prevent buyers from checking out unless the seller accepted the price **so that** transactions rest on mutual agreement. The rule is enforced in the backend, not only by a disabled button.

### K.1.1 Edge Cases Covered

| Edge case | Handling |
|---|---|
| Buyer bypasses the app and calls checkout directly | The guard answers from the database: no active agreement means no checkout (`ERROR_UNAUTHORIZED_CHECKOUT` or the more specific codes below). |
| Seller accepts but the buyer already left the page | The agreement lives on the server for 24 hours; the buyer gets `OFFER_ACCEPTED` and can return. |
| Acceptance expires before checkout | `ERROR_ACCEPTANCE_EXPIRED`; the buyer must negotiate again. Expiry is judged by `valid_until` on the server, even if the expiry job has not run yet. |
| A cart with several items in different states | A batch status endpoint returns one state per listing (Pending, Accepted, Expired, None). |
| Amount sent by the client differs from the agreed price | `ERROR_PRICE_CHANGED`. |
| Another buyer holds the agreement | `ERROR_ITEM_RESERVED`. |
| Listing price changed while a Buy Now reservation was active | The reservation was cancelled (Part M); the guard returns `ERROR_PRICE_CHANGED`. |
| Real Estate | `ERROR_CHECKOUT_NOT_APPLICABLE`. |

## K.2 Scope

**In scope:** `CheckoutPriceGuard`, the status endpoints, the statuses and error mapping, the consumption contract for Sprint 5, the `agreement` summary on the listing details `contact` block.
**Out of scope:** cart, checkout, payment and order creation (Sprint 5), the cart screen and its badges (Sprint 5), the negotiation actions (Part I).

## K.3 Data Model

No new table: the guard reads `price_agreements` and `negotiations` (I.3). Statuses visible to the app are derived:

| Status | Meaning |
|---|---|
| `NONE` | No negotiation, no agreement for this buyer and listing. |
| `PENDING` | An open negotiation is waiting for a response (`SELLER_REVIEWING` or `BUYER_REVIEWING`). |
| `ACCEPTED` | An `ACTIVE`, unexpired agreement belongs to this buyer. |
| `EXPIRED` | The buyer's latest agreement or negotiation ended as `EXPIRED` or `ACCEPTANCE_EXPIRED`. |
| `RESERVED` | An active agreement belongs to someone else. |

## K.4 API Contract

```http
GET  /api/v1/listings/{listingId}/price-agreement         -- the caller's status for one listing
POST /api/v1/price-agreements/status                      -- {listingIds: [..up to 20..]}; one status per listing
```
```json
{ "status": "ACCEPTED", "source": "OFFER", "agreedPrice": 13500.00, "validUntil": "2026-11-15T09:40:00Z",
  "negotiationId": "n1...", "serverTime": "2026-11-14T10:00:00Z" }
```

The listing details response (Part D) gains the same `agreement` object inside `contact`, so the page can show "Your offer was accepted: ₹13,500 until 9:40 am". The guard itself is not an HTTP endpoint; it is a Java interface that Sprint 5 calls inside its own transactions:

```java
public interface CheckoutPriceGuard {
    /** Returns the valid agreement for this buyer and listing, or throws one of the codes of K.8.
     *  Call it inside the order-creation transaction: it locks the agreement row. */
    PriceAgreementView requireValid(UUID buyerId, UUID listingId, BigDecimal expectedAmount);

    /** Called by order creation in the same transaction: ACTIVE to CONSUMED (exactly one row), negotiation to CONVERTED. */
    void markConsumed(UUID agreementId, UUID orderId);
}
```

## K.5 Backend Design

- **`CheckoutPriceGuard.requireValid`** must run in the same transaction as order creation. It locks the listing's `ACTIVE` agreement row (`SELECT ... FOR UPDATE`), and `markConsumed` is a conditional update (`UPDATE price_agreements SET status = 'CONSUMED', consumed_ref = :order WHERE id = :id AND status = 'ACTIVE' AND valid_until > now()`) that must change exactly one row. Two concurrent checkouts therefore serialise: the second fails with `ERROR_ITEM_RESERVED` (or `ERROR_ITEM_SOLD`), never creating a second order. It decides in this order:
  1. The listing is not Real Estate (`ERROR_CHECKOUT_NOT_APPLICABLE`) and is live (`ERROR_ITEM_UNAVAILABLE`).
  2. Find the listing's `ACTIVE` agreement. If it belongs to the caller: if `valid_until <= now()` it is treated as expired (`ERROR_ACCEPTANCE_EXPIRED`), else if `expectedAmount` does not equal `agreed_price` (`ERROR_PRICE_CHANGED`), else for a `BUY_NOW` agreement it re-reads the listing's current asking price under the same lock and compares it with `agreed_price` (`ERROR_PRICE_CHANGED`), so a price edit that committed a moment ago cannot be bypassed, and only then is the agreement returned. If it belongs to another buyer: `ERROR_ITEM_RESERVED`.
  3. No active agreement: if the caller's latest agreement ended with `PRICE_CHANGED`, `ERROR_PRICE_CHANGED`; if it ended `EXPIRED`, `ERROR_ACCEPTANCE_EXPIRED`; if the caller has an open negotiation, `ERROR_PRICE_NOT_ACCEPTED`; otherwise `ERROR_UNAUTHORIZED_CHECKOUT`.
- **`markConsumed`** sets the agreement `CONSUMED` with `consumed_ref`, ends the negotiation with `CONSUME_ACCEPTANCE` (`CONVERTED`), and is idempotent for the same order id. Sprint 5 is also responsible for moving the listing out of `PUBLISHED` (its own state transition, since the existing machine reaches `ORDER_CREATED` only through `OFFER_ACCEPTED`; Sprint 5 decides whether to add a direct `PUBLISHED -> ORDER_CREATED` row or to pass through `OFFER_ACCEPTED`).
- **Status endpoints** call the same lookups without throwing; the batch version is two queries for any number of ids (agreements and open negotiations by `listing_id IN (...) AND buyer_id = ?`). It is rate limited like details (`RATE_LIMIT_DETAILS_PER_MIN`).
- **Realtime:** agreement changes publish `agreement.updated` to the buyer, so Sprint 5's cart badge can update live.

## K.6 Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Sprint 5 checkout
    participant G as CheckoutPriceGuard
    participant DB as PostgreSQL

    C->>G: requireValid(buyer, listing, amount)
    G->>DB: active agreement for listing?
    alt none, open negotiation
        G-->>C: ERROR_PRICE_NOT_ACCEPTED
    else none, expired before
        G-->>C: ERROR_ACCEPTANCE_EXPIRED
    else none at all
        G-->>C: ERROR_UNAUTHORIZED_CHECKOUT
    else active but another buyer
        G-->>C: ERROR_ITEM_RESERVED
    else active, mine, valid, amount matches
        G-->>C: agreement view
        C->>G: markConsumed(agreement, order) in the order transaction
    end
```

## K.7 Mobile Design

- Sprint 4 builds the data side: `PriceAgreementStatus` model, `priceAgreementStatusProvider(listingId)` and a batch provider for Sprint 5's cart, plus the `agreement` display on the details page ("Offer accepted: price locked until ...") and on the negotiation screen (I.7).
- The cart item badge (Pending, Accepted, Expired) and the checkout button state belong to Sprint 5 (US-019); they will use the providers above and the `agreement.updated` event.
- Strings for the messages of K.8 are added now (English and Hindi) so Sprint 5 only consumes them.

## K.8 Validation Rules & Error Codes

| Rule | Code | HTTP |
|---|---|---|
| Open negotiation, seller has not accepted | `ERROR_PRICE_NOT_ACCEPTED`: "Seller hasn't accepted your offer yet" | 409 |
| Acceptance older than `PRICE_LOCK_HOURS` (24) | `ERROR_ACCEPTANCE_EXPIRED`: "Price acceptance expired. Please re-negotiate" | 409 |
| No negotiation or Buy Now agreement at all | `ERROR_UNAUTHORIZED_CHECKOUT`: "Cannot proceed without seller acceptance" | 403 |
| Client amount differs from the agreed price, or the asking price changed | `ERROR_PRICE_CHANGED`: "Price has changed. Please review" | 409 |
| Agreement belongs to another buyer | `ERROR_ITEM_RESERVED` | 409 |
| Real Estate | `ERROR_CHECKOUT_NOT_APPLICABLE` | 409 |
| Backend validation | mandatory: the rule is enforced in the guard, not only in the UI | - |

## K.9 Security & NFR Notes

- The guard never trusts a client-supplied price or status; it reads the database and compares amounts with `BigDecimal.compareTo`.
- Agreement data is scoped to the caller; the `RESERVED` status reveals only that the item is taken, never by whom or at what price.
- The guard adds two indexed lookups to checkout and stays well inside the checkout latency budget.

## K.10 Testing Strategy

- **Unit:** every row of the decision order, expiry by clock when the job has not run, amount mismatch, idempotent `markConsumed`, status derivation for each status.
- **Integration (PostgreSQL, fake clock):** accepted offer then valid checkout; no negotiation; open negotiation; expired agreement; another buyer's agreement; price changed after Buy Now; the batch endpoint with mixed states.
- **Concurrency:** two simultaneous `requireValid` plus `markConsumed` calls on one agreement produce exactly one consumption; a price edit committed just before checkout makes a Buy Now agreement fail with `ERROR_PRICE_CHANGED`; a stale `ACTIVE` agreement past `valid_until` neither blocks a new accept or Buy Now nor passes the guard.
- **Contract suite for Sprint 5:** a reusable test class (`CheckoutPriceGuardContractTest`) that the checkout story runs against its own endpoints, so the rule cannot be bypassed by a new path.

## K.11 As built (2026-11-18)

Built on branch `feature/US-018-checkout-price-guard` in `valuex-backend` (backend only); the plan is [US-018-Implementation-Plan.md](../US-Implementation-Plans/US-018-Implementation-Plan.md). Where the build differs from K.1 to K.10:

| # | Design | As built | Why |
|---|---|---|---|
| 1 | No new table. | No migration at all (latest stays `V38`). `PriceAgreementRow` gained `createdAt`, `endedReason` and `consumedRef`; `ClosedReason` gained `PRICE_CHANGED` (the end reason US-068 will write). | The columns existed since `V36`. |
| 2 | `requireValid` locks the active agreement row (`FOR UPDATE`). | Lock order is **the listing (advisory lock), then the negotiation row, then the agreement row** (`lockActive`), in a method that runs only inside the caller's transaction (`Propagation.MANDATORY`). `markConsumed` reads the agreement, locks the negotiation, then runs the conditional update. | `accept` (US-076) and the lock job (US-080) take the listing lock before any row lock, and `cancel` takes the negotiation row before the agreement row; the guard follows the same order, so none of them can deadlock (plan risk R1). Tested with a withdrawal racing a checkout. |
| 3 | A second concurrent checkout fails with `ERROR_ITEM_RESERVED` (or `ERROR_ITEM_SOLD`). | The second checkout sees the agreement as `CONSUMED` and gets `ERROR_ITEM_RESERVED`; there is no `ERROR_ITEM_SOLD`, and every not-live case is `ERROR_ITEM_UNAVAILABLE`. | Plan G3. |
| 4 | Step 3 of the order checks the buyer's latest agreement, then the open negotiation. | One resolver (`PriceAgreementResolver`) decides for the guard and for the status endpoints: an agreement that holds now (the buyer's `ACCEPTED`, someone else's `RESERVED`), then an offer still waiting (`PENDING`), then the newer of the buyer's last agreement and last negotiation tells why there is none (`EXPIRED`, `PRICE_CHANGED`, `CONSUMED`, `NONE`). An offer nobody answered in time, even before the expiry job ran, counts as expired, so the guard answers `ERROR_ACCEPTANCE_EXPIRED` for it. | The same rule in both places; the clock decides, never the job. A new negotiation after an old expired agreement shows as `PENDING`, not `EXPIRED`. |
| 5 | Status `RESERVED` for another buyer's agreement; precedence not stated. | Precedence `ACCEPTED`, `RESERVED`, `PENDING`, `EXPIRED`, `NONE`. A listing that is Real Estate (read from `negotiations.real_estate`) answers `NONE`. A listing that is no longer live answers `NONE` because its negotiations and agreements were cancelled by the listing listener (Part I). A price lock ended by a price change (`PRICE_CHANGED`) shows as `EXPIRED`; one used by an order shows as `NONE`. | Plan G4 and G5; no listing read is needed, so the details page pays two small queries. |
| 6 | `GET /listings/{listingId}/price-agreement` and `POST /price-agreements/status`. | As designed. The batch takes 1 to 20 ids (`400` otherwise), collapses duplicates, answers in request order, and runs two queries however many ids there are. Both are authenticated and share one limit with `RATE_LIMIT_DETAILS_PER_MIN` (key `rate:agreement-status:{user}`, fail-open like US-017). The listing details page uses the same status without the limit. | Plan G6 and G9. |
| 7 | The listing details `contact` gains `agreement`. | `contact.agreement` (`status`, `source`, `agreedPrice`, `validUntil`, `negotiationId`, `serverTime`) for every signed-in caller who is not the owner; null for the owner and for an unauthenticated read. Price and end are filled only for `ACCEPTED`. | |
| 8 | `agreement.updated` to the buyer. | Sent after commit to the buyer only, with `listingId`, `negotiationId`, `kind` (`CREATED`, `CANCELLED`, `CONSUMED`), `status` and `validUntil`, never an amount. The expiry of a price lock is not published on this event: US-080 announces it with `negotiation.updated` and the `AGREEMENT_EXPIRED` notification, and an app should refresh the status on both. | Plan G7; the expiry job was built before this story and already announces. |
| 9 | Buy Now price re-read under the lock. | Built and tested against seeded `BUY_NOW` rows; US-068 writes the real ones. The re-read goes through `ListingFactsPort` (a JPA read), so an order that loaded the listing entity earlier in the same transaction could see a stale price: Sprint 5 must call `requireValid` before it reads the listing (said in the Javadoc of `CheckoutPriceGuard`). | Plan G2. |
| 10 | Contract suite `CheckoutPriceGuardContractTest`. | An abstract Spring and PostgreSQL test with six cases (never negotiated, offer not answered, expired, another buyer's price, wrong amount, one order per price). The checkout story extends it and implements `placeOrder`; `CheckoutPriceGuardIntegrationTest` runs it against the guard itself. | |
| 11 | Mobile data layer and strings (K.7). | Not built in Sprint 4. **Closed by US-019 (2026-11-19):** the price agreement now reaches the app through the cart (`cart` capability with `NEGOTIATION_REQUIRED`, `agreement.updated` re-reads the cart, cart badge, status badges and texts in English and Hindi). The "Proceed to checkout" control exists but is disabled until US-021. **Closed by US-021 (2026-11-30):** it opens checkout (Sprint 5 LLD E.8). | Plan G1; Sprint 5 LLD A.8. |

**Open items for Sprint 5:** move the listing out of `PUBLISHED` in the order transaction (K.5, last bullet); call `requireValid` first and `markConsumed` in the order transaction; run the contract test against the new order endpoint.

---

# Part L - US-080: Auto-Expire Inactive Negotiations

**Story Points:** 3 | **Repos:** backend
**Dependency:** US-017
**Scope note (2026-10-25 update to the story):** Applies to Real Estate negotiations as well (US-118).

## L.1 Story Overview

**As a** platform **I want** to auto-expire inactive negotiations **so that** stale offers do not block transactions. After 48 hours without activity the negotiation expires, both people are told, nobody can act on the last offer, history is kept, and a new offer is possible.

### L.1.1 Edge Cases Covered

| Edge case | Handling |
|---|---|
| Buyer replies just before expiry | The response takes the row lock and checks `expires_at` at that instant; if it is not yet past, the action succeeds and the deadline moves. After the deadline, the action fails with `ERROR_NEGOTIATION_EXPIRED` even if the job has not run yet. |
| Seller was away | The warning 24 hours before expiry and the expiry notice both reach the person whose turn it was; they can start again with a new offer. |
| Many negotiations expire at once | The job works in batches with `FOR UPDATE SKIP LOCKED`; several instances do not collide. |
| User wants to restart | A new offer is allowed immediately after an expiry (no cooldown; the cooldown applies only after a rejection). |
| An accepted price that nobody used | Not the 48 hour rule: the price lock ends after `PRICE_LOCK_HOURS` (24) and the agreement expires (L.5). |
| A long chat but no price movement | Chat messages in the thread count as activity (decision D21) but the absolute `NEGOTIATION_MAX_LIFETIME_DAYS` (14) still ends it. |
| No automatic acceptance | Expiry never accepts a price. |
| Property negotiation | Same timers; an accepted property price has no lock and is kept until the listing closes. |

## L.2 Scope

**In scope:** the warning pass, the expiry pass, the price lock expiry pass, the activity bump from chat, notifications, history and metrics.
**Out of scope:** changing negotiation actions (Part I), seller reminders by SMS or email, an Admin screen for stuck negotiations.

## L.3 Data Model

Uses the columns of `negotiations` (`expires_at`, `warning_sent_at`, `max_lifetime_at`, `last_activity_at`, `closed_*`) and `price_agreements.valid_until`. One index serves the warning pass:

```sql
CREATE INDEX idx_negotiations_warning ON negotiations (expires_at)
    WHERE warning_sent_at IS NULL AND state IN ('SELLER_REVIEWING', 'BUYER_REVIEWING');
```

## L.4 API Contract

None. Visible effects are the existing `GET /negotiations/{id}` (`state = NEGOTIATION_EXPIRED`, `expiresAt`, `warnAt`), the `negotiation.updated` and `agreement.updated` events, and notifications.

## L.5 Backend Design

- **`NegotiationExpiryJob`** (every `valuex.negotiation.job.expiry-interval`, 60 s, in the style of `SuspendedAccountAutoLiftJob`):
  1. *Warning:* negotiations awaiting a response where `expires_at - NEGOTIATION_WARNING_BEFORE_HOURS <= now()` and `warning_sent_at IS NULL`, batch of `valuex.negotiation.job.batch-size` with `FOR UPDATE SKIP LOCKED`; send `NEGOTIATION_EXPIRING` ("Negotiation will expire in 24 hours. Please respond") to the party whose turn it is, set `warning_sent_at`.
  2. *Expiry:* negotiations in `SELLER_REVIEWING` or `BUYER_REVIEWING` with `expires_at <= now()` or `max_lifetime_at <= now()`: transition `EXPIRE` through the state machine (`NEGOTIATION_EXPIRED`, `closed_reason = EXPIRED`), the pending offer `EXPIRED`, a history row, an `OFFER_EVENT` card in the thread, `NEGOTIATION_EXPIRED` to both parties ("This negotiation has expired. Start a new offer"). The last offer can no longer be accepted or countered (the row is closed). History stays readable.
- **`AgreementExpiryJob`** (same schedule): `ACTIVE` agreements with `valid_until <= now()` become `EXPIRED` (`ended_reason = EXPIRED`); for source `OFFER` the negotiation moves `OFFER_ACCEPTED -> NEGOTIATION_EXPIRED` (`EXPIRE_ACCEPTANCE`, `closed_reason = ACCEPTANCE_EXPIRED`), both parties get `AGREEMENT_EXPIRED` ("Price acceptance expired. Please re-negotiate"), and the listing is browsable again at once: search hides a listing only while a reserving agreement exists (`ACTIVE` and `valid_until > now()`, M.5), so it reappears at `valid_until` even if the job runs a minute later; accept and Buy Now also clear stale rows themselves under the listing lock (`PriceAgreementService.expireDue`, J.5). Buy Now reservations expire silently in the app (the buyer sees the timer end) and in-app only.
- **Activity bump:** `NegotiationActivityListener` (a `BEFORE_COMMIT` listener of `ChatMessageCreatedEvent`, E.5) runs `UPDATE negotiations SET last_activity_at = now(), expires_at = LEAST(now() + :inactivity, max_lifetime_at), warning_sent_at = NULL WHERE thread_id = :t AND state IN ('SELLER_REVIEWING','BUYER_REVIEWING')`.
- **Idempotency and safety:** each pass is a small transaction per batch; a failed row is logged by id and skipped; re-running the job changes nothing that is already closed. The job reads its numbers from `PlatformSettingsService.negotiation()` on every pass, so an Admin change applies at the next run.
- **Metrics:** `negotiation.warned`, `negotiation.expired{reason}`, `agreement.expired{source}`, `negotiation.job.duration`.
- **A late reply** (after `expires_at` but before the job runs) is rejected with `ERROR_NEGOTIATION_EXPIRED` and the row is closed by the job within a minute; no reply can slip through, and nobody is blocked longer than one job interval.

## L.6 Sequence Diagram

```mermaid
sequenceDiagram
    participant J as NegotiationExpiryJob
    participant DB as PostgreSQL
    participant N as NegotiationService
    participant RT as Realtime, Notifications

    loop every 60 s
        J->>DB: select awaiting negotiations near expiry (SKIP LOCKED)
        J->>RT: NEGOTIATION_EXPIRING to the party whose turn it is
        J->>DB: select expired negotiations (SKIP LOCKED)
        J->>N: expire(negotiation) via state machine
        N->>DB: NEGOTIATION_EXPIRED, offer EXPIRED, history, chat card
        N->>RT: NEGOTIATION_EXPIRED to both, negotiation.updated
        J->>DB: expire ACTIVE agreements past valid_until
    end
```

## L.7 Mobile Design

- No new screen. The negotiation screen and Offers list show the **Expired** state with a "Make a new offer" action, an expiring banner ("Expires in 3 hours") driven by `expiresAt` and `serverTime`, and move expired items to Closed; push and in-app notifications deep link to the negotiation.
- Strings (English and Hindi): expiring, expired and price-expired messages and the new-offer action.

## L.8 Validation Rules & Error Codes

| Rule | Code | HTTP |
|---|---|---|
| Action on an expired negotiation | `ERROR_NEGOTIATION_EXPIRED`: "This negotiation has expired. Start a new offer" | 409 |
| Warning before expiry | `WARNING_EXPIRING_SOON`: "Negotiation will expire in 24 hours. Please respond" (notification text and app banner, not an HTTP error) | - |
| Timeout | `NEGOTIATION_INACTIVITY_HOURS` (48) from the last offer action or thread message, never beyond `NEGOTIATION_MAX_LIFETIME_DAYS` (14) | - |
| Warning time | `NEGOTIATION_WARNING_BEFORE_HOURS` (24), must be below the timeout | - |
| Expired negotiations | kept in history; a new negotiation is allowed at once; no automatic acceptance | - |

## L.9 Security & NFR Notes

- Jobs run as the system actor (`actor_id` null in history); they never read message text.
- `SKIP LOCKED` batches make the jobs safe on several instances without an external lock service; the partial indexes keep each pass cheap even with millions of closed rows.
- Retention of negotiation rows after closure is not decided here (O10); they are small and are kept until the archival policy of Sprint 10 (US-127 style) is agreed.

## L.10 Testing Strategy

- **Unit:** time maths for warning, expiry, lifetime cap and agreement expiry with a fake clock; activity bump; notification recipient is the party whose turn it is; no warning twice.
- **Integration (PostgreSQL):** warn then expire a negotiation, reply just before the deadline succeeds and just after fails, two job instances do not double-process, chat message extends the deadline but not past the lifetime, agreement expiry frees the listing and the seller can accept another offer, restart allowed after expiry, property negotiation expires without lock effects.
- **Setting change:** a changed `NEGOTIATION_INACTIVITY_HOURS` applies at the next pass; an invalid value falls back to 48.

## L.11 As built (2026-11-18)

Built on branch `feature/US-080-auto-expire-negotiations` in `valuex-backend` (backend only); the plan is [US-080-Implementation-Plan.md](../US-Implementation-Plans/US-080-Implementation-Plan.md). Where the build differs from L.1 to L.10:

| # | Design | As built | Why |
|---|---|---|---|
| 1 | `idx_negotiations_warning` only. | `V38__negotiation_warning_index.sql` with that index exactly as L.3 (V37 was taken by US-076). The seed of `NEGOTIATION_WARNING_BEFORE_HOURS` already came with US-076 (J.11 row 2). The provisional number of Part M's migration moves on (next free number at its branch time). | Flyway numbering. |
| 2 | Warning and expiry passes select a batch `FOR UPDATE SKIP LOCKED`. | A batch of ids is read without a lock; then **each negotiation is locked in its own transaction together with the check that it is still due** (`lockWarnDue`, `lockExpiryDue`: `... AND <due condition> FOR UPDATE SKIP LOCKED`). A person who is acting on the row, or another instance doing the same step, makes the job skip it and the next run looks again; a reply that moved the deadline wins. | Locks of a batch select end with that transaction, so per-row locking is what actually keeps two instances apart. |
| 3 | Jobs: `NegotiationExpiryJob` and `AgreementExpiryJob`, 60 s, `valuex.negotiation.job.expiry-interval`. | Both as `@Scheduled(fixedDelayString)` on `valuex.negotiation.job.expiry-interval-ms` (60000), with `batch-size` (100) and a new `max-batches-per-run` (20) so one run cannot go on for ever; `ExpiryBatches.drain` runs a pass in batches, skips and logs a row that fails, and stops at a short batch, a batch without progress or the cap. `NegotiationExpiryService` holds the per-row steps (`warn`, `expire`), `NegotiationTransitions.expire` is the new state change (pending offer `EXPIRED`, history with a null actor, `closed_reason EXPIRED`). | Same behaviour as designed, split for testing. |
| 4 | Warning for negotiations with `expires_at - window <= now()`. | Also requires `expires_at > now()`: a negotiation already past its end is expired, not warned. `warning_sent_at` is set in the same transaction as the event. | Nobody is told "will expire in 24 hours" about something that has expired. |
| 5 | The warning goes to the party whose turn it is. | Same: `NegotiationNotificationListener.recipients` returns only the awaiting person for `NEGOTIATION_EXPIRING` (nobody if the state changed in between). Its dedupe key is `neg:{id}:NEGOTIATION_EXPIRING:t{expires_at epoch}:{recipient}` instead of the round, so a warning for the new end after a chat message is not taken for the old one. `params.hours` and the English text name the configured window ("in 24 hours", "in 1 hour"). | Plan G2 and G4. |
| 6 | Activity bump: `UPDATE ... WHERE thread_id = :t AND state IN (...)`. | `NegotiationActivityListener` (`BEFORE_COMMIT` on `ChatMessageCreatedEvent`) calls `NegotiationRepository.bumpActivity`, with the extra guards `expires_at > now()` and `max_lifetime_at > now()`: a message never revives a negotiation that is already past its end but not yet closed by the job (L.1.1: after the deadline an action fails). System cards written by the negotiation code publish no such event, so they do not count. | Plan G3. |
| 7 | `AgreementExpiryJob` ends `ACTIVE` agreements past `valid_until`. | Per listing: `PriceAgreementService.expireDueOnListing` takes the **listing advisory lock first**, then locks each negotiation row (the order of the accept in J.5, so no deadlock), moves `OFFER_ACCEPTED` to `NEGOTIATION_EXPIRED` (`EXPIRE_ACCEPTANCE`) and ends all due agreements (`BUY_NOW` rows silently, no notification). The existing lazy clean-up on accept (`expireDue`) is the same code and now also announces, so the buyer is told whichever path ends the lock. | One code path, one announcement. |
| 8 | Notifications `NEGOTIATION_EXPIRING`, `NEGOTIATION_EXPIRED`, `AGREEMENT_EXPIRED` and a card. | `NegotiationExpiryAnnouncer` writes the neutral card (`kind`, `negotiationId`, `round`, no price; none for the warning) and publishes `NegotiationUpdatedEvent` with a null actor (both people are told). The three kinds are new `NegotiationEventKind` values. The realtime listener sends `negotiation.updated` for all of them and `badge.updated` for all but the warning (no count changes). Push comes with US-131. | |
| 9 | Metrics `negotiation.warned`, `negotiation.expired{reason}`, `agreement.expired{source}`, `negotiation.job.duration`. | As designed; `reason` is `INACTIVITY` or `MAX_LIFETIME`, the duration timer is tagged `job=negotiation` or `job=agreement`. | |
| 10 | Real Estate: same timers. | An awaiting property negotiation expires like goods. An accepted one has no agreement row and is not an awaiting state, so no job touches it (it stays until the listing closes, plan G5). | |
| 11 | Mobile strings and the "Make a new offer" action (L.7). | **Not built** (this story is backend only): the app shows the server's English title for the three new notification types and the generic card until the follow-up adds the Hindi and English texts, the system card kinds and the button. | Plan G6. |

Tests: unit tests for `NegotiationExpiryService`, `NegotiationExpiryJob`, `AgreementExpiryJob`, `ExpiryBatches`, `NegotiationExpiryAnnouncer` and `NegotiationActivityListener`, and extensions of `NegotiationTransitionsTest`, `PriceAgreementServiceTest`, `NegotiationNotificationListenerTest` and `NegotiationRealtimeListenerTest`; `NegotiationExpiryIntegrationTest` on PostgreSQL (warning once and to the right person, expiry with notifications and card, a reply just before and just after the deadline, chat activity and the lifetime cap, 25 expiring at once, two instances at once, property negotiations, a changed warning window, the price lock job with another accept at the same time). The test profile sets the job interval to one hour so a background run cannot change test data.

---

# Part M - US-068: Direct Buy Now Flow

**Story Points:** 5 | **Repos:** backend, mobile
**Dependency:** US-012; shares the price agreement of Part I
**Scope note (2026-10-25 update to the story):** Not available for Real Estate (no purchase flow, US-118). Delivery follows category eligibility (US-122, Sprint 5/6).

## M.1 Story Overview

**As a** buyer **I want** to purchase an item immediately at the listed price **so that** I can skip negotiation. Buy Now reserves the item for the buyer for 15 minutes at the asking price and hands over to checkout. A seller can switch Buy Now off per listing, which leaves Make Offer as the only way to buy.

### M.1.1 Edge Cases Covered

| Edge case | Handling |
|---|---|
| Item sold to someone else while this buyer checks out | The reservation is exclusive, so a second buyer is refused (`ERROR_ITEM_RESERVED`); if the listing is already sold or gone: `ERROR_ITEM_SOLD`. |
| Seller changes the price during checkout | The reservation is cancelled when the price changes (`ended_reason = PRICE_CHANGED`) and checkout returns `ERROR_PRICE_CHANGED`; the buyer reviews the new price and taps Buy Now again. |
| Buyer wants to negotiate after tapping Buy Now | The buyer releases the reservation (Cancel) and makes an offer; an offer is refused only if someone else holds the item. |
| Buyer has an open, unanswered offer and taps Buy Now | The open negotiation is cancelled (`REPLACED_BY_BUY_NOW`) so two prices do not compete. |
| Buyer already holds an accepted price | Buy Now returns the existing agreement (the lower accepted price) instead of a new one. |
| Multiple buyers tap Buy Now together | The advisory lock and the unique index let exactly one succeed. |
| Seller disabled Buy Now | `ERROR_BUY_NOW_DISABLED`: "Seller requires price negotiation for this item". |
| Seller disables Buy Now and has no negotiation allowed | The seller cannot save a goods listing with neither Buy Now nor negotiation (`ERROR_NO_PURCHASE_OPTION`, decision D11). |
| Reservation hoarding | `BUY_NOW_PER_HOUR` (10) per buyer, 15-minute expiry, Aadhaar gating. |
| Real Estate | `ERROR_BUY_NOW_NOT_APPLICABLE`. |
| Quantity above 1 | The MVP reserves the whole listing for one buyer (O14); stock handling is for Sprint 5. |
| Checkout not yet built | The `buyNow` capability stays `COMING_SOON` and the endpoint answers `ERROR_CHECKOUT_UNAVAILABLE` while `valuex.checkout.enabled` is false (decision D10). |

## M.2 Scope

**In scope:** the `buy_now_enabled` listing field with the seller's switch (listing create and edit, backend and mobile), the Buy Now endpoint, the 15-minute reservation through `price_agreements`, release and expiry, the price-change cancellation, hiding reserved listings from search, the capability rules, the reservation timer widget.
**Out of scope:** the cart, checkout, payment and order (Sprint 5), stock or quantity handling, a seller approval step, Buy Now analytics.

## M.3 Data Model

Migration `V39__buy_now.sql` (built as `V39`; see M.11 row 1):

```sql
ALTER TABLE listings ADD COLUMN buy_now_enabled BOOLEAN NOT NULL DEFAULT TRUE;

INSERT INTO platform_settings (setting_key, setting_value) VALUES
    ('BUY_NOW_RESERVATION_MINUTES', '15'),
    ('BUY_NOW_PER_HOUR', '10')
ON CONFLICT (setting_key) DO NOTHING;
```

Existing listings get `TRUE`, so nothing changes for them. `buy_now_enabled` is an ordinary common field: it is not a moderation-triggering change (a minor field in the edit history), it is returned to the owner in the draft and My Listings responses, and it never appears in the search index. The reservation itself is a `price_agreements` row with `source = 'BUY_NOW'` (I.3). `BUY_NOW_PER_HOUR` is added to `NegotiationSetting` (range 1 to 60).

## M.4 API Contract

```http
POST   /api/v1/listings/{listingId}/buy-now     -- {expectedPrice, clientRequestId}; 201 (200 when the caller already holds one)
DELETE /api/v1/price-agreements/{agreementId}   -- the buyer releases their reservation or accepted price; 204, idempotent
PATCH  /api/v1/listings/{listingId}             -- the existing draft and live-edit endpoint (ListingController, confirmRemoderation unchanged); the body gains "buyNowEnabled": true|false
```
```json
{ "agreementId": "p1...", "source": "BUY_NOW", "agreedPrice": 14500.00,
  "validUntil": "2026-11-14T10:15:00Z", "serverTime": "2026-11-14T10:00:00Z" }
```

`POST .../buy-now` requires an Aadhaar-verified caller (`@RequiresIdentityVerification`, decision D9). The owner's draft and My Listings responses gain `buyNowEnabled`. The public details response keeps the `capabilities.buyNow` object of Part D.

## M.5 Backend Design

- **`BuyNowService.start`** (`@Transactional`): `ContactGuard.require(BUY_NOW, ...)`; `valuex.checkout.enabled` (`ERROR_CHECKOUT_UNAVAILABLE`); listing live (`ERROR_ITEM_SOLD` when it is sold, otherwise `ERROR_LISTING_NOT_AVAILABLE`); not Real Estate (`ERROR_BUY_NOW_NOT_APPLICABLE`); `buy_now_enabled` (`ERROR_BUY_NOW_DISABLED`); price present; `expectedPrice` equals the current asking price (`ERROR_PRICE_CHANGED`); rate limit `BUY_NOW_PER_HOUR`; then `pg_advisory_xact_lock(hashtext('agree:' || listingId))` and:
  - first `PriceAgreementService.expireDue(listingId)` (J.5) clears any agreement whose `valid_until` has passed, so a late job never blocks a buyer; then
  - a reserving agreement (`ACTIVE` and `valid_until > now()`) of the same buyer is returned unchanged (200);
  - a reserving agreement of another buyer gives `ERROR_ITEM_RESERVED`;
  - otherwise insert the agreement (`BUY_NOW`, asking price, `valid_until = now + BUY_NOW_RESERVATION_MINUTES`), cancel the buyer's own open negotiation on this listing (`CANCEL`, `REPLACED_BY_BUY_NOW`), and publish `agreement.updated`.
- **Release:** `DELETE /price-agreements/{id}` by its buyer sets `CANCELLED` (`CANCELLED_BY_BUYER`); for an `OFFER` agreement it also cancels the negotiation. Expiry of a Buy Now reservation is handled by `AgreementExpiryJob` (Part L).
- **Price change during a reservation:** the cancellation is synchronous, because an asynchronous one could let checkout consume the old price in the gap. In the transaction that saves a changed asking price, `ListingEditService` publishes `ListingEditedEvent` and a `BEFORE_COMMIT` listener in the negotiation module calls `PriceAgreementService.cancelBuyNowForPriceChange(listingId)` under the same listing advisory lock, so listing code does not depend on negotiation code. Active `BUY_NOW` agreements become `CANCELLED` (`ended_reason = PRICE_CHANGED`) before the new price becomes visible, and the buyer is told in-app after commit. (If the existing code publishes the event outside the edit transaction, this story moves the publish inside it.) Checkout also re-checks the price under the lock (K.5). `OFFER` agreements are unaffected (a negotiated price stands; the agreed price was already fixed at acceptance as the lower of the offer and the asking price).
- **Seller switch:** `buyNowEnabled` is added to the listing edit request (`PATCH /api/v1/listings/{listingId}`, handled by `ListingEditService`). Rule for goods: `negotiable` or `buyNowEnabled` must be true (`ERROR_NO_PURCHASE_OPTION`, decision D11). Turning Buy Now off does not cancel an existing reservation; it simply stops new ones.
- **Capabilities (`OfferEligibilityService`):** `buyNow` and `cart` are `NOT_APPLICABLE` for Real Estate; `DISABLED_BY_SELLER` when `buy_now_enabled` is false (`cart` is unaffected); `RESERVED` when another buyer's agreement is active; `IDENTITY_REQUIRED` for an unverified caller; `COMING_SOON` while `valuex.checkout.enabled` is false; otherwise available.
- **Hiding reserved listings from search (decision D22).** A new method `ListingIndexSourcePort.retainBrowsable(ids)` returns the live listings that have no `ACTIVE` agreement with `valid_until > now()`; `ListingEligibilityFilter.retainBrowsable` calls it, and only `ListingSearchService` (search, Home and seller listings) uses it. `retainLive` is unchanged on purpose: `SearchReconciliationJob`, saved listings and saved-search alerts rely on it to decide index membership, and removing a reserved listing from the index would require a reindex when the reservation ends. Reserved listings therefore stay in the index and the details page; they are only filtered out of result pages, using the same drop-and-keep-total behaviour that search already has for non-live hits. No index mapping change is needed.
- **Checkout hand-over:** Sprint 5 calls `CheckoutPriceGuard.requireValid` with the agreement (Part K) and `markConsumed` when the order is created.

## M.6 Sequence Diagram

```mermaid
sequenceDiagram
    participant B as Buyer app
    participant S as BuyNowService
    participant DB as PostgreSQL
    participant RT as Realtime
    participant J as AgreementExpiryJob

    B->>S: POST /listings/{id}/buy-now {expectedPrice}
    S->>DB: guard, checks, advisory lock on listing
    alt another buyer holds it
        S-->>B: 409 ERROR_ITEM_RESERVED
    else free
        S->>DB: INSERT agreement BUY_NOW ACTIVE (15 min)
        S->>DB: cancel the buyer's open negotiation (if any)
        S-->>B: 201 agreement {validUntil}
        S-->>RT: agreement.updated
        Note over B: Sprint 5 checkout runs inside the window
    end
    J->>DB: reservation past valid_until becomes EXPIRED
    Note over DB: the listing shows in search again
```

## M.7 Mobile Design (valuex-mobile)

- **Seller switch.** In the sell and edit price section, an **Allow Buy Now** switch (default on) with helper text ("Buyers can purchase at your asking price without negotiating") and a validation message when both it and "Price negotiable" are off. It is a normal field of the existing details form, included in the draft, live-edit and preview models, with ARB strings in English and Hindi and tests for the form states.
- **Buyer action.** `ListingActions` shows **Buy Now** when `capabilities.buyNow.available` is true. Tapping calls `POST /buy-now` with the displayed price; success navigates to the checkout route that Sprint 5 adds; errors map to messages (`ERROR_PRICE_CHANGED` refreshes the page and asks the buyer to review the new price). Until Sprint 5 the capability is `COMING_SOON`, so the button stays disabled as today (decision D10).
- **Reservation timer.** A shared `ReservationTimer` widget (countdown from `validUntil` and `serverTime`, announced at intervals, turns to the warning colour in the last minute) is built here for the checkout header of US-068 and used by Sprint 5; it has widget tests now.
- **Disabled reasons** show as a short caption under the button when `DISABLED_BY_SELLER` ("Seller requires price negotiation for this item") or `RESERVED` ("Someone else is checking out this item. Try again in a few minutes"); `Make Offer` remains the alternative.
- Layout stays within the Soft Luxe action bar; 48 dp targets; 200 percent text; no new colours.

## M.8 Validation Rules & Error Codes

| Rule | Code | HTTP |
|---|---|---|
| Item sold or gone | `ERROR_ITEM_SOLD`: "This item is no longer available" | 409 |
| Reserved by another buyer | `ERROR_ITEM_RESERVED` | 409 |
| Price changed since the buyer saw it | `ERROR_PRICE_CHANGED`: "Price has changed. Please review" | 409 |
| Seller turned Buy Now off | `ERROR_BUY_NOW_DISABLED`: "Seller requires price negotiation for this item" | 409 |
| Real Estate | `ERROR_BUY_NOW_NOT_APPLICABLE` | 409 |
| Checkout not enabled yet | `ERROR_CHECKOUT_UNAVAILABLE` | 503 |
| Goods listing with neither Buy Now nor negotiation | `ERROR_NO_PURCHASE_OPTION` (on listing save) | 422 |
| Not Aadhaar verified | `AADHAAR_VERIFICATION_REQUIRED` (existing) | 403 |
| Too many reservations | `RATE_LIMIT_EXCEEDED` | 429 |
| Buy Now price | the asking price at that moment (no negotiation) | - |
| Reservation | `BUY_NOW_RESERVATION_MINUTES` (15) | - |
| Escrow | Buy Now follows the same escrow flow in Sprint 5 | - |

## M.9 Security & NFR Notes

- The price is never taken from the client: `expectedPrice` is only a check against the server's current price. The agreed price is the server's.
- Exclusivity is enforced by the advisory lock and the partial unique index; reservations are bounded in time and number per buyer, and require a verified identity, so inventory cannot be hoarded cheaply.
- A cancelled or expired reservation always frees the item; there is no state where only an Admin can free it.
- Performance: one advisory lock and one insert; the search filter adds one indexed `NOT EXISTS` to a page of at most 50 ids.

## M.10 Testing Strategy

- **Unit:** each refusal in M.5 in order, idempotent repeat by the same buyer, existing lower `OFFER` agreement returned, own open negotiation replaced, price-change cancellation, purchase-option rule, capability reasons, `retainBrowsable` versus `retainLive`.
- **Integration (PostgreSQL):** two buyers racing (exactly one agreement), expiry frees the listing and search shows it again, a reserved listing is hidden from search but still opens in details, `retainLive` consumers (reconciliation, saved listings) are unaffected, listing edit with a new price cancels the reservation, the seller switch round trips through draft, edit and My Listings.
- **Controller:** statuses and envelopes, the checkout-disabled flag, Aadhaar gate.
- **Mobile:** switch and validation, button states per capability reason, error mapping, `ReservationTimer`, Hindi and large text.

## M.11 As built (2026-11-18)

Built on branch `feature/US-068-direct-buy-now` in `valuex-backend` and `valuex-mobile`; the plan is [US-068-Implementation-Plan.md](../US-Implementation-Plans/US-068-Implementation-Plan.md). Where the build differs from M.1 to M.10:

| # | Design | As built | Why |
|---|---|---|---|
| 1 | Migration `V38__buy_now.sql` (provisional). | `V39__buy_now.sql` with the SQL of M.3 exactly (V38 was taken by US-080). `BUY_NOW_RESERVATION_MINUTES` (default 15, range 5 to 60) and `BUY_NOW_PER_HOUR` (10, range 1 to 60) are `NegotiationSetting` keys. | Flyway numbering; ranges as in section 1.6. |
| 2 | `valuex.checkout.enabled`. | `ValuexProperties.CheckoutSettings.enabled`, environment `CHECKOUT_ENABLED`, default **false**. Off: the capability is `COMING_SOON` and the endpoint answers 503 `ERROR_CHECKOUT_UNAVAILABLE` before anything else. Everything else (the seller switch, `DISABLED_BY_SELLER`, `RESERVED`, search hiding, the price-change cancellation) works with the flag off. | Decision D10; the product owner confirmed shipping it dark (plan G2). |
| 3 | `BuyNowService.start` checks in the order of M.5, then takes the listing lock. | Order: checkout flag; **the listing advisory lock**; the listing facts; sold (`ERROR_ITEM_SOLD`); `ContactGuard.require(BUY_NOW)`; Real Estate; switch off or no price; `expectedPrice` (compared by value, so `4500.5` equals `4500.50`); `BUY_NOW_PER_HOUR`; stale agreements cleared; the holder (the same buyer's reservation or accepted price is returned with 200, another buyer's gives `ERROR_ITEM_RESERVED`); the buyer's own open negotiation withdrawn; insert. The sold check comes before the guard because the guard answers a not-live listing with `ERROR_LISTING_NOT_AVAILABLE`. | The price edit takes the same lock before it commits (row 6), so a price change cannot slip between the price check and the reservation. Only `SOLD` gives `ERROR_ITEM_SOLD`; every other not-live state gives `ERROR_LISTING_NOT_AVAILABLE` (plan G4). |
| 4 | Refusal texts of M.8. | The three texts of the user story are used as written: "This item is no longer available", "Price has changed. Please review" (details `currentPrice`) and "Seller requires price negotiation for this item". The app shows the same words in English and in Hindi. | The story names the texts. |
| 5 | The buyer's own open negotiation is cancelled (`CANCEL`, `REPLACED_BY_BUY_NOW`). | `NegotiationService.withdrawForBuyNow` does it as a withdrawal: the offer is cancelled, `closed_reason` `REPLACED_BY_BUY_NOW`, a withdrawn card in the thread, the seller notified ("Offer withdrawn") and an `OFFER_WITHDRAWN` event. A negotiation already `OFFER_ACCEPTED` is left alone because its agreement is returned in row 3. | The seller must not be left with a card that waits for an answer. |
| 6 | The cancellation on a price change; the buyer is told in-app after commit. | `BuyNowPriceChangeListener` (`BEFORE_COMMIT` on `ListingEditedEvent`, only when `price` is among the changed fields) calls `PriceAgreementService.cancelBuyNowForPriceChange` under the listing lock. `ListingEditService` already publishes the event inside the edit transaction, so no publish moved. The agreement becomes `CANCELLED`, `ended_reason` `PRICE_CHANGED`; the event is `AgreementUpdatedEvent` of the new kind `PRICE_CHANGED` (the realtime listener of K.11 sends `kind` `PRICE_CHANGED`, `status` `NONE`); `BuyNowNotificationListener` (after commit) sends the in-app notification `BUY_NOW_PRICE_CHANGED` ("Price changed for {item}" / "Please review the new price", dedupe `agr:{id}:PRICE_CHANGED`, deep link `/listings/{id}`). A negotiated `OFFER` price stands. | Plan G3. A rolled-back edit keeps the reservation (integration test). |
| 7 | Release sets `CANCELLED` (`CANCELLED_BY_BUYER`). | `DELETE /price-agreements/{id}`: a Buy Now reservation becomes `CANCELLED` with `ended_reason` `RELEASED_BY_BUYER` (new `ClosedReason`) and `agreement.updated` `CANCELLED` is sent; an accepted offer is withdrawn through `NegotiationService.cancel`. Repeating it, or releasing an agreement that already ended, answers 204; an unknown agreement or another buyer's answers 404 `ERROR_AGREEMENT_NOT_FOUND`. | The reason names who did it. |
| 8 | Seller switch in the edit request; goods only. | `Listing.buyNowEnabled` (default `true`). It is applied and checked only where the form shows "negotiable" (goods); a request that leaves it out keeps the stored value (older apps); both off gives 422 `ERROR_NO_PURCHASE_OPTION`. `buyNowEnabled` is part of the scalar values of the edit history, so a switch-only edit is a minor edit (no new review) and is recorded. `ListingDraftResponse` (draft, edit, preview and My Listings) carries it. | Plan G6. |
| 9 | Capabilities in `OfferEligibilityService`. | In `ContactEligibilityService` through the existing `ContactCapabilityPort`: `ContactOptions` gained `buyNow` and `Subject` gained `buyNowEnabled`. Order: `DISABLED_BY_SELLER` (switch off or no price), `IDENTITY_REQUIRED`, `RESERVED`, `COMING_SOON` (flag off), available. `PublicListingService` makes `buyNow` `NOT_APPLICABLE` for Real Estate; `cart` stays `COMING_SOON`. | One place decides every contact capability. |
| 10 | `agreement.updated` to be built. | Built by US-018 (K.11 row 8) and reused: `CREATED` on start, `CANCELLED` on release, `PRICE_CHANGED` on a price change. Expiry publishes nothing (as in K.11). `PriceAgreementRepository.insert` takes the `source`. | Plan G8. |
| 11 | Search hides held listings. | `ListingIndexSourcePort.retainBrowsable`, `ListingEligibilityFilter.retainBrowsable`, used only by `ListingSearchService.liveHits`. The SQL is one `NOT EXISTS` on an `ACTIVE` agreement with `valid_until > now()`, so it hides a listing held by **any** active agreement (a Buy Now or an accepted offer). `retainLive` is unchanged. | A listing that cannot be bought now should not be offered. |
| 12 | `BUY_NOW_PER_HOUR` through the rate limiter. | `NegotiationRateLimiter.allowBuyNow` (key `rate:buy-now:{userId}`, a one-hour window; allowed when Redis is down, with a warning) next to the `ContactGuard` limits of the `BUY_NOW` channel. | Plan G5. |
| 13 | A seller accepting while a Buy Now is held. | `PriceAgreementService.createFromOffer` keeps `ERROR_ALREADY_ACCEPTED` ("This item is reserved for another buyer right now") when **another** buyer holds the item. **Fixed 2026-11-24:** when the hold is the **same buyer's** own Buy Now (or earlier price), it is cancelled with `ended_reason = REPLACED_BY_OFFER` and the offer's agreement is created in its place. Before the fix the buyer's own hold refused the seller's accept, although the buyer saw "Waiting for the seller". | Plan G7; bug found on the dev phones (Lenskart Blue Hard Case). |
| 14 | Mobile (M.7). | Seller switch **Allow Buy Now** in the price section (draft, live-edit and preview models; "Buy Now on" in the preview; both off blocks Continue with the rule text); `ListingActions` Buy Now calls `BuyNowLauncher` (one request at a time) through `BuyNowRepository`, with the refusal texts, the page read again when what the buyer saw is no longer true; the caption of `DISABLED_BY_SELLER`; `ReservationTimer` in `core/widgets` (server clock, last-minute warning colour, spoken once a minute and every 10 seconds in the last minute); notification texts in English and Hindi; the deep link `/listings/{id}` opens the listing page. A successful tap shows "Reserved for you. Checkout is coming soon" because the checkout route is Sprint 5. | Plan G1, G2. |

**Closed by US-019 (2026-11-19):** a successful Buy Now now adds the reservation to the cart and opens `/cart` ("Reserved for you and added to your cart"); if the cart refuses (for example it is full) the refusal is shown and the reservation stays. The "Checkout is coming soon" text is gone. See Sprint 5 LLD A.8. **Closed by US-021 (2026-11-30):** after the item is added, Buy Now opens the checkout review step with that line selected, and the reservation timer is the checkout timer (Sprint 5 LLD E.8); the listing leaves `PUBLISHED` through `ORDER_CREATED` when the order is created (K.5 open item 12 closed).

**Not built (Sprint 5):** the checkout screens that use the reservation, the `ReservationTimer` on the checkout header, the order that calls `CheckoutPriceGuard.requireValid` with a Buy Now agreement and `markConsumed`, and quantity above 1 (the whole listing is held). The Hindi texts need native review.

---

# 8. Sprint 4 Cross-Cutting Notes

## 8.1 Non-Functional Summary

| Area | Target or rule | Where |
|---|---|---|
| Real-time latency (PRD: under 1 second) | Commit to socket write under 200 ms at p95; message send API under 150 ms server time at p95 | A.9, E.9 |
| Call setup | Ringing within about 2 seconds of the tap at p95 | F.9 |
| API response times | Offers and negotiation actions under 150 ms p95; lists under 200 ms p95 | I.9, J.9 |
| Scalability | Stateless instances; Redis pub/sub fan-out; 10,000 WebSocket sessions per 2 vCPU instance (to be load tested); jobs use `FOR UPDATE SKIP LOCKED` so any number of instances can run them | A.9, L.9 |
| Caching | Admin settings snapshot (60 s); presence and tickets in Redis; no cache of message or offer data | 1.6, A.3 |
| Security | Single-use WebSocket tickets, per-user event channels, participant-scoped queries (404 for others), plain-text messages, signed short-lived links for chat images, provider webhook HMAC (if used), append-only access log, role-gated Admin endpoints, rate limits on every write path | A.9, E.9, F.9, G.9, H.9 |
| Privacy | No phone or email shared between users (calls are app to app, no telephony); generic push text; nothing recorded or transcribed (D24); defined retention with legal hold | F.9, H.5 |
| Encryption | At rest by the platform (database volume, backups, bucket KMS for chat images); in transit TLS 1.3 and `wss`; AES-256 application encryption stays reserved for the fields named in HLD 06 (decision D14) | H.5 |
| Monitoring | Micrometer metrics per part (listed in each Backend Design), structured JSON logs with request id, user id and action, never message text, amounts, tokens or LiveKit secrets; alerts on webhook rejections, push failure ratio, call API failures, job lag and WebSocket error rate | per part |
| Resilience | Ports with timeouts, circuit breakers and fallbacks for the call provider, FCM and storage; Redis loss degrades realtime only; no provider outage blocks chat, offers or listing details | 1.8 |
| Accessibility and localisation | English and Hindi ARB strings for every new text; 48 dp targets; 320 px width and 200 percent text tests; semantic labels for status, countdowns and call controls | each Mobile Design |

## 8.2 Consolidated Error Codes

Codes follow `SCREAMING_SNAKE_CASE` and the standard error envelope. Codes that begin with `WARNING_` come from the stories; the request is **not** applied, the app shows the text as a warning and, where a confirmation exists (`WARNING_LOW_OFFER`), the user can resend with the confirmation flag. "Existing" codes are already in the code base.

| Code | HTTP | Part | Meaning |
|---|---|---|---|
| `ERROR_REALTIME_UNAVAILABLE` | 503 | A | Realtime switched off |
| `ERROR_ACCOUNT_NOT_ACTIVE` | 403 | A, D | Account is not active |
| `ERROR_INVALID_PUSH_TOKEN` | 422 | B | Bad push token request |
| `ERROR_BLOCKED` | 403 | C, D, E, F, I | "You cannot contact this seller" |
| `ERROR_INVALID_BLOCK` | 400 (as built, C.10) | C | Blocking oneself |
| `ERROR_INVALID_REPORT_REASON` | 400 (as built, C.10) | C | Unknown report reason |
| `ERROR_SELLER_UNAVAILABLE` | 409 | D, E, F | Seller or callee not active or not reachable |
| `WARNING_RATE_LIMIT` | 429 | D | Too many contact attempts |
| `ERROR_OWN_LISTING` | 409 | D, I | Action on the caller's own listing |
| `ERROR_LISTING_NOT_AVAILABLE` | 404 | D (existing) | Listing not live |
| `ERROR_MESSAGE_TOO_LONG` | 422 | E | Over 2000 characters |
| `ERROR_EMPTY_MESSAGE` | 422 | E | Empty message |
| `WARNING_CONTENT_FLAGGED` | 422 | E | Restricted term in the message: not delivered; the sender may edit, or Deliver message after the policy agreement (D13) |
| `ERROR_POLICY_AGREEMENT_OUTDATED` | 409 | E | The policy agreement text version is out of date |
| `ERROR_THREAD_READ_ONLY` | 409 | E | Thread cannot be written to |
| `ERROR_IMAGE_TOO_LARGE` / `ERROR_IMAGE_INVALID` | 422 | E | Image rules |
| `ERROR_MICROPHONE_PERMISSION` | client | F | Microphone access refused |
| `ERROR_CALL_FAILED` | 502 or client | F | Could not connect the call |
| `ERROR_NO_ANSWER` | end reason | F | Nobody answered |
| `ERROR_USER_BUSY` / `ERROR_CALL_IN_PROGRESS` / `ERROR_CALL_NOT_ACTIVE` | 409 | F | Call state conflicts |
| `ERROR_CAMERA_PERMISSION` | client | G | Camera or microphone refused |
| `ERROR_SELLER_DECLINED` | end reason | G | Seller declined the video call |
| `ERROR_TRANSCRIPT_FAILED` | information | G (deferred, D24) | Transcript unavailable, call continues |
| `ERROR_CALLS_UNAVAILABLE` | 503 | F, G | Calls are switched off (`valuex.calls.enabled`) |
| `WARNING_LOW_BANDWIDTH` | client | G | Poor connection |
| `ERROR_CONSENT_REQUIRED` / `ERROR_CONSENT_OUTDATED` | 422 / 409 | F, G (deferred, D24) | Call transcript consent |
| `ERROR_CASE_REFERENCE_REQUIRED` | 422 | H | Admin evidence access without a case |
| `ERROR_RETRIEVAL_FAILED` | 502 | H | "Unable to load conversation history" |
| `ERROR_INVALID_OFFER` / `ERROR_INVALID_COUNTER` | 422 | I, J | Amount rules |
| `WARNING_LOW_OFFER` | 422 | I | Offer far below asking price |
| `ERROR_MAX_NEGOTIATIONS` / `WARNING_MAX_NEGOTIATIONS` | 409 | I, J | Round cap (buyer or seller wording) |
| `ERROR_NEGOTIATION_EXPIRED` / `ERROR_OFFER_EXPIRED` | 409 | I, J, L | Past the deadline |
| `ERROR_NOT_NEGOTIABLE` | 409 | I | Listing not negotiable or no price |
| `ERROR_NEGOTIATION_EXISTS` / `ERROR_NEGOTIATION_COOLDOWN` / `ERROR_TOO_MANY_NEGOTIATIONS` | 409 | I | Open, cooldown and cap rules |
| `ERROR_OFFER_NOT_CURRENT` | 409 | I, J | Stale offer or not your turn |
| `ERROR_ALREADY_ACCEPTED` | 409 | J | Another price already accepted |
| `ERROR_PRICE_NOT_ACCEPTED` / `ERROR_ACCEPTANCE_EXPIRED` / `ERROR_UNAUTHORIZED_CHECKOUT` | 409 / 409 / 403 | K | Checkout guard |
| `ERROR_CHECKOUT_NOT_APPLICABLE` | 409 | K | Real Estate |
| `ERROR_ITEM_SOLD` / `ERROR_ITEM_RESERVED` / `ERROR_ITEM_UNAVAILABLE` | 409 | M, I, K | Item state |
| `ERROR_PRICE_CHANGED` | 409 | K, M | Price changed |
| `ERROR_BUY_NOW_DISABLED` / `ERROR_BUY_NOW_NOT_APPLICABLE` | 409 | M | Buy Now rules |
| `ERROR_CHECKOUT_UNAVAILABLE` | 503 | M | Checkout flag off |
| `ERROR_NO_PURCHASE_OPTION` | 422 | M | Goods listing with no way to buy |
| `WARNING_EXPIRING_SOON` | notification | L | Expiry warning text |
| `AADHAAR_VERIFICATION_REQUIRED` | 403 | I, M (existing) | Identity gate |
| `RATE_LIMIT_EXCEEDED` | 429 | E, I, M (existing) | Per-minute and hourly limits |

## 8.3 Notification Catalogue

All go through `NotificationDispatcher` with the dedupe key shown. Priority follows HLD 05 section 10 (messages and offers medium; calls high). Hindi texts are drafts for native-speaker review (O5), as in US-115.

| Event type | Recipient | Channels | Deep link | Dedupe key | Part |
|---|---|---|---|---|---|
| `CHAT_MESSAGE` | the other participant | in-app (coalesced), push when offline | `/chats/{threadId}` | `chat:{threadId}:{userId}:{bucket}` | E |
| `OFFER_RECEIVED` | seller | in-app, push | `/offers/{negotiationId}` | `neg:{id}:OFFER_RECEIVED:{round}` | I |
| `OFFER_COUNTERED` | the other party | in-app, push | `/offers/{negotiationId}` | `neg:{id}:OFFER_COUNTERED:{round}` | I |
| `OFFER_ACCEPTED` | the other party | in-app, push | `/offers/{negotiationId}` | `neg:{id}:OFFER_ACCEPTED` | I |
| `OFFER_REJECTED` | the other party | in-app, push | `/offers/{negotiationId}` | `neg:{id}:OFFER_REJECTED` | I |
| `OFFER_WITHDRAWN` | seller | in-app | `/offers/{negotiationId}` | `neg:{id}:OFFER_WITHDRAWN` | I |
| `OFFER_SUPERSEDED` | other buyers on the listing | in-app, push | `/listing/{listingId}` | `neg:{id}:OFFER_SUPERSEDED` | J |
| `NEGOTIATION_EXPIRING` | the party whose turn it is | in-app, push | `/offers/{negotiationId}` | `neg:{id}:EXPIRING` | L |
| `NEGOTIATION_EXPIRED` | both | in-app, push | `/offers/{negotiationId}` | `neg:{id}:EXPIRED` | L |
| `AGREEMENT_EXPIRED` | both (offer source) | in-app, push | `/offers/{negotiationId}` | `agr:{id}:EXPIRED` | L |
| `CALL_INCOMING`, `VIDEO_CALL_REQUEST` | callee | push only (high priority), plus the socket | `/call/{callId}` | `call:{id}` | F, G |
| `CALL_MISSED` | callee | in-app, push | `/chats/{threadId}` | `call:{id}:missed` | F |

The mobile category mapping already files `CHAT_`, `OFFER_`, `NEGOTIATION_` and `MESSAGE_` events under Messages; `AGREEMENT_` and `CALL_` prefixes are added to the same mapping.

## 8.4 Mobile Shared Structure

- **New dependencies** (versions chosen and pinned during each story; the repository's `pubspec.yaml` lists ranges): `web_socket_channel` (A), `firebase_core` and `firebase_messaging` (B), the LiveKit Flutter SDK `livekit_client` (F, G; needs Dart 3.10 and Flutter 3.38, so the `pubspec.yaml` constraints are raised in that story). No speech recognition package is added for calls (D24). Existing `permission_handler`, `image_picker`, `intl`, `flutter_secure_storage`, `shared_preferences`, `go_router`, Riverpod and `dio` are reused. A dependency is added only in the story that needs it.
- **Folders** (CODING_STANDARDS 3.2): `core/realtime/`, `core/push/`, `features/chat/`, `features/calls/`, `features/negotiation/`, each with `data/`, `domain/`, `presentation/`; shared widgets only in `core/widgets/`.
- **Routes** (`RouteNames` and `app_router.dart`, with the existing sign-in route guard): `/chats`, `/chats/:threadId`, `/call/:callId`, `/offers`, `/negotiations/:id`, `/blocked-users`; notification deep links `/chats/{id}`, `/offers/{id}`, `/call/{id}` are added to `notification_deep_links.dart`.
- **Navigation:** the Chats tab opens the chat list; the unread dot reads `chat_unread_provider`; Profile gets an Offers row with badges.
- **State:** Riverpod generated providers per feature; the realtime client is one provider scoped to the session; no business state in widgets.
- **Local storage:** secure storage keeps the install id for push; `shared_preferences` keeps small flags (safety banner dismissed, notification-permission explained, per-thread unsent draft text); no message database in the MVP (history is read from the server).
- **Platform setup:** Android manifest permissions and foreground service types (F, G), iOS usage descriptions and background modes (B, F, G), Firebase configuration files per environment (not committed).
- **Design system:** only existing tokens (`AppColors`, `AppTextStyles`, `AppSpacing`, `AppRadius`) and shared widgets; new reusable pieces (`ReservationTimer`, `ExpiryChip`, system message cards) go to `core/widgets/` or the feature; contrast pairs for new colour uses are added to the token contrast test.
- **Strings:** every new string is in `app_en.arb` and `app_hi.arb` (English fallback); server-provided texts are the only strings not in ARB (none in the MVP: the consent notice is deferred, D24).

## 8.5 Web and AI

- **valuex-web (React):** not part of Sprint 4. The Admin endpoints of Part H are ready for the Admin console (Sprint 10); no component, route or state design is needed now. A browser chat client would reuse the same ticket and event protocol (Part A) in a later sprint.
- **valuex-ai (Python):** not touched. Message screening is rule based (E.5); AI moderation of chat is not in the plan. The AI usage tiers in HLD 04 that mention chat refer to AI assistant chat, not buyer-seller chat.

## 8.6 Testing and Quality Gates

- **Unit and service tests** for every rule table in this document; **integration tests** with Testcontainers PostgreSQL and Redis (Redis is a new container in the CI integration job for Part A and the realtime tests; existing tests keep mocking `RedisConnectionFactory`); **controller tests** for envelopes and status codes.
- **Fakes** shipped with the stories: `MockRtcAdapter`, `NoopPushAdapter` with a recording variant for assertions, an in-memory `RealtimePublisher` for service tests, a controllable `Clock`, and on mobile `FakeRealtimeClient`, `FakeRtcClient`, `FakePushService`.
- **Coverage:** more than 90 percent of new and changed backend and mobile code, with the repository minimums of CODING_STANDARDS (backend 80, mobile 85) as the gate.
- **Static checks before any push:** backend `mvn verify` with Checkstyle and the SonarQube scan; mobile `dart format`, `flutter analyze --fatal-infos`, `flutter gen-l10n`, and the contrast test; all findings fixed before the branch is pushed.
- **End-to-end and device checks** (manual, scripted in the testing guides): two phones for chat, voice and video (latency, background push, killed app, network switch, limits); one iOS device for push and calls; Hindi device language; 200 percent text.
- **Manual testing guides** to be written per story in `Manual Testing Guides/`: US-013, US-014, US-015, US-017, US-076, US-068 (and the shared US-130 and US-131 setup notes).

## 8.7 Documentation Reconciliation and Hand-offs

Items that must be updated when the stories are built (documentation work, tracked separately):

1. **Sprint 3 LLD** section 8 item 3 and conflict C9: replace the open question with the decision of this document (D6). Part C capabilities gain `offer` and the new reasons.
2. **HLD 02** section 4.6 and 4.7: `call_sessions` instead of `call_logs` and `video_sessions`; `negotiation_status_history` instead of `offer_status_history`; the calls and offers endpoints as built; `price_agreements`.
3. **HLD 03** section 4.4 and 4.12: negotiation, offer, agreement and chat tables as designed here; retention clock definition; no message partitioning in the MVP.
4. **HLD 05:** realtime client, push permission timing, call and chat screens, Offers screen; section 10 notification types.
5. **HLD 06:** WebSocket ingress and origin rule; rate-limit values now Admin-managed settings. (The call transcript retention and on-device transcript requirements are deferred with the transcript, D24.)
6. **HLD 07:** section 19 WebSocket APIs (single endpoint and ticket, event list), section 23 (in-app voice and video only on LiveKit; Exotel, Twilio, masked calls, video recording and call transcripts out of the MVP), negotiation and call endpoint details.
7. **user-stories.md:** add US-130, US-131 and US-132; update US-069, US-013, US-014, US-015, US-016, US-017, US-018, US-068, US-076, US-080 with the decisions and clarified rules (round definition, activity definition, retention clock, no call recorded or transcribed, blocked-term override); US-103 related stories (Offers row).
8. **Sprint-plan.md:** Sprint 4 table with the three new stories (13 SP proposed, 69 SP total; US-014 and US-015 now planned on LiveKit with the transcript deferred) and the capacity note (O13); the Sprint 5 dependency on `CheckoutPriceGuard`.
9. **US-116** (Admin settings, Sprint 10): the platform settings screen gains the `CommunicationSetting` and `NegotiationSetting` fields, and the cross-field rule (warning before expiry is lower than the timeout). (`CALL_TRANSCRIPT_RETENTION_DAYS` returns with a transcript story.)
10. **US-057 and US-055:** consume `communication_reports` and the evidence service (Part H).
11. **US-010:** `chatCount` in My Listings becomes real through `ListingEngagement` (D.5); `buyNowEnabled` is returned to the owner.
12. **Sprint 5 LLD (future):** cart and checkout call `CheckoutPriceGuard.requireValid` and `markConsumed`; decide the listing transition to `ORDER_CREATED` (K.5); the cart item status badge uses the K.4 endpoints; turn on `valuex.checkout.enabled`.
13. **Sprint 8 LLD (future):** the dispute module calls `CommunicationHoldPort` and the evidence service, and implements `CaseReferencePort`.
14. **`dev-real.env.example` and `scripts/start-dev-real.ps1`:** new secrets and the Redis requirement; the mobile build configuration keeps `RTC_PROVIDER` and `PUSH_PROVIDER` defaults safe (`mock`, `noop`) so a developer phone does not need provider accounts. Also: the Vision Document (a binary file, not edited here) and `sprint-coverage-analysis.md` mention masked calls and recorded video and need the same correction.

---

# 9. Decisions, Conflicts and Open Items

## 9.1 Decisions (confirmed by the product owner on 2026-11-15, with changes to D4, D5 and D13, and D23 added)

| # | Topic | Decision |
|---|---|---|
| D1 | WebSocket shape | One multiplexed endpoint `/ws/v1` with typed events and single-use ticket authentication. HLD's `/ws/chat`, `/ws/notifications` and `/ws/video` become logical channels of that connection. |
| D2 | Read and write paths | Writes (send message, make or answer an offer, call actions) are REST; the socket carries server events and a few client signals. |
| D3 | Missing foundations | Three new stories: US-130 Realtime Gateway (5 SP), US-131 Push Notification Channel (5 SP), US-132 Block and Report User (3 SP). |
| D4 | Voice and video technology | **Changed (2026-11-15).** Voice and video are app-to-app calls only: no VoIP to phone numbers, no phone network, no SIP or PSTN bridging, no masked numbers, no Exotel or Twilio. The media provider is **LiveKit** (chosen 2026-11-22), behind `RtcProviderPort` (`LiveKitRtcAdapter` and `MockRtcAdapter`); the stories that need it (US-014, US-015, the call-log part of US-016) are built together on it. First recorded as "on hold, no provider chosen". |
| D5 | Recording | **Changed (2026-11-15), narrowed by D24 (2026-11-22).** No voice or video is recorded. The 2026-11-15 plan to save text transcripts is **deferred out of the MVP by D24**: nothing of a call is recorded, transcribed or stored except its call log. |
| D6 | Listing state during contact | The listing stays `PUBLISHED` and visible during chats and negotiations; `BUYER_INQUIRY_PENDING` and `NEGOTIATION_IN_PROGRESS` are not used; only an active price agreement reserves the item. |
| D7 | Real Estate negotiation | Offers, counters and acceptance work as for goods, but acceptance is not exclusive, creates no price lock or reservation, and does not reject other offers; the owner closes the deal with US-118. |
| D8 | Negotiation limits | A round is one submitted price (offer or counter); at most 5 per negotiation (Admin setting); 48 hours of inactivity expires it; an absolute lifetime of 14 days applies. |
| D9 | Identity | Chat, call and video need an active account only. Make Offer and Buy Now need an Aadhaar-verified buyer (they can lock the seller's item). |
| D10 | Checkout dependency | Buy Now and Add to Cart capabilities stay `COMING_SOON` and the Buy Now endpoint answers `ERROR_CHECKOUT_UNAVAILABLE` until `valuex.checkout.enabled` is turned on with Sprint 5; backend and tests are complete in Sprint 4. |
| D11 | Buy Now setting | `listings.buy_now_enabled`, default true; a goods listing must allow Buy Now or negotiation (`ERROR_NO_PURCHASE_OPTION`). |
| D12 | Retention clock | Chat (6 months) and call logs (6 months) start when the conversation closes: listing sold, removed, rejected, deactivated or deleted, order closed, or 90 days without activity. Legal hold stops deletion. All periods are Admin-managed settings. (Call transcripts, 180 days, are deferred with the transcript, D24.) |
| D13 | Message screening | **Changed (2026-11-15).** A message with blocked terms is not delivered; the sender is told "we detected restricted terms in your message and blocked it" and may remove the terms and resubmit, or tap Deliver message and accept an agreement ("I am confident that I'm not violating JustQlic policies. If any violation found, I understand my account may be blocked permanently."). A delivered override is flagged and reported at once, and is limited per day. Contact details, links, off-platform payment words and repeated text are flagged but delivered; automatic report after three flags in 24 hours. See E.4, E.5, E.7. |
| D14 | Encryption at rest | Platform-level encryption (database volume and backups with KMS, bucket SSE-KMS for chat images). No application-level column encryption for chat bodies; Admin access is audited. |
| D15 | Reachability and ringing | A callee is reachable when foreground on the socket or holding a push token; calls ring 45 seconds; a high-priority push wakes the app; native CallKit and ConnectionService screens are post-MVP. |
| D16 | Negotiation and chat | Every negotiation belongs to the buyer-seller chat thread for the listing (created if needed); offers appear in the thread as cards. |
| D17 | Admin-managed numbers | Two registries, `CommunicationSetting` and `NegotiationSetting`, in `platform_settings`, exactly as the discovery settings (Sprint 3 D19). |
| D18 | Push privacy | Push text never contains message text, amounts or names beyond the sender's display name. |
| D19 | Names that differ from the HLD | One `call_sessions` table for voice and video; `negotiation_status_history` for the history table; richer chat tables without partitioning. |
| D20 | Accepted price | The seller cannot reverse an accepted price; the buyer may cancel; "both agree to change" is cancel plus a new offer. |
| D21 | Activity definition | A negotiation stays alive on any offer action or any user message in its thread, but never beyond its lifetime cap. |
| D22 | Search and reservations | Reserved listings are hidden from result pages by a new `retainBrowsable` filter; `retainLive` and the index are not changed. |
| D23 | Call transcription | **Confirmed 2026-11-15: option 2, on-device speech-to-text.** Each phone converts its own user's speech to text on the device (on-device mode only, no cloud fallback) and uploads only the text; the server validates and stores it. No speech-to-text vendor, no audio leaves the phone. Accepted trade-off: the text is device-reported and the server cannot verify it, so it is supporting evidence, not proof (G.9). Transcript consent is mandatory for voice and video; retention is 180 days by default and Admin-configurable. See G.11. |
| D24 | Call transcripts and recording in the MVP | **Decided 2026-11-22. Supersedes D23 for the MVP.** The MVP does not record and does not transcribe any voice or video call, and stores no text of a call; a call keeps its call log only (who, when, how long, how it ended; Part H). The transcript design (G.3 to G.11) stays in this document as a deferred design for a later story; no code, migration, setting, permission or notice for it is built. Consequences: no consent step (the ringing and in-call screens carry a "This call is not recorded" line, information only); no on-device speech-to-text; no `call_transcript_segments` and no consent or transcript columns; no transcript endpoints, Admin transcript endpoint or `valuex.transcription.*` and `CALL_TRANSCRIPT_RETENTION_DAYS` settings; no speech-recognition permission on iOS; O7 and O8 closed for the MVP. |

## 9.2 Conflicts Found and How This LLD Resolves Them

| # | Conflict | Resolution |
|---|---|---|
| C1 | HLD 07 section 23 lists Exotel or Twilio for masked voice (a phone network call), while US-014 describes a VoIP SDK, microphone permission and an in-call overlay. | D4 (2026-11-15): app-to-app calls only; no phone network, telephony or numbers, so "caller ID shows platform number" is satisfied by design. Exotel, Twilio and Agora are not the plan; **LiveKit is the provider (2026-11-22)** and the call stories are planned on it. |
| C2 | HLD 02 and 07 name three WebSocket paths. | D1. |
| C3 | Sprint 3 left open whether `BUYER_INQUIRY_PENDING` and `NEGOTIATION_IN_PROGRESS` listings stay visible, while US-017 expects several buyers negotiating at once and US-076 rejects other offers only on acceptance. | D6: listing state is not used for negotiation; exclusivity only at acceptance or Buy Now. |
| C4 | US-068 and US-018 talk about cart and checkout (Sprint 5) but are Sprint 4 stories. | Backend contract (`CheckoutPriceGuard`, agreement endpoints) now; capability flag for the UI (D10). |
| C5 | "Max 5 back-and-forth per buyer-seller pair" can mean 5 offers or 5 negotiations. | D8: 5 submitted prices per negotiation; a pair can start a new negotiation after expiry or the rejection cooldown. |
| C6 | US-013 says chat is kept 6 months "after transaction closure"; US-016 and HLD say 6 months; many chats never lead to a transaction. | D12. |
| C7 | Video deletion is worded "1 month" and "30 days" after closure. | Nothing is recorded or transcribed (D5, D24), so there is no video or transcript to delete; the call log follows `CALL_LOG_RETENTION_DAYS`. |
| C8 | US-014 says both parties consent to recording "if applicable". | No call is recorded (D5) and, from D24, no call is transcribed, so there is no consent step; the screens say the call is not recorded. |
| C9 | Sprint 1 built no push channel; stories say the user "receives notification". | US-131. |
| C10 | Stories mention blocking (`ERROR_BLOCKED`, "user blocks seller") but no block feature exists. | US-132. |
| C11 | US-080 says 48 hours "from last message", US-017 says "inactivity", US-076 says respond within 48 hours. | D8 and D21 give one definition. |
| C12 | Price acceptance is valid 24 hours (US-018, US-076), Buy Now holds 15 minutes (US-068), negotiations expire in 48 hours (US-017). | Three timers, one `price_agreements` table for the first two, the negotiation deadline for the third. |
| C13 | US-018 asks cart items to show acceptance status (Sprint 5 UI). | Status endpoints now (K.4); the badge is built in Sprint 5. |
| C14 | US-069 `ERROR_LOGIN_REQUIRED` versus the existing route guard and 401 handling. | The standard 401 is used; the app shows the story's text. |
| C15 | HLD 02 names `call_logs`, `video_sessions` and `offer_status_history`. | `call_sessions` and `negotiation_status_history` (D19); HLD to be updated (8.7). |
| C16 | HLD 03 shows minimal chat tables and monthly partitioning of messages. | Richer tables for cursors, unread counts and idempotency; no partitioning in the MVP because unique constraints and whole-thread deletion fit one table better. |
| C17 | `NegotiationStateMachine` from Sprint 0 has no transition for an expired acceptance, a cancel after acceptance, or conversion to an order. | Four additions in I.3. |
| C18 | US-016 lets admins read communication logs, but the Admin console is Sprint 10. | Role-gated Admin endpoints now; screens later. |
| C19 | HLD 06 lists the AES-256 fields (no chat), while US-016 says "all communication encrypted at rest". | D14. |
| C20 | `ListingEligibilityFilter.retainLive` is also used by index reconciliation, saved listings and saved-search alerts; excluding reserved listings there would drop them from the index. | D22: a separate `retainBrowsable` for result pages only. |

## 9.3 Implementation Notes for the Builders

1. **Spikes first (half a day each, results recorded in the pull request):** FCM and APNs set-up and a killed-app push on a real device; WebSocket upgrade and idle timeout through the real ingress. For calls: the LiveKit Flutter SDK on two real phones (build in CI with its native library, audio route, background rules) and the timing of a dropped call (see the US-014 and US-015 plan). The on-device transcription spike is cancelled with the transcript (D24).
2. **Order of work:** Wave 1: US-130, US-131, US-132, US-069, US-013 (24 SP). Wave 2: US-017, then US-076, US-018 and US-080 in parallel (19 SP). Wave 3: the chat part of US-016, and US-068 (10 SP). US-014 and US-015 (16 SP, built together on LiveKit) and the call-log part of US-016 follow once the LiveKit account and keys are ready.
3. **Safe defaults:** `valuex.realtime.enabled=true`, `valuex.push.provider=noop`, `valuex.calls.enabled=false`, `valuex.rtc.provider=mock`, `valuex.checkout.enabled=false`. A developer can run the whole sprint without any provider account.
4. **Migrations:** provisional V32 to V38 (1.7; V32 to V35 are built); take the next free numbers when each branch is cut.
5. **Pull requests:** one per story, each with its manual testing guide, tests, and "As built" notes appended to this LLD in the style of Sprint 3 (deviations are documented, not hidden).
6. **Shared test fixtures:** a `CommunicationFixtures` helper (two active users, a published listing, a thread) and a `NegotiationFixtures` helper are built in US-013 and US-017 and reused by the later stories; the block and rate-limit contract tests of Part C run against every contact entry point.
7. **Hindi:** all new copy is drafted in both languages in the same pull request; native review is tracked as O5.
8. **No logging of content:** a Checkstyle or ArchUnit rule (or a review checklist item) forbids logging message bodies, offer amounts, tokens and LiveKit secrets.

## 9.4 Open Items

| # | Item | Needed by |
|---|---|---|
| O1 | **Closed (2026-11-22): the call provider is LiveKit.** It is an app-to-app call media service with a Flutter SDK, an India region and a free development plan (limits and prices in the US-014 and US-015 plan). The account is created; keys go to the secret manager. No speech-to-text vendor and no transcription spike are needed (D24). | Closed |
| O2 | Who owns the Firebase project and the Apple APNs key, and how secrets reach staging and production (the LiveKit project and its API key and secret join this list). | Before US-131 |
| O3 | Closed by D4: the product owner does not want phone-network calls. | Closed |
| O4 | Owner and update process for the blocked-term lists (English, Hindi, Hinglish, Devanagari). | Before US-013 |
| O5 | Native-speaker review of Hindi copy (chat, notifications, call screens). | Before release |
| O6 | HEIC and very large chat images depend on libvips in the production image (the photo-variant story); confirm the pixel and time limits of the processor for chat images. | Before US-013 release |
| O7 | **Legal-team review required** (product owner, 2026-11-15) of the blocked-message agreement wording (D13) and privacy-policy updates under Indian data-protection law; **the call transcript consent text and transcript retention are out of the MVP (D24)** and return with a transcript story. The privacy review of routing calls through LiveKit's network (no region pinning, product owner 2026-11-22; end-to-end encryption is not planned for the MVP (product owner, 2026-11-22)) is part of the same legal review. The wording stays marked "pending legal review" until signed off. | Before US-013 release (agreement text) and before calls are switched on in production |
| O8 | Closed for the MVP (D24): there is no call transcript to copy. Returns with a transcript story. | Closed |
| O9 | When user data is anonymised on account closure and how it interacts with disputes. | Account-closure story |
| O10 | Retention of closed negotiation and agreement rows. | Sprint 10 archival |
| O11 | Finer Admin roles for evidence access (read-only analyst). | Sprint 10 |
| O12 | Backups versus purge: how a restore re-applies deletions. | Infra |
| O13 | **Capacity:** the sprint is 69 SP including the three proposed stories. The 16 SP of US-014 and US-015 are no longer on hold; they are built together on LiveKit, and their size was not re-estimated when the transcript left the scope (D24). | Planning |
| O14 | Listings with quantity above 1: the MVP reserves the whole listing for one buyer. | Sprint 5 (stock) |


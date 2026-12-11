# US-149 Implementation Plan: Notification Email through Amazon SES

| | |
|---|---|
| Story | US-149, Notification Email through Amazon SES |
| Sprint | 6A, Deployment and Observability |
| Story points | 3 (proposed) |
| Repos | `valuex-backend`, `valuex-infra`, `Documents` |
| Dependency | US-134 (merged to `main`). Live sending also needs a verified `justqlic.com` identity and SES production access (product owner). Neither blocks the build. |

| Repo | Worktree | Branch |
|---|---|---|
| `valuex-backend` | `C:\ValueX-Code\worktrees\US-149\valuex-backend` | `feature/US-149-ses-notification-email` |
| `valuex-infra` | `C:\ValueX-Code\worktrees\US-149\valuex-infra` | `feature/US-149-ses-notification-email` |
| `Documents` | `C:\ValueX-Code\worktrees\US-149\Documents` | `docs/US-149-ses-notification-email` |

## 1. Story Recap

**As a** user **I want** notification emails to reach me **so that** I do not miss important events.

| AC | Criterion (`provider` = `valuex.notification.email-provider`) |
|---|---|
| AC1 | When `provider` is `ses`, an adapter behind `EmailNotificationPort` sends through Amazon SES using the ECS task role |
| AC2 | Bounces and complaints are recorded and a bounced address is not retried |
| AC3 | The mock adapter is used only in dev and test |
| AC4 | OTP email stays with MSG91 |
| AC5 | Bounce and complaint events reach the backend through SNS and SQS (polled by the backend), are stored as address hashes in `email_suppression`, and mail is sent from `no-reply@justqlic.com` |

- **Edge cases:** SES still in sandbox; send quota reached; invalid address.
- **Validation rules:** no email address in logs; a send failure never fails the user action.

## 2. Design Reference

[Sprint 6A LLD](LLD/Sprint-6A-Deployment-Observability-LLD.md): 2.1 (`V60__email_suppression.sql`), 4.2 (classes, behaviour, configuration), 4.6 (provider guard), 8.1 (Terraform), 8.5 (feedback flow), 10.1 and 10.4 (tests), decision 12.

**Already built (checked in the worktrees):**
- Infra (US-134, `modules/ses`): domain identity, DKIM, MAIL FROM, per-environment configuration set, SNS topic, SQS queue and dead-letter queue (5 receives).
- Infra (`modules/environment`): task-role permissions for SES send and SQS; `SES_FROM_ADDRESS`, `SES_CONFIGURATION_SET`, `SES_FEEDBACK_QUEUE_URL`; alarms `ses-bounce-rate`, `ses-complaint-rate`, `ses-dlq-age`.
- Backend: `EmailNotificationPort.sendEmail(email, subject, body)`, `MockEmailNotificationAdapter`, `NotificationProviderConfig`, `NotificationDispatcher.sendSafely`.
- Emails are sent today for account suspended or banned, and for some listing events.

**Missing:** the SES adapter, suppression table, feedback poller, provider guard, and `NOTIFICATION_EMAIL_PROVIDER=ses` (set nowhere, so every AWS environment currently runs the mock).

**Facts that shape the design:**
- The send runs synchronously on the caller's thread, inside the dispatcher's transaction.
- `sendSafely` logs `e.getMessage()`. SES error messages can contain the address, so the adapter must not let them escape.
- The mock adapter logs the address, subject and body.
- No scheduler pool size is configured, so all `@Scheduled` jobs are expected to share one thread. The poller must not hold it for long.

## 3. Implementation Steps

Package root: `valuex-backend/src/main/java/com/valuex/notification`.

### 3.1 Database
- [x] `V60__email_suppression.sql` as in LLD 2.1 (re-check that V59 is still the latest).

### 3.2 Backend
- [x] `pom.xml`: add `software.amazon.awssdk:sesv2` and `:sqs` at `${aws-sdk.version}`.
- [x] `application.yml`: add `valuex.notification.ses.{from, configuration-set, region, feedback-queue-url, feedback-poll-interval-ms}` with the LLD defaults; bind them in `ValuexProperties`.
- [x] `application/port/EmailSuppressionStore` (`isSuppressed(hash)`, `add(hash, reason, messageId)`), so the adapter and poller depend on a port.
- [x] `infrastructure/persistence/EmailSuppressionRepository`: JDBC; `add` uses `ON CONFLICT (email_hash) DO NOTHING`.
- [x] `domain/EmailAddressHash`: SHA-256 hex of the trimmed, lower-cased (`Locale.ROOT`) address. Used by both sides.
- [x] `adapter/SesEmailNotificationAdapter`:
  - [x] Suppressed address: skip, count `valuex.notification.email.suppressed`.
  - [x] Send with `SesV2Client` (UTF-8 subject and plain-text body, configuration set only when not blank).
  - [x] SDK standard retry, at most 3 attempts, with connect and total call timeouts (G1, G2).
  - [x] Record the call with `IntegrationTelemetry` (`ses`, `send_email`).
  - [x] Catch SDK errors, map to a bounded class (G3), log `notification.email.failed` (new constant in `EventNames`) with the class only, and do not rethrow.
- [x] `adapter/SesFeedbackPoller`:
  - [x] `@Scheduled(fixedDelayString = poll interval)`; receive up to 10 messages with a 1 to 2 s wait (G5).
  - [x] Parse the SNS envelope, then the SES event inside `Message`. Configuration-set events use `eventType`, not `notificationType`.
  - [x] `Bounce` with `bounceType` `Permanent`: suppress each bounced recipient as `BOUNCE_PERMANENT`. `Complaint`: each complained recipient as `COMPLAINT`. `source_message` is `mail.messageId`.
  - [x] Delete only after every write succeeds. Transient bounces and other event types are deleted without a write.
  - [x] Unparseable message or failed write: leave it, so SQS moves it to the dead-letter queue. One bad message does not stop the batch.
  - [x] Log no message body or address; a receive failure is logged and tried again on the next run.
- [x] `adapter/NotificationProviderConfig`: for `ses`, create `SesV2Client`, `SqsClient` (default credential chain, so the task role), the adapter, and the poller only when the queue URL is not blank. Close the clients on shutdown.
- [x] Same class: the email `mock` bean refuses to start outside the `dev` and `test` profiles, following `ShippingProviderConfig` (G4). An unknown provider value stops the start with a clear message.
- [x] `adapter/MockEmailNotificationAdapter`: stop logging the address.
- [x] Do not touch the MSG91 OTP code (AC4).

### 3.3 Infrastructure
- [x] `modules/environment/main.tf`: add `NOTIFICATION_EMAIL_PROVIDER = "ses"` to `backend_environment` (`backend_extra_environment` can still override it).
- [ ] Run `valuex-infra\scripts\validate-offline.ps1`. No `plan` or `apply` (CLAUDE.md section 7).

### 3.4 Rollout (run by the user, not by an agent)
1. Add the SES DKIM and MAIL FROM records at Hostinger, if not already done, and request SES production access.
2. Apply Terraform.
3. **Point the ECS service at the new task definition revision.** The service ignores Terraform task definition changes, and the deploy pipeline copies the service's current revision, so the new variable does not arrive by itself.
4. Then deploy the backend image. In Staging and Prod the new image will not start while the provider is still `mock`.

### 3.5 Documentation and quality gates
- [x] LLD 4.2 and 4.6: record the deviations agreed under Open Gaps.
- [x] `Documents/US-149-Testing-Guide.md`.
- [x] Rebase on `origin/main`, build, tests, checkstyle, SonarQube; fix all findings before pushing.

## 4. Test Plan

JUnit 5; Mockito stubs for `SesV2Client` and `SqsClient`; Testcontainers PostgreSQL for the repository. Target above 90 percent coverage of new code.

| ID | Test | Covers |
|---|---|---|
| T1 | Request has from address, recipient, subject, body and configuration set; blank configuration set is omitted | AC1, AC5 |
| T2 | Suppressed address, in any letter case or with spaces, is not sent and is counted | AC2 |
| T3 | Each SES error maps to its class; nothing is thrown | Sandbox, quota, invalid address |
| T4 | Captured logs of a failure whose SES message contains the address do not contain it; same for the mock and poller | No address in logs |
| T5 | Permanent bounce and complaint with several recipients are stored as hashes | AC2, AC5 |
| T6 | Transient bounce and other events: deleted, nothing stored | LLD 2.1 |
| T7 | Bad JSON or failed write: not deleted; the rest of the batch is processed | LLD 4.2 |
| T8 | Receive failure does not escape the job | Reliability |
| T9 | Repository: duplicate insert is a no-op; the check constraint rejects another reason; migration applies | AC2 |
| T10 | Context: `ses` creates the SES beans (no poller without a queue URL); `mock` works in dev and test, fails in staging and prod; unknown value fails | AC1, AC3 |
| T11 | Dispatcher with a failing SES client still saves the notification | Never fails the action |
| T12 | OTP email provider wiring is unchanged (existing tests pass) | AC4 |

**Manual, after rollout (testing guide):** send to `success@`, `bounce@` and `complaint@simulator.amazonses.com` (these work in the sandbox); check the suppression row, that a second send is skipped, the empty dead-letter queue, and that no address appears in the logs.

## 5. Validation Checklist

- [x] AC1: `ses` sends with the task role; no static keys
- [x] AC2: permanent bounce and complaint recorded; suppressed address not sent again
- [x] AC3: mock refused outside dev and test; `ses` set for AWS environments
- [x] AC4: OTP email untouched
- [x] AC5: SNS to SQS to poller to `email_suppression` (hashes only); From is `no-reply@justqlic.com`
- [x] Sandbox rejection, quota or throttling, and invalid address handled
- [x] No email address in any log line
- [x] A send failure never fails the user action
- [x] Safe with two backend tasks (duplicate messages are harmless)
- [ ] Coverage above 90 percent; checkstyle and SonarQube clean; offline Terraform validation passes (first three met; Terraform validation left to CI)

## 6. Open Gaps / Questions

The proposals in G1 to G6 were agreed on 2026-12-11 and are decisions for implementation.

| ID | Gap | Proposal |
|---|---|---|
| G1 | LLD 4.2 says to follow "the existing retry rule of the dispatcher". The dispatcher has no retry. | Use the SDK's retry only; no email queue or re-send job. A message that still fails is lost, and the in-app notification remains. |
| G2 | The synchronous send can add SES latency to the action that triggered it. | Keep it synchronous, capped by a total call timeout of about 5 s. The alternative is sending on `taskExecutor`: more code, no added delay. |
| G3 | LLD 4.2 lists four SES exceptions and four classes in order, which would map `AccountSuspended` to `QUOTA`. Invalid address has no class. | `MessageRejected` to `SANDBOX_OR_REJECTED`; `LimitExceeded` to `QUOTA`; `AccountSuspended` and `SendingPaused` to `PAUSED`; `TooManyRequests` to `THROTTLED`; `BadRequest` to `INVALID_REQUEST`; anything else to `OTHER`. |
| G4 | `EnvironmentSafetyGuard` (LLD 4.6) does not exist yet; its acceptance criterion is in US-137. | US-149 guards only the email mock, in the provider config. US-137 builds the full guard. |
| G5 | LLD 8.5 says long poll; a 20 s wait would block the shared scheduler thread. | Wait 1 to 2 s every 30 s. |
| G6 | `email_suppression` has no removal path, so a corrected mailbox stays blocked. | Out of scope; delete the row by hand if needed. |

**Implementation notes (2026-12-11):**
- A single total-call and per-attempt timeout bounds the send; no separate connect timeout was set, as the attempt timeout covers connecting.
- `valuex-infra\scripts\validate-offline.ps1` was not run to completion: Terraform is not installed on the build machine. CI runs the same checks.
- `docs/observability/metric-inventory.md` lists the new meter (a test requires it).

**Status:** Approved

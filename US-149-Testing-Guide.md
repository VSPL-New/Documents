# US-149 Testing Guide: Notification Email through Amazon SES

## Prerequisites
- Local checks: JDK 21, Maven, Docker.
- AWS cases (M1 to M9), run by a person with access:
  - SES DKIM and MAIL FROM records for `justqlic.com` added at Hostinger and the identity verified.
  - Terraform applied for the environment, then the ECS service pointed at the new task definition revision (see Rollout), then the backend image deployed.
  - SES production access for mail to real addresses. The mailbox simulator (M1 to M5) works in the sandbox.
  - An account with an email address whose address you can set in the database.

## Rollout
1. Apply Terraform. This registers a task definition with `NOTIFICATION_EMAIL_PROVIDER=ses`, but the service does not use it yet.
2. Update the service to that revision. The deploy pipeline copies the service's current revision, so it does not pick the variable up by itself.
3. Deploy the backend. In Staging and Prod the new image does not start while the provider is `mock`.

## Automated checks
| # | What | Command |
|---|---|---|
| A1 | US-149 tests | In `valuex-backend`: `mvn test -Dtest="Ses*Test,NotificationProviderConfigTest,EmailAddressHashTest,SesNotificationEmailIntegrationTest"` |
| A2 | Full backend build | `mvn clean verify` |
| A3 | Terraform | `valuex-infra\scripts\validate-offline.ps1`, or the `terraform-plan` CI job |

If PostgreSQL refuses the timezone `Asia/Calcutta`, set `JAVA_TOOL_OPTIONS=-Duser.timezone=Asia/Kolkata`.

## Local manual check
| # | Case | Steps | Expected | AC |
|---|---|---|---|---|
| L1 | Mock in dev | Start the backend with the `dev` profile, trigger a notification email (suspend a test account) | A `[DEV-MOCK]` line with subject and body and **no address** | AC3 |
| L2 | Mock refused elsewhere | Start with `SPRING_PROFILE=staging` and no `NOTIFICATION_EMAIL_PROVIDER` | Start fails: "mock is allowed only in the dev and test profiles" | AC3 |
| L3 | Unknown provider | `NOTIFICATION_EMAIL_PROVIDER=smtp` | Start fails: "must be one of" | Validation |

## AWS manual cases
Trigger an email by suspending the test account (Admin), after setting the account's email address to the one in the case. Reactivate it between cases.

| # | Case | Steps | Expected | AC / edge |
|---|---|---|---|---|
| M1 | Delivery | Address `success@simulator.amazonses.com` | SES send metric rises; no error log; no row in `email_suppression` | AC1 |
| M2 | Permanent bounce | Address `bounce@simulator.amazonses.com` | Within a minute one row, reason `BOUNCE_PERMANENT`, with a hash and no address | AC2, AC5 |
| M3 | Complaint | Address `complaint@simulator.amazonses.com` | One row, reason `COMPLAINT` | AC2, AC5 |
| M4 | Not retried | Repeat M2 | No new SES send; `valuex.notification.email.suppressed` rises | AC2 |
| M5 | Queue health | After M2 and M3, look at both SQS queues | Main queue empties; dead-letter queue is empty | AC5 |
| M6 | Sender | With a real verified inbox, trigger an email | From is `no-reply@justqlic.com`; subject and body readable | AC5 |
| M7 | Sandbox | While SES is in the sandbox, use an unverified real address | The account action succeeds; log `notification.email.failed` with `errorClass=SANDBOX_OR_REJECTED`; no address in the line | Edge |
| M8 | Invalid address | Address `not-an-address` | The action succeeds; log with `errorClass=INVALID_REQUEST` or `SANDBOX_OR_REJECTED` | Edge |
| M9 | OTP unchanged | Request an email OTP | Sent by MSG91, nothing in SES metrics | AC4 |
| M10 | No address in logs | Search the backend log group for the addresses used | No match | Validation |

Quota and throttling cannot be triggered safely by hand; `SesEmailNotificationAdapterTest` covers them.

## Unblocking an address
There is no screen for it. Delete the row whose `email_hash` is the SHA-256 of the trimmed, lower-cased address.

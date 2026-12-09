# JustQlic AWS Deployment Plan v1.0

**Document type:** Deployment, infrastructure-as-code, CD and release-management plan
**Product:** JustQlic (project and code name ValueX), ValueQuo Solutions Pvt. Ltd.
**Status:** Draft for review. Items marked **[PROPOSED]** are my recommendations and are not yet decided. Items marked **[DECIDED]** come from your answers. Items marked **[OPEN]** need your decision (section 17).
**Related documents:** HLD Part 6 (Security, Deployment, DevOps), `JustQlic_Observability_HLD_v2.2.md`, `Valuex-Object-Storage-Design-Decision.md`, `valuex-infra/docs/calls.md`

---

## 1. Decisions taken so far

| # | Topic | Decision | Source |
|---|---|---|---|
| 1 | Cloud | AWS for the app and all supporting services | You |
| 2 | Region | `ap-south-1` (Mumbai) for all environments | You |
| 3 | Environments | **Three: Dev, Staging, Prod** (this replaces the "Test and Prod" wording in your first request and follows the HLD) | You |
| 4 | AWS accounts | One AWS Organization, **two workload accounts**: `nonprod` (Dev and Staging) and `prod`. The Organization's management account is a third, administrative account | You |
| 5 | Compute | **ECS on Fargate** (no Kubernetes; this replaces HLD Part 6 section 16) | You |
| 6 | Data stores | RDS PostgreSQL, ElastiCache (Redis or Valkey), Amazon OpenSearch Service | You |
| 7 | Object storage and CDN | Amazon S3 + CloudFront (replaces Cloudflare R2 + Cloudflare CDN) | You |
| 8 | DNS | Stays at Hostinger. You add CNAME records by hand (ACM validation and application records). No Route 53 hosted zone | You |
| 9 | Domains | `justqlic.com` is the main domain. `justqlic.in` redirects to `justqlic.com` | You |
| 10 | Email | MSG91 sends OTP SMS and OTP email. Amazon SES sends notification and transactional email | You |
| 11 | Secrets | AWS Secrets Manager | You |
| 12 | Terraform | Code in `valuex-infra`, remote state in S3 with locking, applied by a GitHub Actions pipeline with approval | You |
| 13 | Branching and promotion | Trunk-based on `main`: merge deploys **Dev** automatically; **Staging** and **Prod** are reached by promoting the same image | You |
| 14 | Release cadence | Planned weekly release plus hotfixes at any time. Release day, time and freeze windows to be decided later. You approve and support releases for now | You |
| 15 | Security and quality | AWS WAF in front of the load balancer and CloudFront. SonarQube stays. Add image and dependency scanning in CI | You |
| 16 | Observability | As in `JustQlic_Observability_HLD_v2.2.md`: CloudWatch, Application Signals, X-Ray via OpenTelemetry (ADOT), CloudTrail, PostHog Cloud, Firebase Crashlytics, Langfuse disabled at launch, alerts by email | You |
| 17 | Recovery targets (Prod) | RPO 24 hours, RTO 4 hours, daily backups. No cross-region copy requested | You |
| 18 | Availability | Lowest cost first; add Multi-AZ later for Prod | You |
| 19 | Budgets | Dev INR 5,000, Staging INR 5,000, Prod INR 10,000 per month. You accepted design compromises (see section 11) | You |
| 20 | Staging | Smaller, simplified copy of Prod. Load tests (k6) run on a temporary scaled-up copy only when needed | You |
| 21 | Third parties that stay outside AWS | LiveKit Cloud (one project per environment), MSG91, OpenAI, Shiprocket, Firebase (FCM, Crashlytics), Google (sign-in, Places), PostHog Cloud | You |
| 22 | Payment gateway and Aadhaar provider | **Not chosen yet** | You |
| 23 | Mobile store accounts | **None yet** (advice in section 13) | You |
| 24 | GitHub plan | **GitHub Free.** This limits approval gates (see section 9.7) | You |
| 25 | AWS account state | You will create the Organization and the two accounts yourself | You |

### 1.1 Changes of 2026-12-09 (these override the sections below where they differ)

Detail: [Sprint 6A LLD](../LLD/Sprint-6A-Deployment-Observability-LLD.md), section 11 lists all 23 answers. The decisions in section 17 below are resolved by this table; D-06 (payment, escrow, Aadhaar providers), D-09, D-11 and D-16 stay open.

| # | Topic | Change |
|---|---|---|
| 26 | Budgets (row 19) | **Prod INR 31,000 per month. Dev and Staging INR 10,000 combined.** All planned services stay (no variant that drops a service). The section 11 estimate for Dev and Staging (about INR 11,400 to 15,800 with web and admin on Fargate) is above its ceiling and needs a decision |
| 27 | Terraform apply (row 12, section 9.5) | Approval before apply in **Dev, Staging and Prod** (GitHub Team environments) |
| 28 | GitHub plan (row 24, D-05) | **Team**; section 9.7 option 1 |
| 29 | Web and admin (D-04, section 9.4) | React apps that **need servers**: two extra Fargate services per environment (`web`, `admin`), CloudFront in front with the ALB as origin. Replaces static S3 hosting. Their deployment is planned now; the apps are built later (US-147) |
| 30 | Prod egress (D-02) | One NAT gateway |
| 31 | Redis engine (D-15) | ElastiCache for Valkey; one Prod backend task at launch, two only after the scheduled-job audit (US-137) |
| 32 | Cache and search sharing (D-10) | Dev and Staging share stores; the backend gets a Redis key prefix and a search index prefix |
| 33 | Staging X-Ray (section 4) | X-Ray on with low sampling in Staging; Application Signals off in Dev and Staging |
| 34 | PostHog | EU Cloud |
| 35 | Domains (D-01) | Option B, nested names; `www.justqlic.com` is the web address; apex and `justqlic.in` redirect |
| 36 | Retention (D-08) | RDS backups 7 days; logs 7, 14, 30 days |
| 37 | WAF (D-12) | Prod only |
| 38 | App ids (D-13) | `com.justqlic.app`, suffixes `.dev` and `.staging` |
| 39 | Dev providers (D-14) | Real MSG91 and real OpenAI with a spend cap |
| 40 | Mock guard (section 2, Spring profiles) | The code today refuses only payment and courier mocks outside dev and test. A new startup guard refuses all mocks and sandboxes in Prod (LLD section 4.6) |
| 41 | Buckets (section 7.5) | **Six** buckets per environment: the five listed plus `-listing-variants` |
| 42 | Coverage gates (section 9.3) | Built gates apply (backend 65% bundle, mobile 85%, AI 90%, story code above 90%), not 80% and 70% |

---

## 2. What changes compared with the current HLD and the code

| Area | Current design | New design | Work needed in code or docs |
|---|---|---|---|
| Orchestration | Kubernetes, 3 backend, 2 AI, 2 worker replicas | ECS Fargate services | Update HLD Part 6 sections 12, 13, 16. There is no separate worker image today: scheduled jobs run inside the backend and use `FOR UPDATE SKIP LOCKED`, so more than one backend task is safe for the jobs checked. Confirm every `@Scheduled` job before running 2 or more tasks |
| Environments | dev, staging, prod | Same | None |
| Object storage | Cloudflare R2 (`CloudflareR2ObjectStorageAdapter`, `OBJECT_STORAGE_PROVIDER=r2`) | S3 + CloudFront | The adapter already uses the AWS SDK `S3Client`, endpoint, region and path-style settings. Needed: run it against real S3 (blank endpoint, region `ap-south-1`, path-style off), use the **task IAM role** instead of `OBJECT_STORAGE_ACCESS_KEY_ID` and `SECRET_ACCESS_KEY`, and decide how existing `storage_provider = 'r2'` rows are handled. Update `Valuex-Object-Storage-Design-Decision.md` |
| Search | Local OpenSearch 2.17.1 | Amazon OpenSearch Service | Backend already takes `OPENSEARCH_URIS`, `OPENSEARCH_USERNAME`, `OPENSEARCH_PASSWORD`. Use fine-grained access control with an internal user |
| Realtime | WebSocket via the backend | Same, through the ALB | Set the ALB idle timeout above the app ping interval; confirm the ping interval in the realtime gateway |
| Observability | Not deployed | ADOT sidecar, CloudWatch, Application Signals, X-Ray | Implement `OBS-US-002` and the repo-level work in the observability HLD section 24 |
| Web | "React container" in the HLD | See decision D-04 | Static hosting on S3 + CloudFront is cheaper than a container if the web apps are single-page apps |
| Spring profiles | `dev`, `staging`, `prod` exist | Dev on `dev`, Staging on `staging`, Prod on `prod` | Mock providers (courier, payment, Aadhaar sandbox, Google mock, photo-search entitlement stub) are refused outside `dev` and `test`. Staging therefore needs real sandbox providers or the `stub` modes (decision D-07) |

---

## 3. Target architecture

```mermaid
flowchart TB
    U[Buyers, sellers, admins]
    subgraph Edge
      HK[Hostinger DNS - CNAME records only]
      CF[CloudFront - web, admin, media]
      WAFg[WAF - CloudFront scope, us-east-1]
      ALB[ALB - api]
      WAFr[WAF - regional]
    end
    subgraph VPC[VPC ap-south-1]
      subgraph ECS[ECS Fargate cluster]
        BE[backend + ADOT sidecar]
        AI[ai + ADOT sidecar]
      end
      RDS[(RDS PostgreSQL)]
      RED[(ElastiCache)]
      OS[(OpenSearch Service)]
    end
    S3[(S3 buckets: listing-media, listing-variants, profile-media, evidence, search-input, support-media)]
    SM[Secrets Manager]
    CW[CloudWatch Logs, Metrics, Application Signals, X-Ray]
    ECR[ECR]
    SES[SES]
    EXT[MSG91, OpenAI, LiveKit Cloud, Shiprocket, FCM, Google, PostHog, payment, Aadhaar]
    U --> HK --> CF
    HK --> ALB
    CF --> WAFg
    ALB --> WAFr --> BE
    BE --> AI
    BE --> RDS
    BE --> RED
    BE --> OS
    BE --> S3
    CF --> S3
    BE --> SES
    BE --> EXT
    AI --> EXT
    BE --> SM
    ECS --> CW
    ECR --> ECS
```

Key points:
- The AI service has no public endpoint. The backend reaches it by ECS Service Connect (or Cloud Map) name. It is protected by `INTERNAL_API_KEY` and a security group that only allows the backend.
- RDS, ElastiCache and OpenSearch have no public access. Security groups allow only the ECS tasks.
- CloudFront certificates and the CloudFront WAF **must be created in `us-east-1`**. Terraform therefore needs a second provider alias for `us-east-1`. Everything else is in `ap-south-1`.
- The ALB certificate is an ACM certificate in `ap-south-1`.
- Apex domain limit at Hostinger: a DNS host without ALIAS or CNAME-flattening cannot point `justqlic.com` (the apex) at CloudFront or an ALB. See decision D-01.

---

## 4. Environment matrix

| Item | Dev | Staging | Prod |
|---|---|---|---|
| AWS account | `nonprod` | `nonprod` | `prod` |
| Spring profile | `dev` | `staging` | `prod` |
| Network | One shared `nonprod` VPC, separate subnets and security groups per environment **[PROPOSED]** | same VPC | Own VPC |
| Fargate | backend 0.5 vCPU / 1 GB, ai 0.25 vCPU / 0.5 GB, 1 task each, scheduled | same size, scheduled | backend 1 vCPU / 2 GB, ai 0.5 vCPU / 1 GB, 1 task each at launch, autoscale to 2 **[PROPOSED]** |
| RDS PostgreSQL 16 | One shared instance `db.t4g.micro`, two databases (`dev`, `staging`), single-AZ, stopped outside working hours **[PROPOSED]** | (shared) | `db.t4g.small`, single-AZ, 50 GB gp3, automated backups, deletion protection **[PROPOSED]** |
| ElastiCache | One shared `cache.t4g.micro` node **[PROPOSED]**, key prefix per environment | (shared) | `cache.t4g.micro` node with auth token and in-transit encryption **[PROPOSED]** |
| OpenSearch Service 2.17 | One shared `t3.small.search` node, index prefix per environment **[PROPOSED]** | (shared) | `t3.small.search`, 1 node, 20 GB gp3 **[PROPOSED]** |
| S3 | Buckets `justqlic-dev-*` | `justqlic-staging-*` | `justqlic-prod-*` |
| WAF | Off | Off **[PROPOSED]** | On (ALB and CloudFront) |
| Application Signals and X-Ray | Off | X-Ray on (low sampling), Application Signals off **[DECIDED 2026-12-09]** | Both on |
| Web and admin (Fargate, 0.25 vCPU / 0.5 GB each) | 1 task each | 1 task each | 1 task each, scale to 2 **[DECIDED 2026-12-09]** |
| Log retention | 7 days | 14 days | 30 days (observability HLD section 20) |
| Domains | See D-01 | See D-01 | See D-01 |
| Budget | INR 10,000 combined (Dev and Staging) | (shared ceiling) | **INR 31,000** [DECIDED 2026-12-09] |

Sharing the data stores between Dev and Staging is a cost compromise. It couples two environments (a bad Dev load can slow Staging) and needs separate database names, index prefixes and Redis key prefixes. It is acceptable for non-production only. Confirm in D-10.

---

## 5. What Terraform creates and what you do by hand

| Resource | Terraform | Manual | Why |
|---|---|---|---|
| AWS Organization, member accounts, root users, MFA | No | Yes | One-time, console only |
| IAM Identity Center users and groups | Optional later | Yes at start | Needs the email invitations |
| Billing alerts and AWS Budgets | Yes | Create the first one by hand | Budgets are cheap to code once the account works |
| Terraform state bucket and GitHub OIDC provider | Yes (bootstrap run locally) | Run once from a laptop | Chicken and egg: state does not exist yet |
| VPC, subnets, routes, security groups, VPC endpoints | Yes | No | |
| RDS, ElastiCache, OpenSearch, S3, ECR, ECS, ALB, CloudFront, WAF | Yes | No | |
| ACM certificates | Yes (request) | **Add the validation CNAME at Hostinger** | DNS is external |
| Application DNS records (`api`, `www`, `admin`, `media`) | No | **Add CNAMEs at Hostinger** from Terraform outputs | DNS is external |
| SES domain identity and DKIM | Yes | **Add CNAMEs at Hostinger**, **request production access** in the console | DNS external, quota request is manual |
| Secrets Manager secret **containers** | Yes | No | |
| Secrets Manager secret **values** (API keys) | No | Yes | Values must never be in Git or Terraform state |
| SNS topic and email subscription | Yes | **Confirm the email link** | Subscriber must confirm |
| IAM roles for GitHub Actions (OIDC), ECS task roles | Yes | No | |
| Service quota increases | No | Yes if needed | Console or support request |
| Firebase, Google Cloud OAuth, Google Places, OpenAI, LiveKit, MSG91, PostHog, Shiprocket accounts and keys | No | Yes | Outside AWS |
| Play Console and Apple Developer accounts | No | Yes | Outside AWS |

---

## 6. Prerequisites and manual bootstrap (do these first)

### 6.1 AWS organization and accounts

1. Create one email address per account (do not reuse). Example names: `aws-root@justqlic.com` (management), `aws-nonprod@justqlic.com`, `aws-prod@justqlic.com`. **[OPEN]** confirm the real addresses.
2. Create the management account (root). Add an alternate billing, security and operations contact.
3. Turn on MFA for the root user of every account (hardware key or authenticator app). Do not create root access keys.
4. In the management account, enable **AWS Organizations** (all features) and create the two member accounts: `justqlic-nonprod` and `justqlic-prod`.
5. Enable **IAM Identity Center** in `ap-south-1`. Create groups `Admins`, `Developers`, `ReadOnly` and permission sets. Assign the groups to the accounts. Engineers use SSO, not IAM users.
6. In the management account enable **CloudTrail** as an organization trail to an S3 bucket in the management account (observability HLD 11.5).
7. Create an **AWS Budget** per account with email alerts at 50%, 80% and 100% of the monthly ceiling (INR 10,000 for `nonprod` total, INR 10,000 for `prod`) and enable **Cost Anomaly Detection**.
8. Add service control policies (optional, recommended): deny leaving the Organization, deny disabling CloudTrail, deny unused regions (allow `ap-south-1` and `us-east-1`).
9. Check **service quotas** for Fargate on-demand vCPU, ALB, and OpenSearch instances in both accounts.
10. Decide on AWS Support: Developer plan is low cost; Basic is free. **[OPEN]** D-11. Also check whether AWS Activate credits are available.

### 6.2 Domains at Hostinger

1. Keep DNS at Hostinger. Confirm which Hostinger account owns the domains and who has login.
2. No records are created yet. Terraform will output the exact records to add in section 10.
3. Set `justqlic.in` to redirect to `justqlic.com` (decision D-01 explains the HTTPS and apex limits).

### 6.3 GitHub

1. Repositories in `VSPL-New`: `valuex-backend`, `valuex-ai`, `valuex-mobile`, `valuex-web`, `valuex-infra` (empty today).
2. Decide the GitHub plan (D-05). On Free, private repositories do not have protected environments, required reviewers or branch protection.
3. Store only role ARNs and non-secret IDs as repository variables. **No AWS access keys.** AWS access uses OIDC (section 9.2).

### 6.4 Third-party accounts (one set per environment)

| Service | Create per environment | Notes |
|---|---|---|
| Firebase | Projects `justqlic-dev`, `justqlic-staging`, `justqlic-prod` | Android apps with package suffixes; Crashlytics and Performance; FCM service-account JSON for each environment goes to Secrets Manager (`FCM_SERVICE_ACCOUNT_JSON`) |
| Google Cloud | OAuth clients (Web, Android with signing SHA-1, iOS) and a restricted Places API key per environment | Backend env: `GOOGLE_CLIENT_ID_WEB`, `GOOGLE_CLIENT_ID_ANDROID`, `GOOGLE_CLIENT_ID_IOS`, `GOOGLE_PLACES_SERVER_API_KEY`, `GOOGLE_ADDRESS_API_KEY` |
| OpenAI | One project and key per environment with a monthly spend cap | `OPENAI_API_KEY` for the AI service |
| LiveKit Cloud | Projects `valuex-dev`, `valuex-staging`, `valuex-prod` (as in `valuex-infra/docs/calls.md`) | `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET` |
| MSG91 | One widget per environment if allowed; **DLT registration** (sender ID, templates) is mandatory for SMS in India and takes time | `MSG91_AUTH_KEY`; the widget id and widget token are in the mobile build |
| Shiprocket | Staging uses sandbox or the `stub` mode; Prod needs the real account | `SHIPROCKET_API_EMAIL`, `SHIPROCKET_API_PASSWORD`, `SHIPROCKET_WEBHOOK_TOKEN`. The webhook URL must be public over HTTPS: `https://api.<domain>/...` |
| PostHog Cloud | One project per environment | Public project key goes into the app configuration |
| Payment gateway and escrow | **Not chosen** | Prod blocker (D-06) |
| Aadhaar verification | **Not chosen** | Prod blocker (D-06) |

---

## 7. Terraform design

### 7.1 Repository layout (`valuex-infra`) **[PROPOSED]**

```text
valuex-infra/
  README.md
  docs/                      # runbooks, existing calls.md
  bootstrap/
    nonprod/                 # state bucket, GitHub OIDC provider and roles (run once, locally)
    prod/
  modules/
    network/                 # VPC, subnets, route tables, endpoints, security groups
    data-postgres/           # RDS
    data-redis/              # ElastiCache
    data-search/             # OpenSearch Service
    storage-media/           # S3 buckets, lifecycle, CORS, CloudFront OAC
    edge-web/                # CloudFront for web, admin, media; ACM (us-east-1)
    edge-api/                # ALB, ACM (ap-south-1), WAF
    ecr/
    ecs-cluster/
    ecs-service/             # task definition, service, autoscaling, ADOT sidecar, logs
    secrets/                 # secret containers and IAM read policies
    ses/
    observability/           # log groups, alarms, SNS, dashboards, Application Signals
    github-oidc/             # roles for CI/CD
  live/
    nonprod/
      shared/                # VPC, shared RDS/Redis/OpenSearch, ALB, ECR, cluster
      dev/                   # services, buckets, secrets, CloudFront for Dev
      staging/
    prod/
      all/
  .github/workflows/         # terraform-plan, terraform-apply
```

### 7.2 State and conventions **[PROPOSED]**

- State bucket per account: `justqlic-tfstate-<account-id>`, versioned, encrypted, public access blocked. Key: `<stack>/terraform.tfstate`.
- Terraform 1.11 or newer with `use_lockfile = true` (S3 native locking, no DynamoDB table).
- Pin provider and module versions. Run `terraform fmt`, `validate`, `tflint` and a security scan (`checkov` or `tfsec`) in CI.
- Naming: `justqlic-<env>-<component>`. Mandatory tags: `Project=justqlic`, `Env`, `Owner`, `CostCenter`, `ManagedBy=terraform`.
- Terraform owns the ECS service and the **first** task definition. The CD pipeline registers new task-definition revisions. Use `lifecycle { ignore_changes = [task_definition] }` on the service so Terraform and the pipeline do not fight over the image.
- Secrets: Terraform creates secret containers only. Values are entered by hand (or generated by RDS-managed master secrets).

### 7.3 Network **[PROPOSED]**

| Item | `nonprod` | `prod` |
|---|---|---|
| VPC CIDR | `10.10.0.0/16` | `10.20.0.0/16` |
| Subnets | 2 public (ALB, tasks), 2 private data (RDS, cache, search) | 2 public (ALB, NAT), 2 private app, 2 private data |
| Internet egress for tasks | Tasks in public subnets with public IPs and locked-down security groups (no NAT cost) | One NAT gateway in one AZ at launch (D-02) |
| Endpoints | S3 gateway endpoint (free); add ECR, Secrets Manager and CloudWatch endpoints only if NAT is removed in Prod | same |
| Security groups | `alb`, `backend`, `ai`, `rds`, `redis`, `opensearch`. Only `alb` accepts 443 from the internet. `backend` accepts 8080 from `alb`. `ai` accepts 8000 from `backend`. `rds` 5432, `redis` 6379, `opensearch` 443 from `backend` and `ai` only | same |

### 7.4 Apply order (stacks)

1. `bootstrap/<account>`: state bucket, OIDC provider, Terraform roles.
2. `network`
3. `data` (RDS, ElastiCache, OpenSearch) and `storage` (S3)
4. `ecr`, `ecs-cluster`, `edge-api` (ALB, ACM, WAF)
5. `secrets` (containers)
6. `edge-web` (CloudFront, ACM in `us-east-1`)
7. `ecs-service` for backend and ai
8. `observability` (log groups, alarms, SNS, dashboards)
9. `github-oidc` deploy roles

### 7.5 Key settings per component

| Component | Settings |
|---|---|
| RDS | PostgreSQL 16, private subnets, encryption on, `manage_master_user_password = true`, automated backups (retention in D-08), deletion protection and final snapshot in Prod, parameter group with `rds.force_ssl=1`, `log_min_duration_statement`, Performance Insights (7-day free tier) |
| ElastiCache | Redis OSS 7 or Valkey 8 (D-09), encryption in transit and at rest, auth token in Secrets Manager, no replicas at launch. The backend needs `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`; verify TLS support in the Spring Data Redis config before enabling in-transit encryption |
| OpenSearch | 2.17, VPC domain, encryption at rest and node-to-node, HTTPS only, fine-grained access control with an internal master user in Secrets Manager, EBS gp3, daily automated snapshot |
| S3 | Buckets: `listing-media`, `profile-media`, `evidence`, `search-input`, `support-media` per environment (the same five the local setup creates). Block public access, versioning, SSE-S3, lifecycle rules (evidence and order-proof retention as per the order design), CORS for direct uploads from the apps. Public listing images are served only through CloudFront (Origin Access Control) |
| CloudFront | Distributions: web, admin, media. TLS 1.2+, HTTP/2 and 3, compress, cache policy for media (long TTL, versioned keys), security response headers policy, default root object, SPA fallback for web and admin |
| ALB | HTTPS 443 only, HTTP redirects to HTTPS, idle timeout above the realtime ping interval, health check path `/actuator/health`, access logs to S3 (short retention) |
| WAF | AWS managed core rule set, known bad inputs, IP reputation, rate-based rule per IP. Keep the application's own rate limits as the second layer |
| ECR | Immutable tags, scan on push, lifecycle policy (keep the last N images and every released one) |
| ECS | Cluster with Service Connect namespace, Container Insights off in non-production, deployment circuit breaker with rollback on, `desired_count` and autoscaling on CPU and request count, task role with least privilege (S3 buckets of that environment only, SES send, Secrets read), execution role pulls secrets and images |
| SES | Domain identity `justqlic.com` with DKIM, MAIL FROM subdomain, configuration set, bounce and complaint notifications to SNS, request production access |

---

## 8. Application configuration per environment

Values come from Secrets Manager (secrets) or ECS task environment (non-secrets). Environment variable names are the ones the backend and AI service already read.

| Variable | Dev | Staging | Prod |
|---|---|---|---|
| `SPRING_PROFILE` | `dev` | `staging` | `prod` |
| `DATABASE_URL`, `DATABASE_USERNAME`, `DATABASE_PASSWORD` | Shared RDS, DB `justqlic_dev` | Shared RDS, DB `justqlic_staging` | Prod RDS |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` | Shared Redis | Shared Redis | Prod Redis |
| `OPENSEARCH_URIS`, `OPENSEARCH_USERNAME`, `OPENSEARCH_PASSWORD`, index prefix | Shared, prefix `dev` | Shared, prefix `staging` | Prod domain |
| `JWT_SECRET` | Own secret per environment | same | same (never share across environments) |
| `CORS_ORIGIN_WEB`, `CORS_ORIGIN_ADMIN`, `REALTIME_ALLOWED_ORIGINS` | Dev web and admin hosts | Staging hosts | Prod hosts |
| `OBJECT_STORAGE_PROVIDER` and region, bucket prefix, `MEDIA_CDN_BASE_URL` | S3, `ap-south-1`, `justqlic-dev`, Dev CDN host | `justqlic-staging` | `justqlic-prod` |
| `OTP_SMS_PROVIDER`, `OTP_EMAIL_PROVIDER` | D-14 (mock or MSG91) | MSG91 | MSG91 |
| `AADHAAR_PROVIDER` | `sandbox` | provider sandbox (D-06, D-07) | provider live (D-06) |
| `PAYMENT_PROVIDER`, `ESCROW_PROVIDER` | `mock` / `internal` | provider sandbox (D-06, D-07) | provider live (D-06) |
| `SHIPPING_PROVIDER` | `mock` | `stub` or Shiprocket sandbox (D-07) | `shiprocket` |
| `RTC_PROVIDER`, `CALLS_ENABLED`, `LIVEKIT_*` | `livekit` with the Dev project | Staging project | Prod project |
| `PUSH_PROVIDER`, `FCM_SERVICE_ACCOUNT_JSON` | `fcm` with the Dev Firebase project | Staging project | Prod project |
| `GOOGLE_OAUTH_PROVIDER` | `mock` allowed | `http` (real) | `http` (real) |
| `VALUEX_AI_ENABLED`, `AI_GATEWAY_BASE_URL`, `AI_GATEWAY_API_KEY`, `VALUEX_INTERNAL_API_KEY` | Service Connect name of the AI service | same | same |
| `PHOTO_SEARCH_ENTITLEMENT_STUB` | `true` allowed | `false` | **must be absent**; the backend refuses to start with it in `prod` |
| `MEDIA_VARIANT_PROCESSOR` | `vips` | `vips` | `vips` (set in production as the Dockerfile notes) |
| `CHECKOUT_ENABLED` | `true` | `true` | `true` only after payment and escrow go live |
| `OTEL_*`, `APP_ENV`, `SERVICE_NAME`, `LOG_LEVEL` | Observability HLD section 25 | same | same |

Rules:
- Dev-only switches are never set in Prod (`PHOTO_SEARCH_ENTITLEMENT_STUB`, `mock` providers, `sandbox` Aadhaar).
- Secrets are never printed in logs or Terraform output.
- Every environment uses its own `INTERNAL_API_KEY`/`AI_GATEWAY_API_KEY`. In the AWS environments this is a persistent secret, not a value generated at start-up as in the local script.

---

## 9. CD pipeline

### 9.1 Overview

```mermaid
flowchart LR
    PR[Pull request] --> CI[CI: build, test, Sonar, image and dependency scan]
    CI --> M[Merge to main]
    M --> B[Build image once, tag with commit SHA, push to ECR nonprod]
    B --> DD[Deploy Dev automatically]
    DD --> S1[Smoke test Dev]
    S1 --> P1[Promote to Staging: workflow_dispatch with image SHA]
    P1 --> S2[Deploy Staging, smoke and regression tests]
    S2 --> P2[Promote to Prod: tagged release, approval]
    P2 --> CP[Copy same image digest to Prod ECR]
    CP --> DP[Deploy Prod, smoke test, watch alarms]
    DP --> RB{Healthy?}
    RB -- no --> RO[Rollback to previous task definition]
```

Principles:
- **Build once, promote the same image.** Staging and Prod run the exact digest that passed in the previous environment. Nothing is rebuilt.
- Configuration is injected at run time from the environment (task definition, Secrets Manager), never baked into the image.
- A deployment is only "done" when ECS reports a steady state and the post-deploy smoke test passes.

### 9.2 AWS access from GitHub (no long-lived keys)

1. Terraform creates the GitHub OIDC identity provider (`token.actions.githubusercontent.com`) in each account.
2. Roles: `gha-terraform-plan` (read-only), `gha-terraform-apply`, `gha-deploy-dev`, `gha-deploy-staging`, `gha-deploy-prod`, `gha-ecr-push`.
3. Trust policies check the token `sub` claim. Examples: Dev deploy role trusts `repo:VSPL-New/valuex-backend:ref:refs/heads/main`; Prod deploy role trusts only `repo:VSPL-New/valuex-backend:ref:refs/tags/v*`.
4. Repository variables (not secrets) hold the role ARNs and account IDs.

### 9.3 Workflows per service repository

The existing workflows are `backend-ci.yml`, `ai-ci.yml`, `web-ci.yml`, `mobile-ci.yml`. They build and test; the backend job builds a Docker image on `main` but does not push or deploy.

| Workflow | Trigger | Steps |
|---|---|---|
| `ci` (exists) | Pull request | Compile, tests, coverage gate (backend 80%, mobile and web 70% per HLD), SonarQube, add dependency scan (Dependabot, OWASP or Trivy filesystem scan) |
| `build-image` | Push to `main` | Build the image, scan it (Trivy), push to ECR `nonprod` tagged `sha-<commit>`, attach the SBOM, output the digest |
| `deploy-dev` | After `build-image` | Render the task definition with the new image, register it, update the Dev service, wait for steady state, run the smoke test |
| `promote` | `workflow_dispatch`, inputs: `environment` (staging or prod), `image_sha` | Verify the image digest was deployed to the previous environment and its smoke test passed. For Prod: copy the image digest to the Prod ECR, assume the Prod role, deploy, smoke test |
| `release` | Push of a tag `vX.Y.Z` | Create the GitHub Release with notes, trigger `promote` to Prod after approval |
| `rollback` | `workflow_dispatch`, input: `environment`, `task_definition_revision` | Point the service back at an earlier revision |

### 9.4 Deployment mechanics

- ECS rolling update with **minimum healthy 100% and maximum 200%**, health check grace period set to the backend start-up time, **deployment circuit breaker with automatic rollback**.
- With one task in Prod a deployment briefly runs two tasks. This causes no downtime for stateless requests; WebSocket connections reconnect (the app already reconnects and re-reads). Blue/green through CodeDeploy is optional later.
- **Database migrations:** the backend runs Flyway at start. Rules: every migration is backward compatible with the previous app version (add before use, remove after the next release). No destructive change in the same release as the code that stops using it. Large data migrations run as a separate one-off ECS task before the release.
- AI service deploys the same way, independently of the backend.
- **Web and admin (servers, decided 2026-12-09):** each app is a container image built once, pushed to ECR and deployed as its own Fargate service like the backend; environment values (API URL, PostHog key) are task environment variables, so the image is the same in every environment. CloudFront sits in front with the ALB as origin, protected by a secret origin header. The previous static S3 design is dropped (D-04).

### 9.5 Terraform pipeline (`valuex-infra`)

| Event | Action |
|---|---|
| Pull request | `fmt`, `validate`, `tflint`, security scan, `plan` for each changed stack posted as a comment |
| Merge to `main` | `plan`, then `apply` for Dev, Staging and Prod stacks **only after approval** (changed 2026-12-09; was automatic for Dev and Staging) |

Applies run with the `gha-terraform-apply` role of the target account. Plans use the read-only role.

### 9.6 Smoke and regression tests

- Smoke (after every deploy): `GET /actuator/health`, a public listing search, a login with a test account, a listing detail read, the realtime ticket call, an AI health call. Prod smoke tests are read-only and use a dedicated test account.
- Staging regression: a short scripted checklist (manual or automated) for the release candidate.
- Load tests (k6): on a temporary scaled-up copy of Staging, before major releases (observability HLD section 23).

### 9.7 Prod approval on GitHub Free

On GitHub Free, private repositories cannot use environment protection rules, required reviewers or branch protection. Options:

| Option | Gate | Weakness |
|---|---|---|
| **Upgrade the organization to GitHub Team** (recommended) | Environment `production` with required reviewers; branch and tag protection | A per-user monthly cost |
| Stay on Free | A manual-approval step inside the workflow (an issue-based approval action) plus the AWS trust condition that only tags `v*` can assume the Prod role | Anyone who can push a tag can attempt a deploy; the in-workflow approval is the only human gate |

See decision D-05.

### 9.8 Notifications and records

- Failures and Prod deploys send email through SNS. Each Prod deploy is recorded as a GitHub Release with the image digests, commit range and links.
- No secrets in workflow logs. Use masked values only.

---

## 10. Step-by-step: building the environments

Each step states who does it (**T** = Terraform or pipeline, **M** = manual) and how to verify. Do Dev first, then Staging, then Prod.

### Phase 0: Decisions and accounts
| # | Who | Action | Verify |
|---|---|---|---|
| 0.1 | You | Answer the open decisions in section 17 | Decisions recorded in section 1 |
| 0.2 | M | Create the Organization and the two accounts (6.1) | Accounts visible in Organizations; SSO login works |
| 0.3 | M | Root MFA, budgets, cost anomaly detection, org CloudTrail | Budget alerts arrive by test email |
| 0.4 | M | Create the Firebase, Google, OpenAI, LiveKit, PostHog and MSG91 per-environment accounts (6.4) | Keys available to enter into Secrets Manager |

### Phase 1: Terraform bootstrap (per account)
| # | Who | Action | Verify |
|---|---|---|---|
| 1.1 | M | Install Terraform 1.11+, AWS CLI, sign in with SSO | `aws sts get-caller-identity` shows the right account |
| 1.2 | T (local, once) | `bootstrap/nonprod` and `bootstrap/prod`: state bucket, GitHub OIDC provider, Terraform roles | Bucket exists; role can be assumed from GitHub |
| 1.3 | T | Move `valuex-infra` into CI: `terraform-plan` and `terraform-apply` workflows | A pull request shows a plan comment |

### Phase 2: Network and data (Dev and Staging, shared)
| # | Who | Action | Verify |
|---|---|---|---|
| 2.1 | T | `network` for `nonprod` | Subnets, security groups, S3 endpoint exist |
| 2.2 | T | `data`: shared RDS, ElastiCache, OpenSearch | Status available; not publicly reachable |
| 2.3 | M | From a temporary task or bastion-free tool (ECS Exec), create the `justqlic_dev` and `justqlic_staging` databases and roles | `psql` connects with the secret |
| 2.4 | T | `storage`: S3 buckets and lifecycle for Dev and Staging | Buckets exist; public access blocked |

### Phase 3: Platform
| # | Who | Action | Verify |
|---|---|---|---|
| 3.1 | T | ECR, ECS cluster, Service Connect namespace | Cluster active |
| 3.2 | T | `edge-api`: ALB, security groups, ACM certificate request in `ap-south-1` | Certificate pending validation |
| 3.3 | M | At Hostinger add the ACM validation CNAMEs (Terraform output) | Certificate becomes Issued |
| 3.4 | T | Re-run to attach the HTTPS listener | ALB answers 503 or 404 over HTTPS |
| 3.5 | T | `edge-web`: ACM in `us-east-1`, CloudFront for web, admin, media | Distribution deployed |
| 3.6 | M | At Hostinger add the CNAMEs for the CloudFront and ALB host names (Terraform output) | `https://api.<host>` resolves |

### Phase 4: Secrets and configuration
| # | Who | Action | Verify |
|---|---|---|---|
| 4.1 | T | Secret containers per environment | Secrets listed, empty |
| 4.2 | M | Enter the secret values in the console or CLI (section 8 list) | Version exists; no value in Git |
| 4.3 | T | Task roles allow reading only that environment's secrets | A test task reads its own secret and not another's |

### Phase 5: Services and first deploy (Dev)
| # | Who | Action | Verify |
|---|---|---|---|
| 5.1 | T | `ecs-service` for backend and ai in Dev with a placeholder image | Service created |
| 5.2 | T | CI `build-image` pushes the first image; `deploy-dev` runs | Task running; `GET /actuator/health` returns UP; Flyway applied |
| 5.3 | M | Add the Dev Hostinger CNAME for the Dev API and CloudFront hosts if not done | App reaches Dev over HTTPS |
| 5.4 | T | Web and admin images deploy to their Dev Fargate services behind CloudFront (when the apps exist; a placeholder container answering `/healthz` until then) | Web loads, calls the Dev API |
| 5.5 | M | Point a Dev mobile build at the Dev API (section 13) and run the smoke checklist | Login, search, listing, chat work |

### Phase 6: Staging
Repeat 5.1 to 5.5 for Staging using `promote` with the Dev-validated image.

### Phase 7: Prod
| # | Who | Action | Verify |
|---|---|---|---|
| 7.1 | T | `bootstrap/prod`, `network`, `data`, `storage` in the Prod account | Same checks as Phase 2 |
| 7.2 | T | `ecr`, `ecs-cluster`, `edge-api` (with WAF), `edge-web` (with WAF in `us-east-1`) | |
| 7.3 | M | Hostinger CNAMEs for ACM and the Prod hosts | Certificates Issued |
| 7.4 | M | Prod secrets entered (real providers) | Values present |
| 7.5 | M | SES: add DKIM and MAIL FROM records at Hostinger; **request production access** | Identity verified; out of sandbox |
| 7.6 | T/M | First Prod release by `promote` with approval | Smoke test passes |
| 7.7 | M | Run the go-live checklist (section 14.5) | All items ticked |

### Phase 8: Observability
| # | Who | Action | Verify |
|---|---|---|---|
| 8.1 | T | Log groups `/justqlic/<env>/<service>` with retention (7, 14, 30 days) | Logs arrive in JSON |
| 8.2 | T | ADOT sidecars, Application Signals and X-Ray in Prod | Service map and traces visible |
| 8.3 | T | Alarms (ECS tasks, 5xx, latency, RDS CPU, connections and storage, Redis memory and evictions, OpenSearch status, SES bounces, budget) to SNS | Test alarm delivers an email |
| 8.4 | M | Confirm the SNS email subscription | Subscription confirmed |
| 8.5 | M | PostHog and Firebase projects connected per environment | Events and crashes appear in the right project |
| 8.6 | T | Dashboards (platform health, listing funnel, payments, shipping, communication, AI) | Dashboards render |

---

## 11. Cost plan and the budget gap

All numbers are **indicative monthly USD list prices in `ap-south-1`, on-demand, 730 hours**, to be checked with the AWS Pricing Calculator before approval. Conversion used only for this estimate: INR 88 per USD.

### 11.1 Estimate

| Component | Dev + Staging (shared) | Prod (lean) |
|---|---|---|
| Application Load Balancer | 20 (one shared) | 20 |
| NAT gateway | 0 (tasks in public subnets) | 41 + data (D-02) |
| Fargate (backend, ai; sidecars) | 12 to 25 (scheduled office hours) | 75 to 90 |
| Public IPv4 addresses for tasks | 5 to 15 | 0 (with NAT) or 8 |
| RDS PostgreSQL | 16 (one shared micro, stopped off-hours, storage always billed) | 32 |
| ElastiCache | 12 (one shared micro, cannot be stopped) | 12 |
| OpenSearch Service | 28 (one shared small node, cannot be stopped) | 30 |
| WAF | 0 | 10 to 20 |
| CloudWatch logs, Application Signals, X-Ray | 5 to 8 | 15 to 30 |
| Secrets Manager (about 20 secrets per environment) | 8 to 16 | 8 |
| S3, CloudFront, ECR, SES, data transfer | 5 | 8 to 15 |
| **Total (USD)** | **about 110 to 150** | **about 250 to 300** |
| **Total (INR)** | **about 9,700 to 13,200** | **about 22,000 to 26,400** |
| **Your ceiling (updated 2026-12-09)** | **INR 10,000 combined** | **INR 31,000** |

Update 2026-12-09: with all planned services kept, web and admin on Fargate, a Prod NAT gateway and Valkey, the Sprint 6A LLD (section 9.3) re-estimates Dev and Staging at about USD 130 to 180 (INR 11,400 to 15,800) and Prod at about USD 290 to 350 (INR 25,500 to 30,800). Prod fits the INR 31,000 ceiling. Dev and Staging do not fit INR 10,000 at the upper end and need a decision.

Conclusions:
- Dev plus Staging **can approach** the combined ceiling only with the shared data stores, no NAT and scheduled shutdown (section 11.2).
- Prod cannot be built for INR 10,000 with the services you chose. The cheapest defensible Prod (D-02 no NAT, one WAF, no Application Signals, single task) is about USD 170 to 190 (INR 15,000 to 16,700).
- Fargate Spot and Savings Plans can reduce Prod compute later; a Compute Savings Plan needs a commitment, so do not buy it until usage is known.

### 11.2 Cost controls to build in
1. Scheduled stop for Dev and Staging: EventBridge Scheduler sets ECS desired count to 0 and stops RDS on weekday nights and weekends. RDS restarts automatically after 7 days, so the schedule must stop it again.
2. No NAT in non-production; one NAT at most in Prod.
3. One ALB shared by Dev and Staging with host-based rules.
4. Short log retention, no debug logging, no trace sampling above the observability HLD guidance.
5. Per-account budgets with 50, 80 and 100% alerts and Cost Anomaly Detection.
6. A monthly cost review by service and environment (observability HLD section 22).

---

## 12. Security baseline

- Separate AWS accounts for Prod and non-production; no shared credentials; SSO only; no IAM users for people.
- All data stores in private subnets; encryption at rest (AWS-managed keys at launch; customer-managed KMS keys later) and in transit.
- WAF on the ALB and on CloudFront in Prod; security response headers on CloudFront; HTTPS only; HSTS.
- Least-privilege task roles per service and per environment; no static AWS keys in the app after the S3 change.
- Secrets only in Secrets Manager; rotation for the RDS master secret.
- Aadhaar data handling follows the existing rule (hash only, never raw; see HLD Part 6 section 6). Confirm legal review before Prod.
- ECR scan on push and Trivy in CI; Dependabot for dependencies; SonarQube quality gate must pass.
- CloudTrail organization trail; GuardDuty and AWS Config were not selected. They can be added later.
- Telemetry privacy rules from the observability HLD section 21 apply (no PII, masked session replay).

---

## 13. Mobile app release

### 13.1 Environments and builds **[PROPOSED]**
- Three Android build flavors: `dev`, `staging`, `prod`, with different application ids (decided 2026-12-09: `com.justqlic.app.dev`, `com.justqlic.app.staging`, `com.justqlic.app`) so they install side by side.
- Config files (the app already uses `--dart-define-from-file`): `config/dev.json`, `config/staging.json`, `config/prod.json` with the API base URL, Google and Firebase settings, PostHog key and `ENV`. Prod must use HTTPS and the real providers (the app already rejects mock modes in Prod).
- One Firebase project and `google-services.json` per flavor.
- MSG91 widget id and token and the Places key are visible in the app binary: restrict the keys by app signature and package, and inject them at build time (the README says the same).

### 13.2 Store accounts (none exist yet; advice)
| Item | Action |
|---|---|
| Google Play Console | One-time registration fee. New personal accounts may have a testing requirement before production; an organization account has a verification step with a legal entity (ValueQuo Solutions Pvt. Ltd.). Start early because verification takes days |
| Apple Developer Program | Yearly fee, organization enrollment needs a D-U-N-S number. iOS push (APNs key) is on hold until this exists |
| App signing | Use Play App Signing. Keep the upload keystore in a secure vault, not in Git. Store its passwords as repository secrets |

### 13.3 Release channels
| Environment | Android | iOS (when the account exists) |
|---|---|---|
| Dev | Firebase App Distribution or direct APK to the team | TestFlight internal |
| Staging | Play internal testing track | TestFlight |
| Prod | Play closed testing, then production with a **staged rollout** (for example 10%, 50%, 100%) | App Store phased release |

### 13.4 Rules
- The backend must stay compatible with at least the last two released mobile versions (migrations and APIs are backward compatible; the API is versioned `/api/v1`).
- A minimum-supported-version check and a forced update screen are needed before the first Prod release **[OPEN, no story exists]**.
- Store review adds lead time (Play: hours to days; App Store: about a day or two). Plan mobile releases separately from the weekly backend release.

---

## 14. Release management

### 14.1 Roles (for now)
| Role | Person |
|---|---|
| Release manager and Prod approver | You |
| DevOps owner and on-call | You (decision D-09 asks you to confirm and, later, name more people) |

### 14.2 Cadence
- **Planned release: weekly.** Day, time (IST), code-freeze and change-freeze windows: to be decided later (D-09).
- **Hotfix:** allowed at any time with the shortened path in 14.4.
- Each service has its own version: `vMAJOR.MINOR.PATCH` for backend, ai and web; mobile uses `versionName` and a growing `versionCode`. Every Prod deploy creates a GitHub Release.

### 14.3 Weekly release process
1. **Scope:** list the merged changes since the last release (from GitHub). Anything that is not ready stays behind a setting or is not promoted.
2. **Staging:** `promote` the chosen image SHAs of backend, ai and web to Staging. Run the smoke test and the regression checklist. Record the result.
3. **Release candidate:** if Staging passes, tag `vX.Y.Z`. The release notes list changes, migrations, config or secret changes and known risks.
4. **Go or no-go checklist:** CI green; Sonar gate passed; scans clean; Staging checklist signed off; migrations backward compatible; new secrets and settings present in Prod; rollback revision known; nobody is changing infrastructure at the same time; alarms healthy.
5. **Prod deploy:** approve and run `promote` to Prod. The pipeline copies the same image digest to the Prod ECR, deploys, runs the smoke test.
6. **Watch:** for 30 minutes check the dashboards: 5xx rate, latency, task restarts, RDS CPU and connections, OpenSearch status, queue and job logs, payment and shipping integration metrics (when live), crash-free sessions.
7. **Close:** publish the release notes, update the release record, post-release review for incidents.

### 14.4 Hotfix path
1. Branch from `main`, fix, open a pull request, CI must pass.
2. Merge, auto-deploy to Dev, smoke test.
3. Promote straight to Staging for a short targeted test, then to Prod with approval. Tag `vX.Y.Z` (patch).
4. Review within one working day. If the problem is a migration, forward-fix; do not edit applied Flyway migrations.

### 14.5 Prod go-live checklist (first launch)
- Payment gateway, escrow provider and Aadhaar provider chosen, integrated and tested (blocker, D-06).
- All Prod secrets set; no mock or stub mode active; Swagger disabled (already in `application-prod.yml`).
- Domains and certificates active; `justqlic.in` redirects; HSTS enabled.
- SES out of the sandbox; MSG91 DLT templates approved; Shiprocket live with a reachable webhook.
- Backups enabled, one **restore test** done and timed against the 4-hour RTO.
- WAF in block mode after a count-mode soak.
- Alarms and email subscription tested; dashboards ready; on-call known.
- Load test run on a temporary scaled-up Staging.
- Legal and privacy review (Aadhaar, data protection, terms, escrow claims).
- Mobile apps in the stores with a staged rollout.

### 14.6 Rollback
| Situation | Action |
|---|---|
| Deploy fails health checks | ECS circuit breaker rolls back automatically |
| Bad release found after deploy | Run `rollback` to the previous task-definition revision (minutes). The previous image is still in ECR |
| Bad migration | Forward-fix. Restore from backup only if data is damaged (RTO 4 hours, RPO 24 hours) |
| Bad mobile release | Halt the staged rollout; ship a hotfix build; keep the backend compatible |
| Infrastructure change breaks something | Revert the Terraform pull request and apply; state is versioned in S3 |

### 14.7 Backup and recovery
- RDS automated backups with retention decided in D-08, plus a manual snapshot before every release that has a migration.
- S3 versioning and lifecycle; OpenSearch can be rebuilt from PostgreSQL by the reindex and reconcile jobs, so no separate backup is required beyond the daily snapshot.
- Restore runbook in `valuex-infra/docs`; a restore test each quarter.
- DR for a regional outage is not in scope (no cross-region copy requested). Terraform lets you rebuild the stack in another region if ever needed, with data restored from backup.

### 14.8 Incident handling
Severity levels, alert routing (email only for now) and the post-incident review follow the observability HLD section 16 and 17. Alerts must carry the context fields listed there.

---

## 15. Work items in the repositories before go-live

| # | Repo | Item |
|---|---|---|
| W1 | valuex-backend | Run the media adapter against S3 with IAM role credentials; add a provider name that is not `r2` or document that `r2` means any S3-compatible store; migration plan for old `storage_provider` rows |
| W2 | valuex-backend | Health check endpoint for ALB and ECS (use `/actuator/health`; confirm it does not leak details in `prod`, it does not) |
| W3 | valuex-backend | Verify TLS settings for Redis (in-transit) and OpenSearch (HTTPS and basic auth) |
| W4 | valuex-backend, valuex-ai | JSON logging, OpenTelemetry, correlation filter, metrics as in the observability HLD (`OBS-US-002`) |
| W5 | valuex-backend | Audit every `@Scheduled` job for multi-instance safety before running more than one Prod task |
| W6 | valuex-backend | Staging behaviour: decide which providers run in `staging` because mock modes are refused there |
| W7 | valuex-backend, valuex-ai | Replace per-start random internal keys with persistent secrets (`INTERNAL_API_KEY`, `AI_GATEWAY_API_KEY`) |
| W8 | valuex-web | Decide static SPA vs server rendering (D-04); runtime `config.json`; `web-ci.yml` to build one artifact |
| W9 | valuex-mobile | Flavors, per-environment config files, Firebase files, signing, store build workflow, forced-update check |
| W10 | valuex-infra | Everything in section 7 plus the two Terraform workflows |
| W11 | all | CI additions: image scan, dependency scan, SBOM, push to ECR |
| W12 | Documents | Update HLD Part 6 (sections 12 to 19) and the object-storage decision to match this plan; add the release record template |

---

## 16. Suggested delivery order

1. Decisions (section 17) and AWS accounts (Phase 0).
2. Terraform bootstrap, network, data, platform for **Dev**.
3. Backend and AI to Dev through CD; S3 adapter change (W1); web static hosting.
4. Staging by promotion; regression checklist; Hostinger records.
5. Observability work (W4) and alarms.
6. Payment and Aadhaar providers integrated (D-06).
7. Prod build, restore test, load test, go-live checklist, staged mobile release.

---

## 17. Open decisions (need your answer)

| ID | Decision | Options and my recommendation |
|---|---|---|
| **D-01** | Domain names, and the apex limit at Hostinger | **Option A, flat names:** Prod `www.justqlic.com` (web), `api.justqlic.com`, `admin.justqlic.com`, `media.justqlic.com`; Staging `www-staging...`, `api-staging...`; Dev with `-dev`. One wildcard certificate `*.justqlic.com`. **Option B, nested names (recommended):** Prod as above; Staging `staging.justqlic.com`, `api.staging.justqlic.com`, `admin.staging.justqlic.com`, `media.staging.justqlic.com`; Dev under `dev.justqlic.com`. One wildcard certificate per environment, clean cookie separation, and each environment can later be delegated to Route 53 with no app change. **Apex:** Hostinger without ALIAS cannot point `justqlic.com` itself at CloudFront. Either (i) make `www.justqlic.com` the real address and redirect the apex to it using Hostinger's redirect, or (ii) move DNS to Route 53 later. `justqlic.in` redirect has the same limit |
| **D-02** | Prod internet egress | NAT gateway (about USD 41 plus data, private tasks, recommended for security) or tasks in public subnets with locked-down security groups (cheaper) |
| **D-03** | Prod budget | Your INR 10,000 ceiling is below the estimated INR 15,000 to 26,000. Accept a higher Prod budget, accept the cheapest variant, or delay Prod |
| **D-04** | Web apps | Single-page apps on S3 + CloudFront (cheap, recommended if there is no server-side rendering) or containers on Fargate (needed for server-side rendering or SEO pages) |
| **D-05** | GitHub plan | Upgrade to Team (recommended) or use the in-workflow approval on Free |
| **D-06** | Payment gateway, escrow provider and Aadhaar provider | Not chosen. **Prod launch is blocked until chosen**, because mock and sandbox modes are refused in `prod` |
| **D-07** | Providers in Staging | Staging runs the `staging` profile, where mock modes are refused. Choose: provider sandboxes for payment and Aadhaar, `stub` or Shiprocket sandbox for shipping |
| **D-08** | Backup and log retention | RDS automated backup days (for example 7 or 14), S3 and log retention, evidence retention |
| **D-09** | Release window, freeze windows and approvers | Day, IST time, freeze periods; whether a second approver or an on-call person is named |
| **D-10** | Shared non-prod data stores | Accept one RDS, one Redis and one OpenSearch for Dev and Staging with prefixes, or separate ones (about USD 55 more per month) |
| **D-11** | AWS Support plan and credits | Basic or Developer; check AWS Activate credits |
| **D-12** | WAF scope | Prod only (proposed) or Staging too |
| **D-13** | Store accounts and application ids | When Play and Apple accounts will be created; the Prod application id and Dev and Staging suffixes |
| **D-14** | Dev providers | Real MSG91 and OpenAI keys in Dev (cost) or mocks where allowed |
| **D-15** | Redis engine and Prod task count | Valkey (cheaper, compatible) or Redis OSS; one or two Prod backend tasks |
| **D-16** | Account email addresses and SSO | The real addresses for the three accounts and who gets Admin, Developer, ReadOnly |

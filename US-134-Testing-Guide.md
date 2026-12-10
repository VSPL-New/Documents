# US-134 Testing Guide: AWS Foundation and Dev Environment

## Prerequisites
- Bootstrap and `nonprod/shared` and `nonprod/dev` applied (runbook: `valuex-infra/docs/bootstrap-and-apply.md`), secrets filled, Hostinger CNAMEs added.
- AWS SSO access to the nonprod account; `aws`, `psql`, `curl`.

## Automated checks
| What | Command |
|---|---|
| Terraform | `terraform fmt -check -recursive`, `terraform validate` per root, `tflint --recursive`, `checkov --config-file .checkov.yaml -d .` |
| Backend | with `JAVA_TOOL_OPTIONS="-Dapi.version=1.44 -Duser.timezone=Asia/Kolkata"`: `mvn clean verify`; subset `mvn test -Dtest=PrefixedStringRedisSerializerTest,RedisConfigTest,RedisKeyPrefixIntegrationTest,RedisRealtimeBusTest,OpenSearchListingSearchAdapterTest` |

## Manual cases
| # | Case | Steps | Expected | AC |
|---|---|---|---|---|
| M1 | Resources exist | Console or `aws` CLI in ap-south-1 | VPC, ALB, cluster, 4 services, ECR (4), RDS, Valkey, OpenSearch, 6 buckets, SES identity, secrets, budgets | AC1 |
| M2 | Data store isolation | From a laptop, `psql`/`redis-cli` to RDS and Valkey endpoints | Connection times out; from a backend task (ECS Exec) it works | AC1, AC2 |
| M3 | AI isolation | From the web task and the internet call the AI service | Not reachable; backend reaches `valuex-ai` through Service Connect | AC2 |
| M4 | No secrets in Git/state outputs | `git grep` for keys; `terraform output` | No values; task definitions use `valueFrom` | AC3 |
| M5 | Approval gate | Merge a change; do not approve | Apply waits; no change applied | AC4 |
| M6 | Idempotence | Run `terraform plan` after apply | No changes | AC4 |
| M7 | DNS records | Read the `hostinger_dns_*` outputs; add records; set the flag | Certificates Issued; second apply succeeds | AC5 |
| M8 | Web and admin | `curl https://dev.justqlic.com/healthz`, admin host | 200 through CloudFront; ALB host without the `X-Origin-Verify` header is refused | AC6 |
| M9 | Prefix isolation | Run backend with `REDIS_KEY_PREFIX=dev:`; `redis-cli --scan` | All keys start `dev:`; pub/sub channels `dev:rt:u:`; OpenSearch aliases `dev-...` | AC7 |
| M10 | TLS to Valkey | Start backend with `REDIS_SSL_ENABLED=true` against Valkey | Connects; false fails against the TLS endpoint | AC1 |
| M11 | Logs and budgets | Check `/justqlic/dev/<service>` retention; send a test budget alert | 7-day retention; email received after SNS confirm | AC8 |
| M12 | Nightly stop | After 22:00 IST | Dev services at 0 and RDS stopped; nothing restarts | G6 |
| M13 | Manual start | Run `env-power` start | Dev services healthy again | G6 |
| M14 | Graceful shutdown | Stop a backend task during requests | In-flight requests finish within 30 s | AC1 |

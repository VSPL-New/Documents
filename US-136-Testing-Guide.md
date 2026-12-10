# US-136 Testing Guide: Continuous Deployment to Dev, Staging and Prod

## Prerequisites
- Static and script checks (A1 to A7): Docker, `bash` and `jq` on the machine.
- AWS cases (M1 to M16): the US-134 stacks applied in both accounts, `live/nonprod/shared` and `live/prod/all` re-applied for the new roles, and these set up by hand:
  - GitHub environments `staging` and `production` in `valuex-backend` and `valuex-ai`, each with required reviewers; `production` limited to the tags `v*`.
  - `valuex-infra` Actions access set to "Accessible from repositories in the organization".
  - Repository variables in each service repository: `NONPROD_ACCOUNT_ID`, `PROD_ACCOUNT_ID`, `SMOKE_URL_DEV`, `SMOKE_URL_STAGING`, `SMOKE_URL_PROD` (API host of each environment, for example `https://api.dev.<domain>`). Optional secrets `SMOKE_LOGIN_URL` and `SMOKE_LOGIN_BODY`.
  - Mobile (M17 to M22): Firebase projects, the upload keystore and the repository secrets listed in the `valuex-mobile` README.

## Automated checks
| # | What | Command |
|---|---|---|
| A1 | Scripts: render, resolve, verify, copy, deploy, rollback, smoke | `bash valuex-infra/scripts/tests/run-all.sh` (34 cases, stubbed `aws`, `skopeo` and `curl`) |
| A2 | Shell lint | `shellcheck -x -P scripts/tests scripts/*.sh scripts/tests/*.sh scripts/tests/stubs/*` in `valuex-infra` |
| A3 | Workflow lint | `actionlint` in each of `valuex-infra`, `valuex-backend`, `valuex-ai`, `valuex-mobile` |
| A4 | Terraform | `terraform fmt -check -recursive`, `terraform validate` in `live/nonprod/shared` and `live/prod/all`, `tflint --recursive`, `checkov --config-file .checkov.yaml -d modules/github-oidc -d modules/github-oidc-prod` |
| A5 | Placeholder image | `docker build placeholder`, run with `-e PORT=3001`, `GET /healthz` answers 200 `ok` |
| A6 | Mobile config and flavors | `flutter test test/config` and `tool/check_env_configs.sh` in `valuex-mobile` |
| A7 | Existing suites stay green | backend `mvn clean verify` (with `JAVA_TOOL_OPTIONS="-Dapi.version=1.44 -Duser.timezone=Asia/Kolkata"`), AI `pytest`, mobile `flutter test --coverage --dart-define=SKIP_PIXEL_CONTRAST=true` |

## Manual cases: pipeline
| # | Case | Steps | Expected | AC |
|---|---|---|---|---|
| M1 | Merge deploys to Dev | Merge a backend change to `main` | CI runs build, dependency scan, then `image` and `deploy-dev`; ECR holds `justqlic-backend:sha-<commit>`; the Dev service runs that digest; smoke passes; the run summary shows the digest and both revisions | AC1 |
| M2 | Same for AI | Merge an AI change | Same, without a smoke step | AC1 |
| M3 | No stored keys | Repository and organization secrets | No AWS access key anywhere; the jobs show an assumed role | AC5 |
| M4 | Promote to Staging | Run `Promote` with `environment=staging` and the commit of M1 | The job waits for the reviewers; after approval the Staging service runs the same digest as Dev | AC2, AC9 |
| M5 | Digest never deployed to Dev | Run `Promote` to Staging with a commit that was built but never deployed to Dev (or a made-up commit) | Fails before any change: "does not run in justqlic-dev" or "image ... does not exist" | AC2, edge |
| M6 | Release to Prod | Tag the commit of M4 `vX.Y.Z` and push the tag | A GitHub Release is created with the SBOM; the `production` environment waits for approval; the same digest is copied to the Prod ECR (check `aws ecr describe-images`: equal digest); the Prod service runs it; the digest is added to the release notes | AC2, AC9 |
| M7 | Prod needs Staging first | Tag a commit that never ran in Staging | Fails at "does not run in justqlic-staging"; nothing is copied to the Prod ECR | AC2, edge |
| M8 | Prod tag rule | Run `Promote` to `prod` from a branch | The `production` environment refuses the deployment (tag policy `v*`) | AC9 |
| M9 | Same image twice | Re-run the `image` job of M1 | Reports the existing image and digest, does not push (immutable tags) | edge |
| M10 | Failed health check | Deploy an image that fails its health check to Dev (for example a bad `SPRING_DATASOURCE_URL` task override on a scratch branch) | New tasks fail, the circuit breaker returns the service to the previous revision, the workflow fails with "went back to <previous>" and the old version keeps serving | AC6 |
| M11 | Failed smoke test | Make a smoke check fail (point `SMOKE_URL_DEV` at a wrong path) | The workflow fails and the service is put back on the previous revision | AC6 |
| M12 | Migration once | Deploy a change with a new Flyway migration to Dev with two tasks | `flyway_schema_history` has one row for it; the second task waits for the lock and starts | AC6 |
| M13 | Rollback | Run `Rollback` with the previous revision number | The service returns to it and settles; an inactive or unknown revision is refused with a message | AC6 |
| M14 | Two promotions at once | Start two `Promote` runs to Staging for the same service | They run one after the other (concurrency group), not together | edge |
| M15 | Vulnerability gate | On a scratch branch pin a dependency with a fixable HIGH finding | The dependency scan fails the CI run; remove the pin afterwards | AC3 |
| M16 | Web and admin placeholder | Run `placeholder-image` in `valuex-infra` | `justqlic-web` and `justqlic-admin` images are built, scanned and deployed to Dev; the target groups turn healthy on `/healthz`; promote them to Staging the same way | AC8 |

## Manual cases: mobile
| # | Case | Steps | Expected | AC |
|---|---|---|---|---|
| M17 | Three flavors | `flutter build apk --debug --flavor dev|staging|prod --dart-define-from-file=config/<flavor>.json` | Three APKs with ids `com.justqlic.app.dev`, `.staging` and `com.justqlic.app`; `aapt dump badging` shows the id and the label (JustQlic Dev, JustQlic Staging, JustQlic) | AC4 |
| M18 | Side by side | Install all three on one phone | Three icons with different names; each keeps its own data | AC4 |
| M19 | Environment endpoints | Open the Dev, Staging and Prod builds and watch the API host (proxy or backend logs) | Each build calls its own API host | AC7 |
| M20 | Firebase per flavor | Place the three `google-services.json` files under `android/app/src/<flavor>/`, build each flavor | Each build registers with its own Firebase project (`project_info` in the APK resources); without the file the build still works with push off | AC7 |
| M21 | Release without keystore | `flutter build apk --release --flavor prod ...` with no `key.properties` and no environment values | Stops with "Release signing is not configured"; never signed with the debug key | edge |
| M22 | Signed release | Set the keystore values and build the prod release and the app bundle | Signed APK and `.aab`; `apksigner verify --print-certs` shows the upload certificate | AC4 |
| M23 | CI artifacts | Merge a mobile change with the secrets set | `android-release` uploads `android-dev`, `android-staging` and `android-prod`; without the keystore secret the jobs end with a notice | AC7 |
| M24 | `flutter run` per platform | Android emulator: `flutter run --flavor dev --dart-define-from-file=config/dev_android.json`. iOS simulator (Mac): `flutter run --dart-define-from-file=config/dev_ios.json` | Android starts `com.justqlic.app.dev`; iOS starts without asking for a flavor | edge |

## Verification checklist
- Running digest of `backend` and `ai`: `aws ecs describe-task-definition --task-definition $(aws ecs describe-services --cluster justqlic-<env> --services backend --query 'services[0].taskDefinition' --output text) --query 'taskDefinition.containerDefinitions[].image'` shows the same `@sha256:` in Dev, Staging and Prod.
- Role trust: `aws iam get-role --role-name gha-deploy-staging` shows only `environment:staging` subjects; `gha-deploy-prod` and the Prod `gha-ecr-push` only `environment:production`; `gha-deploy-dev` only `refs/heads/main`.

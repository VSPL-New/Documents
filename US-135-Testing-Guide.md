# US-135 Testing Guide: Media Storage on Amazon S3 and CloudFront

## Prerequisites
- Local: Docker with the RustFS container from `valuex-backend/docker-compose.yml` (host port 9300), backend started with the `dev` profile.
- AWS Dev (cases M6 to M12): the US-134 stacks applied, secrets filled, certificates validated, a backend task running the image built from this branch.

## Automated checks
| What | Command |
|---|---|
| Storage unit tests | `mvn test -Dtest='S3ObjectStorageAdapterTest,MediaStoragePropertiesTest,MediaAssetServiceTest,MediaReadAccessServiceTest,ListingPhotoLinkAdapterTest,OrderEvidenceAdapterTest,ListingPhotoVariantsIntegrationTest'` |
| Full backend | `mvn clean verify` with `JAVA_TOOL_OPTIONS="-Dapi.version=1.44 -Duser.timezone=Asia/Kolkata"` |
| Terraform | `terraform fmt -check -recursive`, `terraform validate` per root, `tflint --recursive`, `checkov --config-file .checkov.yaml -d .` |

## Manual cases
| # | Case | Steps | Expected | AC |
|---|---|---|---|---|
| M1 | Default provider | Start without `OBJECT_STORAGE_PROVIDER` | Startup log shows the S3 adapter bean; no R2 URL in config | AC1 |
| M2 | `r2` alias | Start with `OBJECT_STORAGE_PROVIDER=r2` | App starts and uploads work as with `s3` | AC1 |
| M3 | Unknown provider | Start with `OBJECT_STORAGE_PROVIDER=gcs` | No `ObjectStoragePort` bean, so the application fails to start | AC1 |
| M4 | Local RustFS | `dev` profile, upload a listing photo from the app or `curl` the presigned URL | Upload succeeds against `localhost:9300`, path-style URL | AC6 |
| M5 | Old `r2` rows | Row with `storage_provider = 'r2'` in `media_assets`; request its download link | Link is returned and works | AC3 |
| M6 | Task role | In Dev, ECS Exec into the backend task; confirm `OBJECT_STORAGE_ENDPOINT`, access key and secret are unset | Uploads and reads work with no keys | AC1 |
| M7 | Presigned upload from a browser origin | Upload from the web host | PUT succeeds; CORS preflight returns the web origin and exposes `ETag` | AC2 |
| M8 | Variants through CloudFront | Create a listing with photos; open a variant URL | Served from `https://media.<env domain>/...`; the same object through the S3 URL is denied | AC4 |
| M9 | Evidence private | Open an evidence presigned URL; then the same path without the signature and through the media host | Signed URL works until it expires (10 minutes); the other two are denied | AC4 |
| M10 | Bucket isolation | List buckets named `justqlic-dev-*`; try the Dev task role against a `justqlic-staging-*` bucket | Six buckets; access to Staging buckets denied | AC2 |
| M11 | Expired upload authorization | Wait past the upload expiry and PUT | S3 rejects; the app returns its existing media error | edge case |
| M12 | AI media reads | Run a photo search in Dev | Works; no AI code or keys changed | AC5 |
| M13 | Download TTL cap | Start with `valuex.media.storage.download-url-ttl=PT20M` | Startup fails with "must not exceed PT15M" | AC4 |
| M14 | R2 test objects | Not copied (decision G2 of the plan) | Nothing to do | edge case |

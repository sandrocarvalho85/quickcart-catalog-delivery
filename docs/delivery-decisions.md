# Delivery decisions

## Image

- The build stage uses Maven and a JDK to compile and package the application. The runtime stage uses only a JRE, keeping build tools and unnecessary files out of the running image.
- The runtime process uses the non-root `quickcart` account to limit its permissions if the application is compromised.
- Secrets, credentials, local environment files, and other confidential data must never be copied into the image.

## Configuration

- `APP_VERSION`, `CATALOG_BANNER`, and `SERVER_PORT` can vary between environments.
- These values are safe in ordinary environment or deployment configuration when they do not contain confidential information.
- Confidential values should be stored in a secrets manager or in protected deployment secrets, such as GitHub Actions Secrets. They should not be committed or baked into the image.

## Pipeline

- Pull requests run verification only; the `image` job is skipped.
- Pushes to `main` and version tags beginning with `v` run verification and may publish an image after verification succeeds.
- The image promoted to production should be identified by its digest, because a tag can be changed to refer to different image content.

## Delivery evidence and rollback

- Branch: `main`. The successful workflow run `quickcart-catalog-ci #1` was triggered by commit `08aaddf` (`Add container delivery pipeline`).
- Published image: `ghcr.io/pesycho/quickcart-catalog`, tagged `main` and `sha-08aaddf`.
- Image digest: `sha256:021b35e3ec56c08bba5aa46d402983926a6c30a6d774aa4f1ee2d51411ed937e`.
- Compose supplied `APP_VERSION=compose-lab` and `CATALOG_BANNER=QuickCart Catalogue - container deployment`.
- Readiness evidence: `/actuator/health/readiness` returned `UP`; Docker Compose also reported the service as healthy.
- Useful log evidence: `Started CatalogApplication in 4.785 seconds`.
- Rollback trigger: the deployed service fails its readiness check or its health check after an update.
- This is the first published image in the repository, so there was no earlier known-good release during the lab. This verified digest is the initial known-good baseline to restore if a later deployment fails.
- To roll back, configure Compose to use the previous known-good image by digest, pull that image, and run `docker compose up -d`. Then check `docker compose ps`, confirm the service is healthy, and verify that `/actuator/health/readiness` returns `UP`.
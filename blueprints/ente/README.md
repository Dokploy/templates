# Ente Photos

Runs [Ente Photos](https://ente.io) — the end-to-end encrypted, open-source
alternative to Google Photos / iCloud. The template deploys a complete
self-hosted Ente instance:

- `ente` — the Photos web app (your main domain),
- `museum` — the Ente server / API (its own domain),
- `albums` — the public-albums web app (its own domain),
- PostgreSQL for the database and MinIO as the local S3 store, with a
  one-shot `minio-init` job that creates the three buckets Ente expects.

Tested on Dokploy: deployed live and verified — all three domains answered
over HTTPS, the sign-up screen loaded, and the email verification step was
completed with the code printed in the museum logs (see below).

## First run

1. Open your main domain and create your account with an email address.
2. Ente asks for a 6-digit verification code. This template configures **no
   mail server**, so the code is not emailed — the server prints it in its
   logs instead. In Dokploy, open the `museum` service logs and look for a
   line like `Skipping sending email to you@example.com: Verification
   code: 123456`, then enter that code.
3. Set your password and recovery key, and you can start uploading. The
   official Ente mobile/desktop apps can be pointed at your instance via
   the custom server URL (your API domain).

## Configuration notes

- Ente's server expects **three** S3 bucket configurations; all three are
  wired to the same local MinIO with `ARE_LOCAL_BUCKETS=true`, following
  Ente's own self-hosting examples. The `minio-init` job creates the
  buckets before `museum` starts (`service_completed_successfully`).
- The bucket-init job uses the `amazon/aws-cli` image (the old
  `minio/mc` image is no longer published on Docker Hub).
- To send real email (verification codes, alerts), add SMTP settings to
  the `museum` environment afterwards — see the Ente self-hosting docs.

## Secrets & data

The database password, MinIO password and the three Ente server secrets
(encryption key, hash key, JWT secret — all generated as padded base64,
as museum requires) are generated automatically at deploy time (see
`template.toml`). Photos live in the `minio-data` volume, the database in
`pg-data`, and museum state in `museum-data` / `museum-config`; all
survive redeploys.

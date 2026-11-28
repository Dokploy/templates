# Cap

Runs [Cap](https://cap.so) — the open-source screen recording and sharing
tool ("Beautiful screen recordings, owned by you"). The template deploys
the Cap web app with MySQL and a MinIO object store, across two domains:

- your **main domain** serves the Cap web app (port 3000),
- a **second domain** is the public S3 endpoint MinIO serves recordings
  and share links from (port 9000) — Cap needs it so shared videos play
  directly from storage.

A one-shot `minio-init` job creates the `capso` bucket before the app
starts.

Tested on Dokploy: deployed live and verified — the sign-in screen loaded
over HTTPS, and the email verification step was completed with the code
printed in the server logs (see below), reaching the Cap dashboard.

## First run

1. Open your main domain, enter your email and click **Login with email**
   (or **Sign up**).
2. Cap signs you in with a 6-digit code. This template configures **no
   email provider** (no Resend API key), so the code is not emailed — the
   sign-in screen says so, and the code is printed in the `cap` service
   logs in Dokploy. Enter it to finish.
3. Download the Cap desktop app or record in the browser; recordings are
   stored in your MinIO and shared via the S3 domain.

## Configuration notes

- The bucket-init job uses the `amazon/aws-cli` image (the old `minio/mc`
  image is no longer published on Docker Hub).
- To deliver sign-in codes by real email, set `RESEND_API_KEY` and
  `RESEND_FROM_DOMAIN` on the `cap` service afterwards.
- Keep the second (S3) domain pointed at MinIO: share links and video
  playback URLs are built from it (`S3_PUBLIC_ENDPOINT`).

## Secrets & data

The MySQL passwords, the database encryption key, the NextAuth secret and
the MinIO password are generated automatically at deploy time (see
`template.toml`) — you never type or store them yourself. Recordings live
in the `minio-data` volume and the database in `cap-db-data`; both
survive redeploys.

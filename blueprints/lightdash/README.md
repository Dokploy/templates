# Lightdash

Lightdash 3.554.0 (`lightdash/lightdash:3.554.0`, linux/amd64) with PostgreSQL 15 + pgvector (`pgvector/pgvector:pg15`) and MinIO S3-compatible storage (`coollabsio/minio:RELEASE.2025-10-15T17-29-55Z`). The MinIO container runs Lightdash's own `init-minio.sh` (mounted file) which creates the `default` bucket; `MINIO_EXPIRATION_DAYS=0` disables the upstream 1-day object expiry so exports/results are not auto-deleted. `SITE_URL` is set from the deployment domain, secure cookies and proxy trust are on. A small Caddy proxy sidecar (`lightdash-proxy`, the exposed service) forwards with `X-Forwarded-Proto: https` so secure session cookies are issued correctly behind Dokploy's TLS-terminating proxy. The headless-browser service from upstream's compose is omitted, so screenshot-based scheduled deliveries are unavailable; the core BI app, scheduler and exports work without it.

## Authentication — first registrant becomes admin

On first start Lightdash lets **the first person to register create the organisation and become its admin**. Register immediately after deploying, before sharing the URL; `ALLOW_MULTIPLE_ORGS=false` then closes organisation creation. There is no default credential. `LIGHTDASH_SECRET` is generated per deployment and encrypts warehouse credentials at rest — losing or changing it makes stored credentials undecryptable, so back it up with the database.

## Caveats

- Lightdash releases very often and migrates the database at start; back up before changing the image tag.
- No SMTP is configured, so invites/password resets by email will not send until you add `EMAIL_SMTP_*` settings.
- MinIO is internal only (not exposed); its root password is generated per deployment.

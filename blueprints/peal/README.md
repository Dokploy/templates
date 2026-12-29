# Peal

Runs the official [Peal](https://github.com/peal-social/peal) multi-arch image
`ghcr.io/peal-social/peal:2026.12.25` (unified web app, `/v1` REST API, `/rpc`
CLI endpoint, and `/api/mcp` Remote MCP server on port `3001`) with PostgreSQL
18 (`postgres:18`, volume mounted at `/var/lib/postgresql`) in-stack. No Redis
or separate worker containers are required, and `PEAL_BILLING_ENABLED=false`
unlocks unlimited connected accounts, teammates, Remote MCP, and client review
links out of the box.

## Authentication / first run

The image runs with `NODE_ENV=production`, which requires email verification for
email/password sign-in:

- **Email/password sign-in:** set `RESEND_API_KEY` (and update `PEAL_EMAIL_FROM`
  to a verified sender domain) in the stack environment, then redeploy.
- **GitHub or Google OAuth sign-in:** leave `RESEND_API_KEY` empty and set
  `GITHUB_CLIENT_ID` + `GITHUB_CLIENT_SECRET` or `GOOGLE_CLIENT_ID` +
  `GOOGLE_CLIENT_SECRET` instead.

Enable **HTTPS** on the domain in Dokploy so `PEAL_APP_URL` and `PEAL_API_URL`
match `https://<your-domain>` (required by social and ads OAuth callbacks). If
testing over plain HTTP on a temporary domain, change `PEAL_APP_URL` and
`PEAL_API_URL` to `http://<your-domain>` before signing in.

## Keep `PEAL_ENCRYPTION_KEY` safe

`POSTGRES_PASSWORD`, `BETTER_AUTH_SECRET`, and `PEAL_ENCRYPTION_KEY` are
generated once when the template is imported. Back up `PEAL_ENCRYPTION_KEY` and
never regenerate it on an existing deployment — it encrypts connected social and
paid ads OAuth tokens at rest, and changing it makes stored tokens unreadable.

## Optional integrations

All optional environment variables are forwarded by `docker-compose.yml` and can
be added directly in the Dokploy **Environment** tab without editing the Compose
file:

- **Media uploads:** `S3_BUCKET`, `S3_REGION`, `S3_ENDPOINT`,
  `S3_PUBLIC_BASE_URL`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` (Cloudflare
  R2, AWS S3, or MinIO; text-only posts work without object storage).
- **Social & Paid Ads platforms:** `LINKEDIN_*`, `X_*`, `META_*`, `THREADS_*`,
  `TIKTOK_*`, `YOUTUBE_*`, `BLUESKY_OAUTH_CLIENT_ID`, `GOOGLE_ADS_*`.

See the [Peal Self-Hosting Docs](https://peal.social/docs/self-hosting) and
[Environment Variables Reference](https://peal.social/docs/environment-variables)
for full details.

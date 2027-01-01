# GrowthBook

GrowthBook feature-flagging / experimentation platform (Next.js UI on port 3000, API on port 3100, Python stats engine in the same image) with MongoDB 7. Database password, `JWT_SECRET` and `ENCRYPTION_KEY` are generated per deployment — keep the encryption key safe, losing it makes encrypted data-source credentials unreadable. Local uploads persist in a named volume (ownership fixed to uid 1000, the image's non-root user, by a one-shot init service).

## Two domains required

GrowthBook needs the UI and API on **two hostnames of the same registrable domain**: `APP_ORIGIN` (UI) and `API_HOST` (API) must be the exact public URLs, and the session cookie needs a shared registrable domain. This template declares two domains: the main domain for the UI and `api-<main-domain>` for the API. Make sure both hostnames resolve to your Dokploy server.

## Authentication — first visitor creates the admin, claim immediately

There is no default account. The first visitor creates the admin account and organisation. Claim it immediately after deploying; do not leave a fresh instance unattended on a public domain.

## Caveats

- Open-core: MIT core with `enterprise/` directories under a commercial licence; some features need a licence key.
- No SMTP is configured, so email invites/password resets will not send until you configure a mailer.

# Dependency-Track

OWASP Dependency-Track 5 (API server + frontend + PostgreSQL 16; v5 is PostgreSQL-only, no embedded database). A small Caddy sidecar serves everything on **one domain**: `/api/*` goes to the API server and everything else to the frontend, whose `API_BASE_URL` is empty so the browser makes relative API calls on the same origin. The database password is generated per deployment; the API server is memory-capped at 2 GB as upstream recommends.

## Authentication — DEFAULT credential, forced change on first login

Dependency-Track seeds a well-known default admin account: **`admin` / `admin`**. The first login forces a password change. Log in and change it immediately after deploying — until you do, anyone who reaches the site can claim the admin account. Do not leave a fresh instance unattended on a public domain.

## Caveats

- First boot runs database migrations and can take a few minutes before the login page answers API calls.
- Vulnerability data feeds (NVD, OSV, etc.) sync after first start and need outbound internet; an NVD API key can be added in Administration settings.
- CI/SBOM uploads use the same domain: `POST https://<your-domain>/api/v1/bom` with a team API key.

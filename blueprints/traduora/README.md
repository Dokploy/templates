# Traduora

Ever Traduora is an open-source translation management platform powered by Node.js, Angular, and PostgreSQL.

## First run

1. Deploy the template and wait for `postgresdb`, `traduora-app`, and `traduora` to become healthy. On first startup Traduora runs database migrations and seeds the administrator account using the generated environment variables.
2. Open your assigned URL in a browser and sign in with the credentials from Dokploy's **Environment** tab:
   - Email: `TR_ADMIN_EMAIL` (default `admin@example.com`)
   - Password: `TR_ADMIN_PASSWORD` (generated automatically)
   - Name: `TR_ADMIN_NAME` (default `Admin`)

## Authentication and credentials

- Login is required. Public user signups are disabled by default (`TR_SIGNUPS_ENABLED=false`).
- Generated credentials and secrets are stored in Dokploy's **Environment** tab:
  - `TR_SECRET` — session/JWT signing secret; keep stable across restarts.
  - `TR_DB_USER` / `TR_DB_PASSWORD` / `TR_DB_DATABASE` — PostgreSQL credentials.
  - `TR_ADMIN_EMAIL` / `TR_ADMIN_PASSWORD` / `TR_ADMIN_NAME` — initial administrator account.
- Anonymous usage statistics are disabled (`TR_EVER_STATS_ENABLED=false`).
- A lightweight Caddy reverse proxy (`traduora`) sits in front of `traduora-app` to return HTTP 404 for dotfiles and secret-like paths instead of the SPA `index.html` fallback, and for `/signup` while public signups are disabled (`TR_SIGNUPS_ENABLED=false`).

## Persistence

Named volumes store persistent data:

- `traduora-postgres-data` -> `/var/lib/postgresql/data` (PostgreSQL database)
- `caddy-data` -> `/data` and `caddy-config` -> `/config` (Caddy state)

## Changing the domain

After changing the domain in Dokploy's **Domains** tab:

- Update `TR_ADMIN_EMAIL` in Dokploy's **Environment** tab if you want a different administrator email for the new domain (use `https://` for any public URLs configured in optional integrations).
- Leave `TR_DB_HOST` as `postgresdb`; it is an internal database hostname and does not depend on the domain.
- Redeploy the stack.

Untested on a real domain: local trials use HTTP on `*.localhost`.

## Excluded services

None. Both services from `docker-compose.postgres.yaml` (`traduora` and `postgresdb`) are included.

## Declared limitations

- Upstream publishes everco/ever-traduora:v0.28.0 only for linux/amd64. It requires linux/amd64 hardware and will not start natively on ARM64 hosts without emulation.
- Outbound email features (such as password-reset emails) require configuring optional SMTP settings as documented in the [Traduora docs](https://docs.traduora.co).

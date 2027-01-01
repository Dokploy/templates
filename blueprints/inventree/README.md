# InvenTree

InvenTree is an open-source inventory management system powered by Django, PostgreSQL, Redis, a background worker, and a Caddy reverse proxy.

## First run

1. Deploy the template and wait for all five services (`inventree-db`, `inventree-cache`, `inventree-server`, `inventree-worker`, and `inventree`) to become healthy. Initial startup runs database migrations (`INVENTREE_AUTO_UPDATE=True`) and collects static assets (`invoke static`) into the shared `inventree-data` volume automatically.
2. Open your assigned URL in a browser and sign in with the generated administrator credentials from Dokploy's **Environment** tab:
   - Username: `INVENTREE_ADMIN_USER` (default `admin`)
   - Password: `INVENTREE_ADMIN_PASSWORD` (generated automatically)
   - Email: `INVENTREE_ADMIN_EMAIL` (default `admin@example.com`)

## Authentication and credentials

- Login is required to access inventory data and administration.
- All generated credentials and secrets are stored in Dokploy's **Environment** tab (`template.toml`):
  - `INVENTREE_ADMIN_USER` / `INVENTREE_ADMIN_PASSWORD` / `INVENTREE_ADMIN_EMAIL` — initial superuser account created on first startup.
  - `INVENTREE_DB_USER` / `INVENTREE_DB_PASSWORD` / `INVENTREE_DB_NAME` — PostgreSQL database credentials.
  - `INVENTREE_SECRET_KEY` — Django cryptographic signing key; keep this value stable across restarts and upgrades.
- Uploaded media files served under `/media/*` are gated by Caddy `forward_auth` against `inventree-server` (`/auth/`), so unauthenticated visitors cannot download uploaded media.

## Persistence

Named volumes store persistent data:

- `inventree-db-data` -> `/var/lib/postgresql/data` (PostgreSQL database, `PGDATA=/var/lib/postgresql/data/pgdb`)
- `inventree-data` -> `/home/inventree/data` (config, uploaded media, static files, backups, plugins)
- `inventree-proxy-logs` -> `/var/log` (Caddy log mount)
- `inventree-cache-data` -> `/data` (Redis mount retained for layout consistency; persistence disabled via `--save "" --appendonly no`)
- `caddy-data` -> `/data` and `caddy-config` -> `/config` (Caddy state)

## Changing the domain

This template sets `INVENTREE_SITE_URL` from the assigned domain (`http://${main_domain}`), `INVENTREE_ALLOWED_HOSTS` to `localhost,127.0.0.1,.localhost,${main_domain}` (allowing local health checks on `127.0.0.1` alongside the assigned domain without using wildcard `*`), and `INVENTREE_TRUSTED_ORIGINS` to `http://${main_domain},http://*.localhost`.

To change the domain:

1. Update the domain in Dokploy's **Domains** tab.
2. Update `INVENTREE_SITE_URL`, `INVENTREE_ALLOWED_HOSTS`, and `INVENTREE_TRUSTED_ORIGINS` in Dokploy's **Environment** tab to match the new domain (use `https://` for `INVENTREE_SITE_URL` and `INVENTREE_TRUSTED_ORIGINS` when serving over TLS, for example `https://inventree.example.com`).
3. Leave internal service settings (`INVENTREE_ADMIN_EMAIL`, `INVENTREE_DB_HOST`, and `INVENTREE_CACHE_HOST`) as configured; they do not depend on the domain.
4. Redeploy the stack so `inventree-server` and `inventree-worker` pick up the updated settings.

Untested on a real domain (verified locally over HTTP on `*.localhost`).

## Excluded services

None. All five services from the upstream production compose (`inventree-db`, `inventree-cache`, `inventree-server`, `inventree-worker`, and `inventree-proxy` renamed to `inventree`) are included.

## Declared limitations

- The `inventree-proxy` service from upstream is renamed to `inventree` to match Dokploy's primary service naming convention, and its `Caddyfile` listens on `:80` (with Dokploy's Traefik handling TLS termination and host routing) while serving `/static` and `/media` from the shared `inventree-data` volume.
- Caddy access log files are written to container stdout rather than `/var/log/caddy/` inside the shared data volume.
- Email notifications (password reset emails and alerts) require configuring optional SMTP environment variables (`INVENTREE_EMAIL_*`) as documented in the [InvenTree documentation](https://github.com/inventree/InvenTree/tree/master/docs).

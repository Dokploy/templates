# Photoview

Photoview is a self-hosted photo and video gallery powered by a Go API, a web UI, MariaDB, and a Caddy reverse proxy.

## First run

1. Deploy the template and wait for `photoview-prepare` to finish and `mariadb`, `photoview-app`, and `photoview` to become healthy.
2. Open your assigned URL in a browser. The first visitor is presented with Photoview's **Initial Setup** page to create the administrator username, password, and photo path.
3. Use `/photos` as the root photo directory (mounted from the `photoview-photos` named volume). After completing setup, sign in with the administrator account you created.

## Authentication and credentials

- The first visitor who opens a fresh deployment can create the administrator account through the initial setup wizard. Complete setup immediately after deploying.
- After the initial administrator account is created, visitors must sign in with that account to browse photos, manage users, and trigger scans.
- MariaDB credentials (`MARIADB_DATABASE`, `MARIADB_USER`, `MARIADB_PASSWORD`, `MARIADB_ROOT_PASSWORD`) are generated automatically and stored in Dokploy's **Environment** tab.
- A lightweight Caddy reverse proxy (`photoview`) sits in front of `photoview-app` to return HTTP 404 for dotfiles and secret-like paths instead of the SPA `index.html` fallback.

## Persistence

Named volumes store persistent data:

- `mariadb-data` -> `/var/lib/mysql` (MariaDB database: users, albums, metadata)
- `photoview-storage` -> `/home/photoview/media-cache` (generated thumbnails and cached media)
- `photoview-photos` -> `/photos` (source photo library directory)
- `caddy-data` -> `/data` and `caddy-config` -> `/config` (Caddy state)

## Excluded services

None required. The upstream `docker-compose.minimal.example.yml` uses `photoview-prepare`, `mariadb`, and `photoview` (renamed to `photoview-app` behind the `photoview` Caddy proxy). Optional commented-out services from the full example (`postgres`, `postgres-autoupgrade`, and `watchtower`) are not included because MariaDB is used as the default database and Dokploy manages container updates.

## Optional configuration

- Map features: Optional external Mapbox token for map features; requires a third-party Mapbox account and is intentionally left unconfigured by default.

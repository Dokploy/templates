# TRIP

TRIP is a self-hosted minimalist map tracker and trip planner for saving points of interest, planning itineraries, and collaborating on trips. It stores its data in SQLite and files inside a persistent volume.

## First run

1. Deploy the template and wait for `trip`, `trip-init`, and `trip-proxy` to finish starting. On first boot the `trip-init` one-shot initializes the SQLite database and creates the initial administrator account from the generated environment values.
2. Open your assigned URL and sign in with the credentials from Dokploy's **Environment** tab:
   - Username: `TRIP_USERNAME` (default `admin`)
   - Password: `TRIP_PASSWORD` (generated automatically)
3. Login is required to use the app. Self-registration is turned off in this template; sign in as the administrator to manage users and generate invitation (magic) links from the Admin settings page.

## Authentication and credentials

- The initial administrator account is created only when the database has no users yet.
- Generated credentials (`TRIP_USERNAME` and `TRIP_PASSWORD`) are stored in Dokploy's **Environment** tab.
- The first user created in TRIP is an administrator. Because self-registration is turned off in this template, only the seeded administrator can sign in until more users are invited from the Admin settings page.
- A Caddy reverse proxy (`trip-proxy`) sits in front of the app with a generated Caddyfile. It returns HTTP 404 for dotfiles and secret-like paths instead of the SPA `index.html` fallback.

## Persistence

Named volumes store persistent data:

- `trip-storage` -> `/app/storage` (SQLite database `trip.sqlite`, uploaded assets, attachments, backups, and the generated `config.env`)
- `caddy-data` -> `/data` and `caddy-config` -> `/config` (Caddy state)

## Excluded services

None of the services in the upstream Docker Compose file are excluded: the single upstream `app` service is included as `trip`. The template adds `trip-init` (one-shot administrator seeding) and `trip-proxy` (Caddy reverse proxy for dotfile request filtering).

## Changing the domain

No URL environment variables are set by this template. After changing the domain in Dokploy's **Domains** tab, the app is available on the new address; sign in again on the new address. If you later configure optional OIDC login in `storage/config.env`, update its redirect URI to the new domain.

Untested on a real domain: local trials use HTTP on `*.localhost`.

## Optional MCP server

The optional TRIP MCP server (TRIP_API_URL client) is not bundled in this template; run it as a separate client container or host process. The MCP server is an AI-assistant client that connects to the TRIP API; it is not required for the web app.

- Run the optional MCP server as a separate client container on the same Docker network as this template, or as a host-side process.
- Set TRIP_API_URL to `http://trip:8000` when the MCP server runs on the same Docker network, or to your public HTTPS domain when it runs on the host.
- Set TRIP_USERNAME and TRIP_PASSWORD for a TRIP account, or set TRIP_TOKEN to an API key generated in TRIP Settings.
- If the MCP server runs on another Docker host and must reach the TRIP endpoint on this host, add extra_hosts host.docker.internal:host-gateway to the MCP server container and use host.docker.internal as the address.

The template does not publish the TRIP API port on the Docker host. From the same Docker network, the MCP server reaches TRIP directly at `http://trip:8000`.

## Declared limitations

- Self-registration is turned off in this template. New users are managed by an administrator from the Admin settings page, or by enabling upstream's registration setting in `storage/config.env`.
- Optional OIDC login and Google Maps place search need additional settings and provider keys in `storage/config.env`; they are not configured by this template.
- On a real domain, HTTPS is terminated by Dokploy's proxy; local trials use HTTP on `*.localhost`.

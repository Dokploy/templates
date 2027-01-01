# Overleaf Community Edition

Overleaf Community Edition is an open-source, web-based collaborative LaTeX editor backed by MongoDB and Redis.

## Security notice

> [!WARNING]
> Overleaf Community Edition does not include Sandboxed Compiles (a Server Pro feature). As documented upstream, all users should be trusted because LaTeX compilation runs with read and write access to the `overleaf` container's filesystem, network, and environment variables.

## First run

1. Deploy the template and wait for `mongo`, `redis`, and `overleaf` to start.
   - `mongo` initializes the `overleaf` single-node MongoDB replica set on first boot via the mounted `mongodb-init-replica-set.js` script.
2. Open `http://<your-domain>/launchpad` in your browser.
3. On a fresh installation, the launchpad page prompts you to create the initial site administrator account (email and password).
4. Submit the form to create the admin account and sign in at `/login`.

There is no default username or password. After the first administrator is created, `/launchpad` redirects unauthenticated visitors to `/login`.

## Authentication and credentials

- The first visitor creates the site administrator account at `/launchpad`; after setup, signing in is required for projects and administration.
- `OVERLEAF_INVITE_TOKEN_SECRET` is generated automatically in the Environment tab (`template.toml`) to encrypt project sharing invite tokens stored in MongoDB. Keep this value stable across upgrades and restarts; regenerating it invalidates previously issued invite tokens.
- `OVERLEAF_SESSION_SECRET` is generated automatically in the Environment tab (`template.toml`) to sign session cookies.
- Email confirmation is disabled by default because no SMTP server is configured. To enable outbound email (invitations, password resets), configure the SMTP environment variables documented in the [Overleaf documentation](https://github.com/overleaf/overleaf/wiki).

## Persistence

Named volumes store all persistent state:

- `overleaf-data` -> `/var/lib/overleaf` (project files, uploads, compiles)
- `overleaf-logs` -> `/var/log` (application and system logs)
- `overleaf-nginx` -> `/var/lib/nginx` (internal nginx runtime/proxy buffer files)
- `mongo-data` -> `/data/db` (MongoDB database and replica set state)
- `mongo-configdb` -> `/data/configdb` (MongoDB configuration state)
- `redis-data` -> `/data` (Redis persistence)

## Changing the domain

This template sets `OVERLEAF_SITE_URL` from the assigned domain (`http://${main_domain}`).

To change the domain:

1. Update the domain in Dokploy's **Domains** tab.
2. Update `OVERLEAF_SITE_URL` in the **Environment** tab to match the new URL (use `https://` when serving over TLS, for example `https://overleaf.example.com`).
3. Leave internal service settings (`OVERLEAF_REDIS_HOST`, `REDIS_HOST`, and `EMAIL_CONFIRMATION_DISABLED`) as configured; they do not depend on the domain.
4. Redeploy the stack so the updated `OVERLEAF_SITE_URL` is applied.

Untested on a real domain (verified locally over HTTP on `*.localhost`).

## Excluded services

- `ldap` (commented out in the upstream `docker-compose.yml`): test OpenLDAP directory; LDAP/SAML SSO is a Server Pro feature and is not included.
- `nginx-proxy` (commented out in the upstream `docker-compose.yml`): TLS reverse proxy; Dokploy's Traefik handles HTTP/HTTPS routing.

## Declared limitations

- sharelatex/sharelatex:6.4.2 is published only for single architecture (linux/amd64, no linux/arm64 manifest) and requires compatible linux/amd64 CPU hardware. Official upstream sharelatex/sharelatex image only publishes linux/amd64 manifests. ARM64 hosts cannot run this image natively without emulation; upgrading to future versions remains tied to upstream publishing amd64 (or adding arm64) images.
- Sandboxed Compiles and sibling-container settings are Server Pro only and are omitted as instructed by the upstream Community Edition `docker-compose.yml`.
- Outbound email (password reset emails and email invitations) requires configuring external SMTP credentials as documented upstream.
- The image includes a base TeX Live installation rather than the full TeX Live distribution.

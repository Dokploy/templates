# NetBox

NetBox is an open-source source of truth for network automation, combining IP address management (IPAM), data center infrastructure management (DCIM), circuit tracking, and a GraphQL/REST API. This template deploys the pinned `netboxcommunity/netbox:v4.7-5.1.2` image with its background `rqworker`, PostgreSQL, two Valkey instances (queue and cache), and an nginx reverse proxy (`netbox-proxy`) that returns 404 for dotfiles and key-like filenames under `/media/`.

## First run

1. Deploy the template. On startup, NetBox waits for PostgreSQL and both Valkey services, applies migrations, and creates the initial superuser if it does not exist yet.
2. Open the assigned domain and sign in with username `admin` and the generated `SUPERUSER_PASSWORD` value from the Environment tab.
3. Create sites, devices, IP prefixes, and other objects in the web UI, or use the REST/GraphQL API with a token created under your user profile.

`SECRET_KEY`, `API_TOKEN_PEPPER_1`, `POSTGRES_PASSWORD`, `REDIS_PASSWORD`, and `REDIS_CACHE_PASSWORD` are generated automatically. PostgreSQL data, Valkey data, uploaded media, reports, and scripts live on named volumes.

## Authentication

The web UI and API require login with the generated administrator account. NetBox uses Django's session login for the UI and token authentication for API clients. New accounts are created only by administrators.

## Changing the domain

After changing the domain, update `ALLOWED_HOSTS` in the Environment tab to the bare hostname of the new address (space-separated, for example `<your-domain> localhost 127.0.0.1 .localhost`) and redeploy. `ALLOWED_HOSTS` takes hostnames only; when adding an external public URL in custom configuration, use the HTTPS form `https://<your-domain>`.

The remaining generated settings stay on the in-stack service names and are only changed if you point NetBox at external services: `DB_HOST`, `REDIS_HOST`, `REDIS_CACHE_HOST`, `CORS_ORIGIN_ALLOW_ALL`, `EMAIL_FROM`, and `SUPERUSER_EMAIL`.

Sign in again on the new address after the redeploy. Untested on a real domain: local trials use HTTP on `*.localhost`.

## Connecting to services on the host

Host service access is not wired: `netbox` and `netbox-worker` cannot reach a local SMTP server running on the Docker host out of the box.

1. Edit `docker-compose.yml` to add `extra_hosts: ["host.docker.internal:host-gateway"]` to both the `netbox` and `netbox-worker` services.
2. Ensure the host SMTP server listens on `0.0.0.0` or the Docker bridge interface rather than only `127.0.0.1`.
3. Add the EMAIL_SERVER setting pointing to `host.docker.internal` (default port `25`; plus optional SMTP port, username, password, and TLS/SSL settings from the NetBox configuration docs) to the `environment` list of both `netbox` and `netbox-worker` in `docker-compose.yml`, or use a reachable network address such as `172.17.0.1` on port `25`, then redeploy.

## Excluded services

None. All five services from the upstream compose are included, plus `netbox-proxy` (`nginx:1.27-alpine`) in front of `netbox` to return 404 for dotfiles and key-like paths under `/media/`.

## Declared limitations

- **Generated admin account:** `SUPERUSER_PASSWORD` is used only when the `admin` superuser does not already exist; changing it later does not update the existing account's password, so use the user settings in NetBox instead.
- **Optional plugins and custom config:** only `configuration.py` is mounted read-only from the upstream `configuration/` directory; optional `extra.py`, `logging.py`, `plugins.py`, and LDAP files stay at their image defaults.
- **Outbound email:** no SMTP service is bundled; order and notification emails require configuring an external SMTP server in `configuration.py`.
- **Host service access:** Host service access is not wired: `netbox` and `netbox-worker` cannot reach a local SMTP server running on the Docker host out of the box.
- **Image architecture:** Architecture: `netboxcommunity/netbox:v4.7-5.1.2` is an official multi-arch release tag tested on linux/amd64; upgrades require an amd64 or arm64 host matching the published manifest (arm64 was not runtime-tested).
- **Release check disabled:** the optional upstream GitHub release check is not wired so the template has no hardcoded external domain; upgrade by redeploying a newer pinned image tag.

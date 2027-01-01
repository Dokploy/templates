# MaxKB

MaxKB (Max Knowledge Brain) is an open-source platform for building RAG knowledge bases, AI applications, and agent workflows. The official `1panel/maxkb:v3.0.0` image is a single-container appliance that bundles the web UI, Django backend, PostgreSQL with pgvector, Redis, and SeaweedFS. A small nginx front end (`maxkb-proxy`) serves the web domain and returns `404` for dotfile paths.

## First run

1. Deploy the template and open the domain assigned to it. The login page is at `/admin/`.
2. Sign in with upstream's documented default administrator credentials: username `admin` and password `MaxKB@123..`.
3. Immediately after the first login, MaxKB opens a **Change password** modal forcing you to replace the default password (6–20 characters) before using the workspace. After saving, you are redirected to `/admin/login` to sign in with the new password.
4. Add your own LLM provider credentials in the model settings before creating knowledge bases or chat applications; no LLM API key is bundled.

All application data, uploaded documents, SeaweedFS storage, and the bundled PostgreSQL database (`PGDATA=/opt/maxkb/data/postgresql/pgdata`) are stored on the named volume `maxkb-data` mounted at `/opt/maxkb`. A second named volume, `maxkb-pgdata`, is mounted at `/var/lib/postgresql/data` to bind the unused volume path declared by the upstream base image.

> [!WARNING]
> MaxKB starts with the documented default administrator credentials (`admin` / `MaxKB@123..`) until you complete the password change after first login. Replace that default immediately before exposing the instance. Published agents and portals can also be made accessible to visitors from the admin console; anyone who can reach a published portal can chat with it and consume your configured model API keys. Review chat user authorization settings before exposing published applications publicly, and protect the admin console with Dokploy Access, a VPN, or another authenticating reverse proxy.

## Manual step

Change the admin password in the MaxKB account settings after the first login; this updates the admin account password stored in the bundled PostgreSQL database and invalidates existing admin sessions. Subsequent password rotation in account settings is a limitation not verified separately in local automated tests.

## Authentication

The `/admin` console requires a login with a forced password change after the first sign-in using the documented default credentials; there is no public self-registration for administrators. The portal for published applications is separate and configured inside the admin console.

## Changing the domain

The web route is attached to the `maxkb-proxy` service on port `80` and forwards to `maxkb:8080`. After changing the domain in Dokploy, open the new `https://` address (or `http://` on the local trial domain) and sign in again; session cookies are scoped to the host you logged in on. Untested on a real domain: local trials use HTTP on `*.localhost`.

## Excluded services

None: the upstream Quick Start runs a single `1panel/maxkb` container, which is included with the `/opt/maxkb` named volume from the upstream `docker run` example. The nginx front end is a routing/security proxy for the web domain, not an upstream service.

## Declared limitations

- **Documented default initial credentials:** the official `1panel/maxkb:v3.0.0` appliance initializes with username `admin` and password `MaxKB@123..` and prompts to change it immediately on first login.
- **Subsequent password rotation not verified:** only the forced first-login password change is tested automatically; changing the admin password again later in account settings invalidates existing admin sessions and was not verified separately.
- **Bundled internal service credentials:** PostgreSQL, pgvector, Redis, and SeaweedFS run inside the single container on `127.0.0.1` using the image's built-in local-only credentials and are not exposed outside the container; external database or object storage configuration is not wired by this template.
- **Bring-your-own model credentials:** MaxKB needs an external LLM provider and API key for chat and embeddings; none are bundled.
- **Logo shape:** the upstream MaxKB banner is a wide wordmark, used as published by the project.

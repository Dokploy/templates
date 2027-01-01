# Quasarr

Runs [Quasarr](https://github.com/rix1337/Quasarr) (`ghcr.io/rix1337/quasarr:9.1.11`), a Newznab indexer and SABnzbd-style download client for Radarr, Sonarr, Lidarr, and Magazarr. Quasarr searches configured hosters and sends links to JDownloader, [Haul](https://github.com/firsttris/haul), or pyLoad.

## First run

1. Open the assigned domain and sign in with the credentials below.
2. **Onboarding limitation (declared):** Quasarr v9.1.11 has no env var or config-file seeding to skip its first-run wizard. The wizard requires adding site hostnames, choosing and validating a live **Radarr or Sonarr** URL/API key, and validating an external **JDownloader, Haul, or pyLoad** downloader endpoint. Those external services cannot be provided deploy-only, so the template boots to the authenticated onboarding landing page ("Add your sites") rather than a fully configured indexer. Complete the remaining setup steps in the UI once you have those services, or skip setup and configure them later under **Settings**.

## Authentication

The template sets `USER=admin` and generates `PASS` (32 characters). Read both from the Dokploy **Environment** tab after deploy. Upstream also supports leaving `PASS` unset so the first startup log prints a generated password and writes `/config/admin-password`.

Form-based login is used (`AUTH=form`).

## Environment

- `INTERNAL_ADDRESS` is set to `http://<your-domain>` so *arr apps can reach Quasarr. If you change the domain in Dokploy, update this URL to match.
- `EXTERNAL_ADDRESS` is wired and defaults to the same `http://<your-domain>`. If you serve the domain over HTTPS, update it in the Environment tab to `https://<your-domain>` (no trailing slash).
- `QUASARR_SECURE_COOKIES` is wired and defaults to `false` so login works over HTTP. Set it to `true` in the Environment tab only when all browser access uses HTTPS behind a TLS-terminating proxy; over plain HTTP a secure session cookie would not be sent back and login would not stick.
- `LOG=INFO` sets the base log level and can be changed in the Environment tab.

## Secrets and data

Application state (SQLite database, API key, site credentials, downloader settings) lives in the `quasarr-config` volume mounted at `/config`.

## Excluded services

None. The official compose is a single `quasarr` service. Downloader and *arr apps are external services you configure during setup or under **Settings**.

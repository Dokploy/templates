# multi-scrobbler

Runs [multi-scrobbler](https://github.com/FoxxMD/multi-scrobbler) (`foxxmd/multi-scrobbler:0.21.7`) to monitor music playback from configured Sources and forward scrobbles to Clients such as Last.fm and ListenBrainz.

## First run

1. Open the assigned domain. The dashboard listens on port `9078` inside the container.
2. On first boot the app creates an admin account (`admin` by default) and applies the Dokploy-generated `admin_password` via `ADMIN_SETUP_PW`.
3. Sign in with username `admin` and the generated password from the service **Environment** tab.

Configuration, example JSON templates, and logs are stored on the `multi-scrobbler-config` volume at `/config`. Add Source and Client definitions through the UI or JSON files under `/config` as described in the upstream [configuration docs](https://docs.multi-scrobbler.app/configuration).

## Domain and auth

- **BASE_URL**: set to `http://<your-domain>` (the `main_domain` variable). Multi-scrobbler uses this for OAuth callbacks, reverse-proxy paths, and dashboard security. If you change the domain after deploying, update `BASE_URL` in the Environment tab and redeploy.
- **Dashboard login**: username `admin`, password from `admin_password` (`ADMIN_SETUP_PW` on first create only). To change the password later, use the dashboard **Account** settings or set a new value in config per [Built-In Authentication](https://docs.multi-scrobbler.app/security/authentication/).

OAuth for individual music services (Spotify, Plex, etc.) is optional and configured per Source/Client in the UI; it is not required for the template to start.

## Secrets

- **admin_password** / `ADMIN_SETUP_PW`: generated with `${password:32}` in `template.toml`. Used when the admin account is first created.

## Optional auth and integration env (unset at deploy)

This template leaves the following upstream auth-related variables unset on purpose:

- `AUTH_MODE`: upstream default auth mode (default) is used when unset; operators may set it per authentication docs
- `AUTH_SESSION_EXPIRES`: optional session lifetime override documented in authentication configuration
- `BETTER_AUTH_SECRET`: optional Better Auth session secret; multi-scrobbler generates internal secrets when this is not supplied
- `MALOJA_API_KEY`: optional Maloja source/client integration credential configured when adding Maloja in the UI

`AUTH_SETUP_TOKEN` is an ephemeral console token for unsecured instances and is never set at deploy time.

## Excluded services

None. The upstream `docker-compose.yml` defines only the `multi-scrobbler` service.
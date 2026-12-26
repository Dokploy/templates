# IPMaze

Runs [IPMaze](https://github.com/amaze-labs/IPMaze) (`ghcr.io/amaze-labs/ipmaze:3.23.0`): a self-hosted IP address manager with a web UI and REST API. SQLite data lives on the `ipmaze-data` volume at `/data`.

## First run

1. Open the assigned domain. Registration is open by default so you can create the first account (there is no default user).
2. **Sign up** with a username and password you choose. That account becomes the first local user and owns a personal workspace.
3. After everyone who needs access has an account, set `REGISTRATION_ENABLED=false` in the Environment tab and redeploy if you do not want further sign-ups.

## Secrets and proxy

- **`SECRET_KEY`**: generated in the Environment tab (`${password:32}`). It signs session cookies; keep it stable across redeploys or every user is logged out.
- **`FORWARDED_ALLOW_IPS`**: trusts common private Docker/Traefik ranges so `X-Forwarded-For` and rate limits work behind Dokploy’s reverse proxy. On a public HTTPS deployment also set `COOKIE_SECURE=true` and tighten `FORWARDED_ALLOW_IPS` to your proxy only (see [upstream configuration](https://github.com/amaze-labs/IPMaze/blob/master/docs/installation.md#behind-a-reverse-proxy)).
- **API tokens**: created per user under *Settings → API tokens* in the UI (not template env vars).

## Domain changes

If you change the application domain after deploy, set `PUBLIC_BASE_URL` to `https://<your-domain>` when you use HTTPS, email, or passkeys.

## Optional OIDC, PostgreSQL, and SMTP

`AUTH_MODE` is set to **local** in the Environment tab. Add `OIDC_CLIENT_SECRET`, `POSTGRES_PASSWORD`, or `SMTP_PASSWORD` only when you switch to OIDC, uncomment PostgreSQL in upstream docs, or configure outbound email.

## Using your own data

To run the **published** container image (`ghcr.io/amaze-labs/ipmaze`) instead of building from the upstream checkout compose file, deploy this template as-is; version **3.23.0** is pinned in `meta.json` and `docker-compose.yml`.

## Excluded services

None. The upstream compose is a single `ipmaze` service with SQLite; the commented PostgreSQL `db` service is optional and not included in this template.
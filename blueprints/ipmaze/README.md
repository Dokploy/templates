# IPMaze

Runs [IPMaze](https://github.com/amaze-labs/IPMaze) (`ghcr.io/amaze-labs/ipmaze:3.23.0`): a self-hosted IP address manager with a web UI and REST API. SQLite data lives on the `ipmaze-data` volume at `/data`.

> [!WARNING]
> **Registration is open to anyone who can reach the domain until you close it.** Upstream has no default user, no setup wizard, and no way to seed an admin account from environment variables: registering in the web app is the only way to create a local account, including the first one. That is why this template starts with `REGISTRATION_ENABLED=true`. While it stays `true`, any visitor can create their own account and personal workspace on your instance. Register your own account immediately after deploy, then close registration as described below — do not leave a public instance open.

## First run

1. Open the assigned domain and **sign up** with a username and password you choose (passwords need at least 15 characters by default). There is no default user; your account is a normal local user with its own personal workspace, not a pre-created admin.
2. **Close registration right away:** in the Environment tab set `REGISTRATION_ENABLED=false`, then redeploy. The compose file passes this variable through (`REGISTRATION_ENABLED=${REGISTRATION_ENABLED}`), so the Environment value is what the container gets. Sign-up is then refused by the API.
3. Verify it: open the sign-up page in a private/incognito window — it should say registration is closed / to contact an administrator. Existing accounts are unaffected and can still log in.
4. To add someone later, set `REGISTRATION_ENABLED=true`, redeploy, have them register, then set it back to `false` and redeploy again.

## Secrets and proxy

All of these are set in the Environment tab and take effect on redeploy:

- **`SECRET_KEY`**: generated for you (`${password:32}`). It signs session cookies; keep it stable across redeploys or every user is logged out.
- **`COOKIE_SECURE`**: starts as `false` so first run works over plain HTTP. **Set it to `true` as soon as the domain is on HTTPS**, so the session cookie is never sent over plain HTTP (this also enables HSTS).
- **`FORWARDED_ALLOW_IPS`**: trusts common private Docker/Traefik ranges so `X-Forwarded-For` and rate limits work behind Dokploy's reverse proxy. On a public deployment, tighten it to your proxy only (see [upstream configuration](https://github.com/amaze-labs/IPMaze/blob/master/docs/installation.md#behind-a-reverse-proxy)). Never set it to `*` on a reachable instance.
- **`PUBLIC_BASE_URL`**: leave empty unless you use email or passkeys; then set it to `https://<your-domain>` (the address people open the app at).
- **API tokens**: created per user under *Settings → API tokens* in the UI (not template env vars).

## Optional OIDC, PostgreSQL, and SMTP

This template runs local accounts (`AUTH_MODE=local`) with SQLite. OIDC, PostgreSQL, and SMTP are **not wired up** in this template: adding variables such as `OIDC_CLIENT_SECRET`, `POSTGRES_PASSWORD`, or `SMTP_PASSWORD` in the Environment tab alone will not pass them to the container. To use them, edit the compose file to pass the variables upstream requires (see [upstream configuration](https://github.com/amaze-labs/IPMaze/blob/master/docs/configuration.md)) and set `AUTH_MODE` accordingly. Note that with `AUTH_MODE=oidc` there is no local registration at all; accounts are created on first SSO login.

## Using your own data

To run the **published** container image (`ghcr.io/amaze-labs/ipmaze`) instead of building from the upstream checkout compose file, deploy this template as-is; version **3.23.0** is pinned in `meta.json` and `docker-compose.yml`.

## Excluded services

None. The upstream compose is a single `ipmaze` service with SQLite; the commented PostgreSQL `db` service is optional and not included in this template.

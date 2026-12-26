# Paraph

Runs [Paraph](https://github.com/mr-karan/paraph) — a Google Docs–style Markdown workspace with real-time co-editing, comments, suggestions, and approvals. This template uses the official image `ghcr.io/mr-karan/paraph:v0.3.4` with PostgreSQL 16 and a persistent attachment volume.

## First run

1. Deploy the template and open the assigned domain.
2. Sign in with the **local administrator** credentials from the Environment tab (see below). No first-run wizard is required when `PARAPH__AUTH__LOCAL_ADMIN_*` is set at deploy time.
3. Create a document from the home screen to start editing.

## Authentication

Paraph uses **login-required** local administrator authentication (not OIDC). The template generates:

| Setting | Environment variable | Source |
| --- | --- | --- |
| Email | `PARAPH__AUTH__LOCAL_ADMIN_EMAIL` | `admin@<your-domain>` from `template.toml` |
| Password | `PARAPH__AUTH__LOCAL_ADMIN_PASSWORD` | Dokploy `${password:32}` helper in `template.toml` |
| Database password | `POSTGRES_PASSWORD` | Dokploy `${password:32}` helper (URL-safe; used in `PARAPH__DB__URL`) |

Optional auth-related settings not generated at deploy time:

- `PARAPH_TOKEN`: scoped MCP/API tokens are created in the Paraph UI under API & MCP after login, not at deploy time
- `PARAPH__METRICS__BEARER_TOKEN`: optional Prometheus metrics bearer token; metrics scraping stays disabled unless the operator configures it manually
- `PARAPH__OIDC__CLIENT_SECRET`: optional OIDC client secret only when enabling single sign-on; this template bootstraps the local administrator instead

## Domain and reverse proxy

The template sets `PARAPH__APP__PUBLIC_URL=http://<assigned-domain>` so the first deploy and sign-in work on the Dokploy-assigned domain over HTTP. Upstream requires a public **HTTPS** URL in production: Paraph uses it for OIDC callbacks, share links, cookie security (an `https://` public URL enables `__Host-` `Secure` cookies), and the MCP endpoint. Changing the domain in Dokploy alone does not update this value — do all of the following when you move to a custom domain:

1. In Dokploy **Domains**, add your domain for the `paraph` service on port `8080`, enable **HTTPS** with a Let's Encrypt certificate, and point the domain's DNS at the server.
2. In the **Environment** tab, set `PARAPH__APP__PUBLIC_URL=https://<your-domain>` — change the scheme to `https://`, not only the host, and use no trailing path.
3. In the same tab, set `PARAPH__AUTH__LOCAL_ADMIN_EMAIL=admin@<your-domain>` so the sign-in email matches the new domain, and leave `PARAPH__AUTH__LOCAL_ADMIN_PASSWORD` unchanged unless you are rotating it. After the redeploy, sign in with the new email. (The email is only a sign-in identifier, so keeping the original address also works — but then keep signing in with that original address.)
4. **Redeploy** the stack so the containers pick up the new environment (a restart alone keeps the old environment), then open `https://<your-domain>` and sign in again — the old HTTP session does not carry over once `Secure` cookies are enabled.
5. If you use OIDC, share links, or MCP clients, update their callback/endpoint URLs to the same `https://<your-domain>` base.

`PARAPH__SERVER__TRUSTED_PROXIES` is set to `10.0.1.0/24`, Dokploy's default `dokploy-network` subnet, which is the network Dokploy's Traefik arrives from. Paraph only honours `X-Forwarded-For` / `X-Real-Ip` from trusted proxies, and uses them for per-client login rate limits and audit logs; it does not trust the wider private ranges. If your `dokploy-network` uses a different subnet, or another reverse proxy sits in front of Paraph, replace the value with that proxy's address or subnet (a single `/32` for the Traefik container is narrowest if you can determine it). Leaving it empty also works, but then every client shares the proxy's IP in login rate limits and audit logs. Trust only addresses your own proxies control.

## Secrets and data

- PostgreSQL data: `paraph-pgdata`
- Attachments: `paraph-attachments` (`PARAPH__STORAGE__DATA_DIR=/data/attachments`)

Both volumes survive redeploys. Back up both for a full restore (see upstream [self-hosting](https://github.com/mr-karan/paraph/blob/main/docs/self-hosting.md)).

## Excluded services

None. The upstream `deploy/docker-compose.postgres.yml` stack (PostgreSQL + Paraph) is included. The SQLite-only compose profile is not used because this template targets PostgreSQL for production-style deployments.

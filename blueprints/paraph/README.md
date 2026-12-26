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

`PARAPH__APP__PUBLIC_URL` is set to `http://<domain>` for the domain Dokploy assigns. When changing the domain, update `PARAPH__APP__PUBLIC_URL` and `PARAPH__AUTH__LOCAL_ADMIN_EMAIL` (if it uses the domain part) to match, then redeploy.

`PARAPH__SERVER__TRUSTED_PROXIES` trusts common private Docker/proxy CIDRs so Traefik `X-Forwarded-*` headers work behind Dokploy. Narrow this list if you run Paraph without a controlled reverse proxy.

## Secrets and data

- PostgreSQL data: `paraph-pgdata`
- Attachments: `paraph-attachments` (`PARAPH__STORAGE__DATA_DIR=/data/attachments`)

Both volumes survive redeploys. Back up both for a full restore (see upstream [self-hosting](https://github.com/mr-karan/paraph/blob/main/docs/self-hosting.md)).

## Excluded services

None. The upstream `deploy/docker-compose.postgres.yml` stack (PostgreSQL + Paraph) is included. The SQLite-only compose profile is not used because this template targets PostgreSQL for production-style deployments.
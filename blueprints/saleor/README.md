# Saleor

Saleor is an open-source, GraphQL-first e-commerce platform. This template deploys the Saleor API backend (`ghcr.io/saleor/saleor:3.23.56`), the Saleor Dashboard (`ghcr.io/saleor/saleor-dashboard:3.23`), PostgreSQL 15, Redis 7, and an nginx front end that routes `/graphql/` to the API and everything else to the dashboard while returning 404 for dotfile and secret-like paths.

## First run

1. Deploy the template. On startup, the API backend applies database migrations and creates the administrator account if it does not exist yet, then serves the GraphQL endpoint.
2. Open the assigned domain to load the Saleor Dashboard and sign in with `DJANGO_SUPERUSER_EMAIL` (`admin@example.com` by default) and the generated `DJANGO_SUPERUSER_PASSWORD` value from the Environment tab.
3. Create a channel, warehouse, and products in the dashboard before publishing a storefront. The API endpoint for storefronts and apps is available at `/graphql/` on the same domain.

`SECRET_KEY` and `POSTGRES_PASSWORD` are generated automatically. The database, cache, and uploaded media live on named volumes `saleor-db`, `saleor-cache`, and `saleor-media`.

> [!WARNING]
> The dashboard administrator account has full access to products, orders, customers, and API apps, and uses a generated password exposed in the deployment's Environment tab. The GraphQL API is reachable at `/graphql/` without a bundled storefront; configure permissions and API apps before exposing the deployment publicly, and protect the admin domain with Dokploy Access or another authenticating reverse proxy.

## Authentication

The dashboard requires a login with the generated administrator credentials. The GraphQL API uses Saleor's permission model with JSON Web Tokens obtained through the `tokenCreate` mutation; no public administrator signup is enabled.

## Changing the domain

Update these environment variables in the Environment tab, then redeploy:

- `ALLOWED_HOSTS`: comma-separated hosts including the new domain
- `DASHBOARD_URL`: `https://<your-domain>/` (use the HTTPS form `https://` for public URLs)
- `DEFAULT_FROM_EMAIL`: sender address for the new domain
- `DJANGO_SUPERUSER_EMAIL`: administrator sign-in email for the new domain
- `API_URL`: the dashboard uses the relative `/graphql/` path by default, so it follows the domain automatically; set it to `https://<your-domain>/graphql/` only if the API is served from a different origin

Sign in again on the new address after the redeploy. Untested on a real domain: local trials use HTTP on `*.localhost`.

## Excluded services

- `db`: upstream PostgreSQL container with read-replica init SQL is replaced by the blueprint's PostgreSQL 15 `db` service. Feature loss: No bundled read-only replica user created by upstream replica_user.sql on database init; configure replication users manually.
- `worker`: upstream Celery worker for asynchronous tasks. Feature loss: Background tasks run eagerly inside the API process, so high-volume asynchronous webhooks and background jobs are not offloaded to a dedicated worker.
- `jaeger`: upstream tracing collector and UI. Feature loss: No bundled distributed-trace collection or Jaeger UI.
- `mailpit`: upstream development mail catcher (SMTP on 1025, web UI on 8025). Feature loss: No bundled local SMTP catcher; outbound email needs an external SMTP provider.

## Host service access

Host service access is not wired: the Saleor containers cannot reach a local SMTP, database, or notification service running on the Docker host.

1. Edit docker-compose.yml to add extra_hosts: ["host.docker.internal:host-gateway"] to the saleor service
2. Ensure the host service listens on 0.0.0.0 or the Docker bridge rather than only 127.0.0.1
3. Set the outbound SMTP URL to smtp://host.docker.internal:<port> or a concrete reachable address such as 172.17.0.1:<port>, then redeploy
4. Leave DASHBOARD_URL and ALLOWED_HOSTS pointing at reachable host addresses (for example host.docker.internal in ALLOWED_HOSTS and the reachable host in DASHBOARD_URL) before redeploying

## Declared limitations

- **Generated admin account:** `DJANGO_SUPERUSER_PASSWORD` is used only when the `DJANGO_SUPERUSER_EMAIL` superuser does not already exist; changing it later does not update an existing account's password, so use the dashboard's account settings instead.
- **No bundled storefront:** Saleor ships the API and dashboard; building a storefront (e.g. Saleor Storefront) and configuring channels, warehouses, and shipping is a manual step.
- **Outbound email:** no SMTP service is bundled; order and customer emails require an external provider.
- **Logo shape:** the upstream Saleor wordmark is a wide SVG, used as published by the project.

# Alerta

Open-source alert management and monitoring console that consolidates and deduplicates alerts from multiple monitoring tools in a single web UI.

## First run and authentication

- Built-in Basic Auth is active out of the box (`AUTH_REQUIRED=True`), and new visitor accounts cannot self-register (`SIGNUP_ENABLED=False`).
- There is no default password. Dokploy generates the initial administrator password (`ADMIN_PASSWORD`), administrator API key (`ADMIN_KEY`), Flask signing secret (`SECRET_KEY`), and PostgreSQL password (`POSTGRES_PASSWORD`) at deploy time.
- Find the generated credentials and generated API key in the Environment tab:
  - **Username**: `admin@alerta.io` (configured via `ADMIN_USERS`)
  - **Password**: value of `ADMIN_PASSWORD`
  - **API Key**: value of `ADMIN_KEY`
- External OAuth2 providers are left unset because this template uses built-in Basic Auth with generated credentials.

## Sending alerts via the API

Send alerts to `http://<your-domain>/api/alert` (or `https://<your-domain>/api/alert` when TLS is enabled) using the generated `ADMIN_KEY` from the Environment tab in the `Authorization` header:

```bash
curl -X POST https://<your-domain>/api/alert \
  -H "Authorization: Key <ADMIN_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"resource":"web-01","event":"HttpCheck","environment":"Production","severity":"major","service":["Web"],"text":"High latency"}'
```

## Excluded services

None. All services from the official `alerta/docker-alerta` compose (`web` as `alerta` and `db` as PostgreSQL 17) are included.

## Connecting to host services

The `alerta` service maps `host.docker.internal` to the Docker host gateway. To connect Alerta or its plugins to a service running on the Docker host (such as an external database, LDAP server, or notification relay), enter `host.docker.internal:<port>` as the service address in the application configuration or environment, and ensure the host service is listening on an interface reachable from containers (for example `0.0.0.0` or the Docker bridge, not only `127.0.0.1`).

## Data persistence

PostgreSQL data (users, API keys, alerts, blackouts, and heartbeats) is persisted in the named Docker volume `pg-data` mounted at `/var/lib/postgresql/data`.

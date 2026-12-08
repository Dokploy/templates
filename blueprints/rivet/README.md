# Rivet

Runs [Rivet](https://github.com/rivet-dev/rivet) - the open-source
orchestrator for stateful, long-lived Actors (long-lived processes with
in-memory state, a SQLite database, WebSockets and scheduling). This
template deploys the official self-hosted engine image
(`rivetdev/engine:2.3.31`) as a single service, using the file-system
storage backend on a persistent volume - no external database or
message bus is needed for a single-node deployment.

Tested on Dokploy: deployed live and verified - the Rivet Engine
answered on its Dokploy domain over HTTPS (health/API on port 6420).

## First run

1. Open the domain - the engine API answers on port 6420 (health check
   at `/health`).
2. The admin token is generated automatically at deploy time (see
   `template.toml`) and is required to authenticate API requests:
   send it as `Authorization: Bearer <token>`. Your own token value is
   in the Dokploy stack environment (`RIVET_ADMIN_TOKEN`).
3. Connect your RivetKit app with `RIVET_ENDPOINT` pointing at this
   domain and `RIVET_TOKEN` set to the same admin token.

## Secrets & data

Actor state lives in the `rivet_data` volume (file-system backend at
`/data`) and survives redeploys. Keep the admin token stable and
secret - it has full access to every namespace.

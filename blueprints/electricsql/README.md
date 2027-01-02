# ElectricSQL

Runs [Electric](https://electric-sql.com), the Postgres sync engine
behind ElectricSQL: it captures changes from PostgreSQL through
logical replication and serves them to clients over HTTP (the Shape
API), so local-first apps can sync in real time. The template deploys
the official `electricsql/electric:1.8.1` image with a Postgres 16
sidecar configured with `wal_level=logical`, as Electric requires.

Tested on Dokploy: deployed live and verified - `GET /v1/health` on
the Dokploy domain answered `{"status":"active"}`.

## First run

There is no UI and no account to create - this is the sync service
your clients talk to. Clients read shapes from
`https://<your-domain>/v1/shape`, and every request must carry the
Electric secret (the `ELECTRIC_SECRET` environment variable of the
`electricsql` service, generated at deploy time) as described in the
Electric authentication guide. To sync an existing database instead
of the bundled one, point `DATABASE_URL` at your Postgres (it needs
logical replication enabled) and redeploy.

## Secrets & data

The Postgres password and the Electric secret are generated
automatically at deploy time (see `template.toml`) - you never type
or store them yourself. Database files live in the `electric-pgdata`
volume and survive redeploys.

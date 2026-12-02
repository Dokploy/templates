# Sequin

Runs [Sequin](https://sequinstream.com), the change data capture
(CDC) platform for PostgreSQL: it captures row changes through
logical replication and streams them to sinks (Kafka, SQS, HTTP
endpoints and more), managed from a web console. The template deploys
the official `sequin/sequin:v0.14.6` image with a Postgres 16 sidecar
(`wal_level=logical`) and a Redis 7 sidecar.

Tested on Dokploy: deployed live and verified - the console loaded on
the Dokploy domain and sign-in with the provisioned admin user
worked.

## First run - default admin user, change it right away

The Sequin image automatically provisions a default admin user on
first boot (Sequin's `FEATURE_PROVISION_DEFAULT_USER` behaviour):
the email is `admin@sequinstream.com` and the password is the
vendor-documented default password published in Sequin's official
documentation. Sign in with it, then **immediately** change the
password (and ideally disable default provisioning) - never run a
real deployment with the vendor default in place. After that,
connect the Postgres database you want to capture changes from under
**Databases** and create your first sink.

## Secrets & data

The Postgres password, Sequin's `SECRET_KEY_BASE` and its
`VAULT_KEY` are generated automatically at deploy time (see
`template.toml`) - you never type or store them yourself. Data lives
in the `sequin-pgdata` and `sequin-redisdata` volumes and survives
redeploys.

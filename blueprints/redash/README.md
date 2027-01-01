# Redash

Redash 26.9.0 (`redash/redash:26.9.0`, pinned — never use `latest`, which is an ancient 2019 build) with PostgreSQL 17 (`pgautoupgrade/pgautoupgrade:17-alpine`) and Redis 7. Topology follows Redash's own reference setup: web server (`REDASH_WEB_WORKERS=2`), scheduler, and three RQ workers (scheduled/schemas, queries, periodic/emails/default). A one-shot `redash-init` service creates the tables and applies migrations (`manage.py database create_tables && manage.py db upgrade`) before the app services start, so no SSH step is needed. `REDASH_HOST` is set from the deployment domain.

## Authentication — first visitor creates the admin

On first start Redash shows a setup page: **the first visitor creates the administrator account and organisation**. Complete it immediately after deploying, before sharing the URL. There is no default credential. `REDASH_COOKIE_SECRET` and `REDASH_SECRET_KEY` are generated per deployment; keep both stable — changing the secret key makes saved data-source credentials undecryptable.

## Caveats

- Heavy: plan on roughly 3 GB RAM for the full stack at idle; queries run in the workers, so data sources must be reachable from the Docker network.
- No SMTP is configured, so invites/alert emails will not send until you add `REDASH_MAIL_*` settings.

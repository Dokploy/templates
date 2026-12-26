# wger

wger is a self-hosted workout, nutrition, and weight tracker with a browser UI, REST API, and optional mobile-app sync.

## First Run

Open the assigned domain. The production image bootstraps the database, creates the default administrator, collects static files, and serves the app through the bundled nginx service. Celery worker and beat must stay running so exercise and ingredient sync jobs can run.

On first boot the web container generates a JWT keypair into `/home/wger/media/.jwt.env` on the `media` volume and runs `setup-powersync-storage` so the PowerSync service can replicate. A new installation has no ingredient dataset; load a base set later with `wger load-online-fixtures` if you need nutrition search immediately.

`SITE_URL` and `CSRF_TRUSTED_ORIGINS` are set from the assigned domain. When changing the domain, update those environment values to the new URL.

## Auth

Login is required for the dashboard. Registration is enabled (`ALLOW_REGISTRATION=True`), so the login page also offers sign-up.

## Credentials

- **Username**: `admin`
- **Password**: `adminadmin`

Source: [wger Docker compose docs](https://wger.readthedocs.io/en/latest/installation/docker.html). Change this password after the first login, especially if the instance is reachable from the internet.

Generated secrets (`SECRET_KEY`, `POSTGRES_PASSWORD`, `CELERY_FLOWER_PASSWORD`, PowerSync storage password) are in the service Environment tab. JWT keys are generated on first boot and stored as `/home/wger/media/.jwt.env` on the `media` volume.

SMTP is optional and commented out in the official prod.env; ENABLE_EMAIL stays off until the deployer supplies mail credentials.

Redis cache password is commented out in the official prod.env and unused unless the deployer changes the Redis config.

## Persistence

Postgres data lives in `postgres-data`. Redis data lives in `redis-data`. Uploaded media and generated JWT keys live in `media`. Collected static files live in `static`. Celery beat state lives in `celery-beat`.

## HTTPS

This template serves HTTP on the Dokploy domain. For HTTPS on a real domain, set `SITE_URL` to `https://<domain>`, set `CSRF_TRUSTED_ORIGINS` to that origin, and keep `X_FORWARDED_PROTO_HEADER_SET=True`.

## Excluded services

None. The official production stack services (`web`, `nginx`, `db`, `cache`, `celery_worker`, `celery_beat`, `powersync`) are included. `web` is named `wger` in this template.

# Apache Airflow

Apache Airflow is a platform to programmatically author, schedule, and monitor workflows. This template runs the official CeleryExecutor stack from the upstream Docker Compose guide: API server UI, scheduler, DAG processor, worker, triggerer, PostgreSQL, and Redis.

## First Run

On every deploy, `airflow-init` runs once before the other Airflow services start: it creates the named-volume directories, migrates the metadata database (idempotent, so redeploys and upgrades re-run it safely), and creates the administrator account if it does not exist yet. The other services wait for it to complete successfully, so an exited `airflow-init` container after a deploy is expected. Wait until the API server health check passes, then open the domain. The UI is served on port 8080.

Example DAGs are loaded (`AIRFLOW__CORE__LOAD_EXAMPLES=true`) and new DAGs start paused.

## Default Credentials

Login is required.

- **Username**: `airflow` (`_AIRFLOW_WWW_USER_USERNAME`)
- **Password**: generated in `_AIRFLOW_WWW_USER_PASSWORD` (find it in the service Environment tab in Dokploy)

Change the password in the Airflow UI after login. `_AIRFLOW_WWW_USER_PASSWORD` is only used when the administrator account is first created: updating it in the Environment tab afterwards does not change the existing account's password.

`POSTGRES_PASSWORD`, `FERNET_KEY`, and `AIRFLOW__API_AUTH__JWT_SECRET` are generated internal secrets, not the browser login.

## Persistence

- PostgreSQL metadata: `postgres-db-volume` at `/var/lib/postgresql/data`
- DAG files: `airflow-dags` at `/opt/airflow/dags`
- Task logs: `airflow-logs` at `/opt/airflow/logs`
- Config: `airflow-config` at `/opt/airflow/config`
- Plugins: `airflow-plugins` at `/opt/airflow/plugins`

## Using your own data

Place DAG Python files on the `airflow-dags` volume (`/opt/airflow/dags`) and plugins on `airflow-plugins` (`/opt/airflow/plugins`). The DAG processor loads files from those paths.

## HTTPS

This template serves HTTP on the Dokploy domain. After changing the domain, update any DAG or connection that stores the public URL. Terminate TLS on the Dokploy domain.

## Excluded services

- `airflow-cli`: debug Compose profile for an interactive shell. Feature loss: no bundled debug CLI container.
- `flower`: optional Celery monitoring UI enabled with the `flower` profile. Feature loss: no Flower dashboard on port 5555.

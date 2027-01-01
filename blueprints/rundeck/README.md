# Rundeck

Rundeck 6.4.1 (`rundeck/rundeck:6.4.1`) with PostgreSQL 16. Projects, jobs, executions and key storage live in PostgreSQL (`RUNDECK_STORAGE_PROVIDER=db`, `RUNDECK_PROJECT_STORAGE_TYPE=db`). `RUNDECK_GRAILS_URL` is set from the deployment domain and forwarded headers are trusted, so links stay https behind Dokploy's proxy.

## Authentication — generated admin password, no default credential

Upstream's image ships an `admin`/`admin` account in `realm.properties`. This template replaces that file with a mounted `realm.properties` whose admin password is generated per deployment (also in the stack environment as `admin_password`), so **the default `admin`/`admin` login does not work**. Log in as `admin` with the generated password, then create your own users. Anyone with admin access can run commands on configured nodes — treat the credential accordingly.

## Caveats

- Additional file-realm users are managed by editing the mounted `realm.properties` and restarting.
- Changing the domain later requires updating `RUNDECK_GRAILS_URL` and restarting.

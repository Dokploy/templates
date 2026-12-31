# Pydio Cells

Pydio Cells is a self-hosted document sharing and content collaboration platform.

## First Run

On first boot, this template automatically provisions Pydio Cells against the bundled MariaDB database using an ephemeral install configuration generated from the stack's environment variables. Once deployed, wait for initialization to finish and open the domain directly to the login page.

## Default Credentials

- **Username**: `admin`
- **Password**: Generated in `ADMIN_PASSWORD` (find it in the service environment variables in Dokploy)

All configuration and data are persisted on the `cells-data` and `mariadb-data` named volumes.

## HTTPS

By default `CELLS_EXTERNAL` is set to `https://<domain>` with TLS terminated at the reverse proxy (`CELLS_NO_TLS=1`), matching the HTTPS domain Dokploy assigns. If you serve the app over plain HTTP only, update `CELLS_EXTERNAL` to `http://<domain>` so generated URLs and login redirects match.

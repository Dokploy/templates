# LibreNMS

LibreNMS is an auto-discovering PHP/MySQL/SNMP-based network monitoring platform with alerting and graphing.

## First Run

On first visit, LibreNMS opens its web-based installer where you create the initial administrator account and finish installation. Database and Redis connections are pre-configured automatically via environment variables.

## HTTPS

`BASE_URL` defaults to `http://<domain>`. When serving LibreNMS over HTTPS on a real domain, update `BASE_URL` to `https://<domain>` in the environment variables.

## Persistence

Application data, the MariaDB database, and Redis state are persisted on the `librenms-data`, `db-data`, and `redis-data` named volumes.

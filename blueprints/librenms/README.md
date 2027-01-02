# LibreNMS

LibreNMS is an auto-discovering PHP/MySQL/SNMP-based network monitoring platform with alerting and graphing.

## First Run

On first visit, LibreNMS opens its web installer. Create the initial administrator account and finish installation. Database and Redis connections come from the container environment. The dispatcher sidecar must stay running; without it the poller does not run. The dispatcher waits until the web container is healthy so it loads the seeded `/data/rrd` path.

## Authentication

The first visitor creates the admin account in the installer. After that, the UI requires that login.

## HTTPS

`LIBRENMS_BASE_URL` defaults to `/`. When serving LibreNMS over HTTPS on a real domain, set `LIBRENMS_BASE_URL` to `https://<domain>` and set `APP_TRUSTED_PROXIES` to the reverse-proxy address.

## Persistence

LibreNMS application data lives in `/data` (`librenms-data`), shared with the dispatcher. The MariaDB database lives in `db-data`. Redis state lives in `redis-data`.

## Excluded services

- `msmtpd`: needs external SMTP credentials. Feature loss: no SMTP relay; set mail in LibreNMS settings.
- `syslogng`: needs published host ports 514 TCP and UDP, which Dokploy domains cannot route. Feature loss: no syslog ingestion.
- `snmptrapd`: needs published host ports 162 TCP and UDP, which Dokploy domains cannot route. Feature loss: no SNMP trap ingestion.

# Selenium Grid

Selenium Grid runs browser automation across Chrome, Firefox, and Edge nodes, with a Hub web UI on port 4444. This template deploys the official Hub and Nodes images from `docker-compose-v3.yml`.

## First Run

Open the domain. The Grid UI is served at `/ui`. Point WebDriver clients at `http://<domain>`.

`SE_EXTERNAL_URL` is set to `http://<domain>`. When changing the domain, update `SE_EXTERNAL_URL` so Grid links match the new host.

Chrome, Edge, and Firefox nodes keep `shm_size: 2gb` from the official compose so browsers have enough shared memory.

## Auth

The Grid UI and WebDriver endpoint are reachable without a login, matching the official Hub and Nodes compose.

SE_ROUTER_USERNAME and SE_ROUTER_PASSWORD stay unset. Enabling them makes every Hub route, including / and /status, return HTTP 401 with a browser Basic Auth dialog (Www-Authenticate: Basic realm="selenium-server"). Local deploy requires an unauthenticated HTTP 200, and verify looks for a visible HTML password field. To turn Basic Auth on after deploy, set both variables in the Environment tab and send them as HTTP Basic Auth (ENV_VARIABLES.md).

VNC on the browser nodes stays on the image default password `secret` and is not published through the Dokploy domain. SE_VNC_PASSWORD is left unset because the VNC ports are not routed.

`SE_VNC_NO_PASSWORD` is a flag that disables the VNC password, not a client login secret. VNC ports are not routed.

`SE_JAVA_SSL_TRUST_STORE_PASSWORD` is a filesystem path used only when TLS is enabled, not a client login secret. TLS is off in this template.

`SE_SUPERVISORD_UNIX_SERVER_PASSWORD` is an internal supervisord socket password inside the container, not a client login.

`SEL_PASSWD` is a Docker build-arg for the image user, not a runtime client login secret.

SE_REGISTRATION_SECRET is optional node registration protection and is unused in the official Hub and Nodes compose.

SE_SESSIONS_MAP_EXTERNAL_JDBC_PASSWORD applies only to an external sessions datastore, which this Hub and Nodes stack does not use.

## Excluded services

None. All four services from the official `docker-compose-v3.yml` (`chrome`, `edge`, `firefox`, `selenium-hub`) are included. The Hub service is named `selenium`.

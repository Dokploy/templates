# Selenium Grid

Selenium Grid runs browser automation across Chrome, Firefox, and Edge nodes, with a Hub web UI on port 4444. This template deploys the official Hub and Nodes images from `docker-compose-v3.yml`, with Grid Basic Auth enabled.

## First Run

Open the domain. The browser shows a Basic Auth prompt before the Grid UI at `/ui` loads:

- Username: `admin` (`SE_ROUTER_USERNAME`)
- Password: the generated `SE_ROUTER_PASSWORD` value — find it in the Dokploy **Environment** tab for this service.

Point WebDriver clients at the domain with the same credentials, for example `http://admin:<SE_ROUTER_PASSWORD>@<domain>` (URL-encode the password if it contains special characters), or use your client's Basic Auth option (for example Java `ClientConfig.authenticateAs(new UsernameAndPassword("admin", "<password>"))`).

`SE_EXTERNAL_URL` and `SE_NODE_GRID_URL` are both set to `http://<domain>`. When changing the domain or switching it to HTTPS, update both variables so Grid links, live view, and BiDi/CDP websocket URLs match the new host and scheme.

Chrome, Edge, and Firefox nodes keep `shm_size: 2gb` from the official compose so browsers have enough shared memory.

## Auth

> [!WARNING]
> Do not remove the Basic Auth variables or expose this Grid without them. An unauthenticated Grid lets anyone who can reach the domain start browser sessions and use those browsers to reach sites and services reachable from inside your network.

The Hub (Router) is protected with HTTP Basic Auth: `SE_ROUTER_USERNAME=admin` and a generated `SE_ROUTER_PASSWORD` (`${password:32}` in `template.toml`) are wired into the `selenium` service in `docker-compose.yml`. Every Hub route, including `/`, `/ui`, `/status`, and new-session requests, requires those credentials. To change the password, edit `SE_ROUTER_PASSWORD` in the Environment tab and redeploy.

Node registration is protected separately: a generated `SE_REGISTRATION_SECRET` is set on the Hub and on all three browser nodes, and the values must match or a node cannot register. An external node joining this Grid must set the same `SE_REGISTRATION_SECRET`. The Event Bus ports (4442/4443) and node ports are not published through the Dokploy domain; only the Hub port 4444 is routed.

Each node sets `SE_NODE_GRID_URL` to the public Grid URL (`http://<domain>`). Selenium needs this public URL on the nodes so session capabilities return reachable live-view and BiDi/CDP websocket URLs. Credentials are not embedded in `SE_NODE_GRID_URL`; clients and the Grid UI authenticate with the Basic Auth credentials above.

VNC on the browser nodes stays on the image default password `secret` (the password the Grid UI live view asks for) and the VNC/noVNC ports are not published through the Dokploy domain. `SE_VNC_PASSWORD` is left unset because those ports are not routed; live view is only reachable through the authenticated Grid UI.

`SE_VNC_NO_PASSWORD` is a flag that disables the VNC password, not a client login secret. VNC ports are not routed.

`SE_JAVA_SSL_TRUST_STORE_PASSWORD` is a filesystem path used only when TLS is enabled, not a client login secret. TLS is off in this template.

`SE_SUPERVISORD_UNIX_SERVER_PASSWORD` is an internal supervisord socket password inside the container, not a client login.

`SEL_PASSWD` is a Docker build-arg for the image user, not a runtime client login secret.

`SE_SESSIONS_MAP_EXTERNAL_JDBC_PASSWORD` applies only to an external sessions datastore, which this Hub and Nodes stack does not use.

## Excluded services

None. All four services from the official `docker-compose-v3.yml` (`chrome`, `edge`, `firefox`, `selenium-hub`) are included. The Hub service is named `selenium`.

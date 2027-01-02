# Apache SkyWalking

Apache SkyWalking is an application performance monitoring (APM) platform. It collects traces, metrics, and logs from instrumented services through the OAP server, stores them in Elasticsearch, and displays service topology, dashboards, traces, and alarms in the SkyWalking Horizon web UI.

## Services included

- `elasticsearch`: single-node Elasticsearch 7.4.2 OSS storage, with data on the named volume `es-data`.
- `skywalking`: SkyWalking OAP server (commit `f34b9c7ef04792fcd48869aaa44c88f2e802ebc4`), configured with `SW_STORAGE=elasticsearch`. It listens inside the stack on ports 11800 (agent gRPC), 12800 (query/HTTP), and 17128 (admin).
- `skywalking-ui`: SkyWalking Horizon UI 1.1.0 on port 8081. On startup it hashes the generated administrator password with Argon2id and writes the Horizon login configuration to `/data/horizon.yaml` on the named volume `horizon-data`, which also stores runtime settings and wire logs. The base configuration is shipped as the template file `horizon-base.yaml` mounted read-only at `/tmp/horizon-base.yaml` in place of the upstream hand-mounted config file; the upstream `/app/horizon.yaml` mount point is masked with an ephemeral tmpfs so no host file is required.
- `skywalking-proxy`: nginx front end on port 80 that serves Horizon through the web domain and returns 404 for dotfile paths such as `/.env` and `/.git/config`.

## First run and login

Open the domain assigned to the template. Horizon uses a local administrator user database and does not allow visitors to create accounts: sign in with username `admin` and the password generated automatically by Dokploy.

The generated password is stored in the `HORIZON_AUTH_LOCAL_USERS` variable on the Environment tab (generated with a 32-character random password helper) and is used by the Horizon UI on startup to create the Argon2id password hash for the `admin` account with the `admin` role. The login form is at `/`, and all dashboard, topology, trace, alarm, and administration pages require signing in. No external identity provider or mailer is needed.

## Access and exposure

> [!WARNING]
> This is an administrator account with full RBAC permissions (`*`), and the web UI is served over plain HTTP on the local trial domain. Anyone who can reach the domain can try to sign in, and a successful login reveals all stored telemetry, service topology, traces, logs, and alarms and allows changing runtime rules, dashboards, and users. Put the deployment behind authenticated access or a private network before exposing it beyond localhost. The optional AI assistant is off by default and needs a bring-your-own OpenAI-compatible API key; it is left unset so the template works without external credentials.

Set `HORIZON_SESSION_COOKIE_SECURE` to `true` when serving the domain over HTTPS so session cookies are not sent in clear text.

## Using your own data

Instrument your applications with a SkyWalking agent or an OTLP client and point them at the OAP server on port `11800` (gRPC) or `12800` (HTTP). Those ports are exposed on the internal compose network, not on the web domain; applications deployed on the same Dokploy network can reach `skywalking:11800`, while external applications need the OAP ingestion port published separately through Docker or a TCP route.

## Changing the domain

The web route uses the `${main_domain}` variable from `template.toml` and the domain attached to the `skywalking-proxy` service on port `80`. After changing the domain in Dokploy, open the new `https://` address (or `http://` on the local trial domain) and sign in again; the Horizon session cookie is scoped to the host you logged in on. Untested on a real domain.

## Excluded services

- `ui`: the upstream `ui` service definition requires a hand-maintained `./horizon.yaml` host config bind-mounted read-only at `/app/horizon.yaml`. It is replaced by the `skywalking-ui` service using the same Horizon UI 1.1.0 image, the shipped template config, and a generated Argon2id admin password hash. Feature loss: The hand-maintained ./horizon.yaml host config file is replaced by the shipped template config with a generated admin password hash; Horizon UI capabilities are otherwise unchanged.
- `banyandb`: upstream BanyanDB storage service in the `banyandb` profile, not selected because this template uses the Elasticsearch profile. Feature loss: BanyanDB storage and BanyanDB-only Trace Query v2 are not available.
- `oap-base`: upstream YAML anchor with `profiles: [none]`, inherited by `oap-es`; no standalone runtime service. Feature loss: None; its environment and healthcheck are carried by the skywalking service.
- `oap-bdb`: upstream BanyanDB storage profile, not selected because this template uses the Elasticsearch profile. Feature loss: BanyanDB storage and BanyanDB-only Trace Query v2 are not available.

## Declared limitations

Apache SkyWalking OAP is pinned to commit f34b9c7ef04792fcd48869aaa44c88f2e802ebc4 from the upstream dev channel because Upstream compose publishes OAP on GHCR only as a floating latest tag; no release tag exists in that repository. Upgrading the template to a newer OAP commit can change telemetry schemas and requires compatible Elasticsearch storage; data written by an older version may not be readable after an upgrade.

Elasticsearch 7.4.2 is the version pinned in the upstream compose and is an older Elasticsearch release; it runs single-node with a 512 MB heap, and OAP runs with a 1 GB heap to fit modest hosts. Raise `ES_JAVA_OPTS` and `JAVA_OPTS` for larger telemetry volumes. Horizon's optional AI assistant and MCP tools that call external LLM providers are disabled unless you configure them yourself.

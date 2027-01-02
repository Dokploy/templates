# BDR Self-Hosted

Open source backup and disaster recovery platform: a control plane with a web
panel, agents for Linux, Windows and macOS, and client-side encrypted backups
powered by Kopia. This template runs the control plane, a Kopia Repository
Server (every agent gets its own repository user and only sees its own
snapshots) and a one-shot job that creates the repository certificate.

## LAN-only by default

For security, this template **does not create a public domain** (no automatic
`sslip.io` hostname). By default it publishes three host ports so both the web
panel and the agents operate strictly over your **LAN or VPN**:

- `BDR_PORT` (default `8080`) — web panel and API (`http://<LAN-IP>:8080`).
- `BDR_AGENT_PORT` (default `8443`) — strict mTLS agent listener.
- `BDR_KOPIA_PORT` (default `51515`) — Kopia Repository Server (TLS with a
  pinned self-signed certificate).

All three ports must be free on the host. If one is already taken, change the
corresponding variable in the **Environment** tab before deploying.

> **Firewall:** restrict `BDR_PORT`, `BDR_AGENT_PORT` and `BDR_KOPIA_PORT` to
> your LAN or VPN networks (do not port-forward them from the Internet). The
> product's security model is that the control plane and repository server are
> not exposed directly to the Internet.

All state lives in the `bdr-data` volume: repository, certificates, internal
CA and the control plane's state. Back it up.

## Before deploying

Review the **Environment** tab and set `BDR_PUBLIC_HOST` to the LAN IP or
internal hostname of your Dokploy host (e.g. `192.168.1.50` or `bdr.lan`):

| Variable | Value |
| --- | --- |
| `BDR_ADMIN_TOKEN` | Generated. Panel login token (and service token for the API). |
| `BDR_SECRET_KEY` | Generated, 32 bytes in base64. Encrypts stored secrets. |
| `BDR_KOPIA_PASSWORD` | Generated. Repository master password. |
| `BDR_KOPIA_CONTROL_PASSWORD` | Generated. Credentials the control plane uses to manage repository users. |
| `BDR_PUBLIC_HOST` | LAN IP or internal hostname of this server (e.g. `192.168.1.50`). Used for the panel URL (when `BDR_PUBLIC_URL` is empty), the mTLS listener certificate, the agent URL and the repository server URL. |
| `BDR_PUBLIC_URL` | Optional override for the panel/API base URL. Leave empty for LAN access (defaults to `http://<BDR_PUBLIC_HOST>:<BDR_PORT>`). |
| `BDR_PORT` | Host port of the web panel/API. Default `8080`. |
| `BDR_AGENT_PORT` | Host port of the mTLS agent listener. Default `8443`. |
| `BDR_KOPIA_PORT` | Host port of the repository server. Default `51515`. |
| `BDR_TRUST_PROXY` | Set to `false` for direct LAN access (default). Set to `true` only behind a trusted reverse proxy such as Dokploy/Traefik. |

**Back up these values.** `BDR_SECRET_KEY` and `BDR_KOPIA_PASSWORD` are bound
to the data volume: regenerating them on an existing deployment makes the
encrypted secrets and the repository unrecoverable.

Optional: add `BDR_ADMIN_EMAIL` and `BDR_ADMIN_PASSWORD` before the first
deployment to create the first panel user (otherwise log in with the token and
create users in the panel).

## Open the panel

From a machine on your LAN or VPN, open `http://<BDR_PUBLIC_HOST>:<BDR_PORT>`
(for example `http://192.168.1.50:8080`) and log in with `BDR_ADMIN_TOKEN`.
Enable TOTP for the panel users. The first start creates the Kopia repository
and its certificate; the control plane logs
`repositorio Kopia accesible por el plano de control` when the repository is
open.

## Exposing BDR via a domain (optional)

If you prefer to expose the web panel through Dokploy's Traefik proxy with your
own domain and HTTPS:

1. In Dokploy, go to **Domains → Add Domain**:
   - Service: `bdr`
   - Container port: `8080`
   - Host: your domain (e.g. `bdr.example.com`)
   - Enable **HTTPS** (Let's Encrypt).
2. In the **Environment** tab, update:
   - `BDR_PUBLIC_URL` → `https://<your-domain>` (for example `https://bdr.example.com`)
   - `BDR_TRUST_PROXY` → `true`
   - `BDR_PUBLIC_HOST` → keep your LAN/VPN IP if agents remain on the LAN/VPN
     (**recommended**). Only change it to `<your-domain>` if remote agents must
     reach the server over the Internet, in which case you must also allow TCP
     `BDR_AGENT_PORT` (`8443`) and `BDR_KOPIA_PORT` (`51515`) through your
     firewall/router.
3. Optional: once HTTPS is working, remove `- "${BDR_PORT:-8080}:8080"` from
   the `bdr` service's `ports:` in the **Compose** tab so the panel is only
   reachable via Traefik (`expose: - 8080` stays for proxy routing).
4. **Redeploy** the stack.

## API and CLI

The control plane embeds its API reference: open `/api/docs` on the panel URL
for the interactive viewer, or fetch `/api/v1/openapi.json` for tooling.
Issue personal API tokens from the panel (**System → API & CLI**) and log
the companion `bdrctl` CLI (available from GitHub Releases) in with them to script jobs, restores and agents
without sharing the admin token. TOTP-protected panel users keep their
second factor for the CLI login flow too.

## Connect agents

Panel → **Agents → Install agent** → pick the platform and copy the one-liner
on the machine to protect. With the default LAN configuration, the agent enrols
through `http://<BDR_PUBLIC_HOST>:<BDR_PORT>` and then talks to the mTLS
listener on `BDR_PUBLIC_HOST:BDR_AGENT_PORT`; its backups go to the repository
server on `BDR_PUBLIC_HOST:BDR_KOPIA_PORT`, pinned by the server certificate's
fingerprint (a self-signed certificate generated on the first start, valid for
10 years; kopia clients pin it by SHA-256, so no CA distribution is needed).

## Changing BDR_PUBLIC_HOST later

The control plane and the repository server follow the new host (the
repository certificate and its fingerprint do not change), but already
enrolled agents keep pointing at the old mTLS URL and go offline. Reconnect
each one from its panel page (**Reconnect**): it keeps its identity, groups,
plans and history.

## Updating and removing

- Update: edit the image tag in the compose file (e.g. to a newer
  `ghcr.io/juansoler/bdr-control:vX.Y.Z`) and redeploy. Data, agents and
  restore points are kept.
- Remove: deleting the service in Dokploy keeps the volumes unless you choose
  to delete them. `bdr-data` holds the only copy of the backups: export it
  first if you may need the data again.

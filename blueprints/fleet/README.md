# Fleet

Fleet (Fleet Free, open-core) device-management / osquery platform with MySQL 8.4 and Redis. A one-shot init service runs `fleet prepare db` (schema migrations) before the server starts, and re-runs harmlessly on redeploy. Database passwords and `FLEET_SERVER_PRIVATE_KEY` (encrypts secrets stored in the database — keep it safe, losing it makes stored secrets unreadable) are generated per deployment.

## Authentication — first visitor creates the admin, claim immediately

There is no default account. The first visitor gets the setup screen and creates the admin account and organisation. Claim it immediately after deploying; do not leave a fresh instance unattended on a public domain.

## Caveats

- TLS is off inside the container (`FLEET_SERVER_TLS=false`); Dokploy's proxy terminates HTTPS and a small Caddy sidecar forwards `X-Forwarded-Proto: https` (the Fleet image has no bash/curl for a TCP healthcheck, so routing goes through the sidecar). MDM enrollment and agent features need the public HTTPS URL configured in Fleet's settings after setup.
- This is the free (MIT core) tier; `ee/` features need a Fleet Premium licence.

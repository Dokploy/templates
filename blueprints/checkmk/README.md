# Checkmk

Checkmk Raw Edition 2.4.0 (pinned patch `2.4.0p42`; the Raw line was renamed Community in 2.5) as a single container — Apache, monitoring core and Redis are bundled inside. Site data persists in a named volume; the site tmp directory is a tmpfs as upstream's Docker guide specifies.

## Authentication — generated admin password

Log in as **`cmkadmin`** with the generated password (stack environment `admin_password`, applied when the site is created on first start). The UI lives under the site path: **`https://<your-domain>/cmk/check_mk/`** — the domain root redirects there.

## Caveats

- First start creates the monitoring site and can take a couple of minutes before the login page answers.
- This is a heavy single container (image ~2 GB, RAM 1 GB+ before you add hosts).
- Only the web UI (container port 5000, via a small Caddy sidecar that forwards `X-Forwarded-Proto: https` so redirects stay https) is exposed through the domain. The agent receiver (port 8000, TLS registration for Checkmk agents) is **not** published by this template, so agent registration from outside hosts will not work through the domain alone; agentless checks (SNMP, HTTP, etc.) work from inside.

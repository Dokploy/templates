# Jean

Runs the [Jean](https://jean.build) server by CoolLabs - the
headless server build of Jean, the open-source manager for AI coding
agents: run and orchestrate multiple AI coding backends (Claude
Code, Codex and others) across your projects, with a web UI, built-in
terminal and git tooling. The template deploys the official
`ghcr.io/coollabsio/jean-server:v1.0.20` image.

Tested on Dokploy: deployed live and verified - the Jean web UI
loaded on the Dokploy domain and presented the access-token screen.

## First run

The web UI asks for an access token. The token is generated
automatically at deploy time: in Dokploy, open the service's
environment and copy the value of `JEAN_TOKEN`, then paste it into
the login screen. After signing in, pick your AI backends under
**Backends > Setup** - Jean installs its Git and Node.js
prerequisites the first time you set up a backend.

## Secrets & data

The access token is generated automatically at deploy time (see
`template.toml`) - you never type or store it yourself. Jean's data
directory lives in the `jean-data` volume and survives redeploys.

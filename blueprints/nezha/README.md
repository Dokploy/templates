# Nezha

Runs [Nezha](https://github.com/nezhahq/nezha) - a lightweight,
self-hosted server monitoring dashboard. The template deploys the
official image (`ghcr.io/nezhahq/nezha:v1.9.10`) with its data on a
persistent volume. This template runs the dashboard; agents are
installed separately on the servers you want to monitor.

Tested on Dokploy: deployed live and verified - the Nezha monitoring
overview loaded over HTTPS on its Dokploy domain.

## First run

1. Open the domain and sign in with the default credentials
   `admin` / `admin`.
2. Change the password immediately (avatar menu -> personal
   settings), then add your first server in the dashboard and install
   the agent on it with the command Nezha shows you.

## Secrets & data

The template generates no secrets - the dashboard account starts
with the documented default above. Configuration and monitoring data
live in the `nezha-data` volume and survive redeploys.

# OliveTin

Runs [OliveTin](https://olivetin.app/) - a web interface for running
a fixed, predefined set of shell commands safely with one click. The
template deploys the official image (`jamesread/olivetin:3000.24.0`)
with its configuration on a persistent volume, including the default
example actions.

Tested on Dokploy: deployed live and verified - the Actions grid
loaded over HTTPS on its Dokploy domain and an example action (disk
space check) ran to completion from the UI.

## First run

1. Open the domain - there is no login by default; the example
   actions work immediately.
2. Define your own actions in `config.yaml` inside the
   `olivetin-config` volume, then restart the service.

Note: OliveTin runs the commands you configure inside its own
container. Only add actions you are happy for anyone who can open
the page to run, or put authentication in front of the domain.

## Secrets & data

No secrets and no accounts by default. Configuration lives in the
`olivetin-config` volume and survives redeploys.

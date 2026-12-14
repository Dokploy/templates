# Homer

Runs [Homer](https://github.com/bastienwirtz/homer) - a very simple
static homepage / dashboard for your server, configured with a
single YAML file. The template deploys the official image
(`b4bz/homer:v26.12.1`) with `INIT_ASSETS=1`, so the default assets
are copied into the persistent volume on first start.

Tested on Dokploy: deployed live and verified - the Homer dashboard
loaded over HTTPS on its Dokploy domain with the default demo
configuration.

## First run

1. Open the domain - the dashboard works out of the box, there is no
   account or login.
2. Make it yours by editing `config.yml` inside the `homer-assets`
   volume (titles, links, services, theme).

## Secrets & data

No secrets and no accounts. Your configuration and custom assets
live in the `homer-assets` volume and survive redeploys.

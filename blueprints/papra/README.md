# Papra

Runs [Papra](https://github.com/papra-hq/papra) - a self-hosted
document archiving and sharing platform. The template deploys the
official rootless image (`ghcr.io/papra-hq/papra:26.7.1-rootless`)
with its data on a persistent volume.

Tested on Dokploy: deployed live and verified - the sign-in page
loaded over HTTPS on its Dokploy domain, the first account was
registered and the Papra dashboard opened normally.

## First run

1. Open the domain and register the first account - it becomes the
   administrator.
2. Create an organization and start uploading documents.

## Secrets & data

The `AUTH_SECRET` used for authentication tokens is generated
automatically at deploy time (see `template.toml`). Documents and
the database live in the `papra-data` volume and survive redeploys.

# Copyparty

Runs [Copyparty](https://github.com/9001/copyparty) - a portable
file server with resumable uploads/downloads, deduplication and a
built-in media player. The template deploys the official image
(`copyparty/ac:1.20.29`).

The configuration is delivered as a Docker Compose `configs:` block
(the same pattern the live trial verified): it trusts the reverse
proxy in front of it (`rproxy: -1`, `xff-src: lan`), defines the
`admin` account, and serves the data volume at `/` - readable by
everyone, fully writable by `admin`.

Tested on Dokploy: deployed live and verified - the file browser and
the control panel loaded over HTTPS on its Dokploy domain with this
exact configuration.

## First run

1. Open the domain and click **login**:
   - Username: `admin`
   - Password: the generated `COPYPARTY_ADMIN_PASSWORD` value (see
     the compose environment in Dokploy, generated at deploy time).
2. Anonymous visitors can browse and download; uploading, deleting
   and administration need the admin login.

## Secrets & data

The admin password is generated automatically at deploy time (see
`template.toml`) and injected into the config file - it is never
hardcoded in the template. Files live in the `copyparty-data` volume
and survive redeploys.

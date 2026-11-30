# PeerTube

Runs [PeerTube](https://joinpeertube.org) — the decentralized, federated
video platform developed by Framasoft. Host and share videos on your own
instance, stream them with peer-to-peer assistance, and federate with
other PeerTube instances over ActivityPub. The template deploys the
official `chocobozzz/peertube` image with its own PostgreSQL and Redis
services, and exposes the web UI on your Dokploy domain (the app listens
on port 9000 internally).

Tested on Dokploy: deployed live and verified — the instance home page
loaded over HTTPS on the Dokploy domain and the administrator signed in
with the first-boot root account.

## First run

1. On the very first start, PeerTube creates the **root** administrator
   account and prints its generated password **once** in the container
   logs. In Dokploy, open the `peertube` service logs and search for
   `root password` (the line reads `User password: ...` in the startup
   banner) — do this before the logs rotate away.
2. Sign in as `root` with that password; the admin email is the
   `ADMIN_EMAIL` value of this deployment's environment in Dokploy.
3. Change the root password, then configure your instance under
   **Administration** (name, signup policy, transcoding, federation).

## Configuration notes

- Public signups are **disabled** (`PEERTUBE_SIGNUP_ENABLED=false`), as
  in upstream's production example — the admin creates accounts, or you
  can enable signups in the admin panel later.
- The webserver hostname, HTTPS flag and port are wired from your
  Dokploy domain at deploy time; PeerTube builds all of its URLs and
  federation identity from them, so avoid changing the domain afterwards.

## Secrets & data

The database password and the instance secret (`PEERTUBE_SECRET`) are
generated automatically at deploy time (see `template.toml`). Videos and
uploads live in the `pt-data` volume, configuration in `pt-config`, the
database in `pg-data` and the cache in `redis-data`; all survive
redeploys.

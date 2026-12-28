# MicroBin

Runs [MicroBin](https://github.com/szabodanika/microbin) - a super
tiny, self-hosted pastebin. The template deploys the official image
(`danielszabo99/microbin:2.1.4`) with its data on a persistent volume.

Tested on Dokploy: deployed live and verified - the MicroBin paste
editor loaded over HTTPS on its Dokploy domain and pastes could be
created behind the admin login.

## First run

1. Open the domain and sign in:
   - Username: `admin`
   - Password: the generated `MICROBIN_AUTH_PASSWORD` value (see the
     compose environment in Dokploy, generated at deploy time).
2. Create a paste and share its link. Pastes are viewable by link;
   the login protects creating, editing and administration.

## Secrets & data

The admin password is generated automatically at deploy time (see
`template.toml`). Pastes and uploads live in the `microbin-data`
volume and survive redeploys.

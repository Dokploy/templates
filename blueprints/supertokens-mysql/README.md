# SuperTokens with MySQL

Runs the [SuperTokens](https://supertokens.com) core - the open-source
authentication engine (sign-up, sign-in, sessions, password reset,
MFA) that your own backend talks to over HTTP - against **MySQL 8.4**
instead of PostgreSQL. This is the MySQL variant of the existing
`supertokens` blueprint (which runs the PostgreSQL build), for stacks
that already standardize on MySQL. The template deploys the official
`supertokens/supertokens-mysql:10.1.4` image with a MySQL sidecar.

Tested on Dokploy: deployed live and verified - MySQL came up healthy,
the core started against it, and `GET /hello` on the Dokploy domain
answered `Hello` (the core's liveness response).

## First run

There is no UI and no account to create - this is the core API your
backend integrates with (SuperTokens recipes/SDKs). Point your
backend's SuperTokens connection URI at
`https://<your-domain>` (or at `supertokens-mysql:3567` from another
service in the same Dokploy project) and check liveness any time with
`GET /hello`.

## Secrets & data

The MySQL root password is generated automatically at deploy time
(see `template.toml`) and shared by MySQL and the core's connection
URI - you never type or store it yourself. All core data (users,
sessions) lives in the `supertokens-mysql-data` MySQL volume and
survives redeploys.

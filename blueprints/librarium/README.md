# Librarium

Runs [Librarium](https://github.com/fireball1725/librarium) `26.11.0`, a
self-hosted tracker for physical books, manga and comics: the web UI on port
3000, the API behind it at `/api`, and PostgreSQL 16. Librarium is in early
beta, so read the release notes before you upgrade.

## First run

Open the domain and create the admin account. Do this right after deploying:
until an account exists, anyone who can reach the domain can claim the instance.

Public registration is off (`REGISTRATION_ENABLED=false`). The admin can still
create accounts for other people.

Scanning barcodes with the camera in the browser needs HTTPS on the domain.

## Optional: MCP server

[librarium-mcp](https://github.com/fireball1725/librarium-mcp) lets Claude,
Cursor and other MCP clients work with your library. It needs an API token from
a running instance, so it is off by default. To turn it on:

1. In Librarium, create a token under **Profile → API tokens**.
2. In the environment, set `LIBRARIUM_ACCESS_TOKEN` to that token and
   `COMPOSE_PROFILES=mcp`.
3. Redeploy.

The server then answers at `https://<your domain>/mcp`. Clients authenticate
with the header `Authorization: Bearer <LIBRARIUM_MCP_TOKEN>`; that value is
generated in the environment. Anyone who has it acts as the user who created the
API token. If you turn on HTTPS, do it for the `/mcp` domain entry as well.

To turn it off, revoke the API token, clear `COMPOSE_PROFILES` and remove the
`librarium-mcp` container. A redeploy alone leaves it running.

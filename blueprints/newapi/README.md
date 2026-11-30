# New API

Runs [New API](https://www.newapi.ai) — an open-source AI gateway that puts
40+ AI providers (OpenAI, Claude, Gemini, Azure, Bedrock and more) behind a
single OpenAI-compatible API, with per-user billing, token management and
rate limiting. The template deploys the official `calciumion/new-api` image
with its own PostgreSQL and Redis services, and exposes the web console on
your Dokploy domain (the app listens on port 3000 internally).

Tested on Dokploy: deployed live and verified — the first-run initialization
wizard completed (database check, admin account, usage mode) and the admin
dashboard loaded over HTTPS on the Dokploy domain.

## First run

1. Open your domain — the system initialization wizard starts automatically.
2. Step 1 confirms the PostgreSQL connection; on step 2 create the
   administrator account (note: the username can be at most 12 characters).
3. Pick a usage mode, click **Initialize system**, then sign in and add your
   provider channels under **Channel Management** and issue tokens under
   **Token Management**.

## Secrets & data

The PostgreSQL password and the session secret are generated automatically
at deploy time (see `template.toml`) — you never type or store them yourself.
App data lives in the `newapi-data` volume, the database in `pg-data` and
the cache in `redis-data`; all survive redeploys.

## Security note

New API fronts your paid AI provider keys. Create the admin account
immediately after the first deploy, and keep registration closed (or
restricted) unless you intend to resell access.

# ChartDB

[ChartDB](https://github.com/chartdb/chartdb) is an open-source (AGPL-3.0) web-based database diagram editor, currently in public beta upstream. Run a single "Smart Query" against your database, paste the JSON result, and ChartDB visualizes your schema as an editable entity-relationship diagram — no database password is ever given to ChartDB, and no account is required. Export SQL scripts for PostgreSQL, MySQL, SQL Server, MariaDB, SQLite and more.

This template deploys upstream's official `ghcr.io/chartdb/chartdb:1.21.0` image, which serves the editor on port 80. There is no database and no volume: **diagrams are stored in each visitor's browser**, so export your work to keep it, and expect a different browser or device to start empty. Upstream's Fathom analytics are disabled by default (`DISABLE_ANALYTICS=true`).

## ⚠️ No login

ChartDB has **no login and no account system** — anyone who can reach the domain can open the editor. Nothing is stored on the server and visitors cannot see each other's diagrams, so this does not expose your data, but the domain itself is not private. If you need access restricted, put the domain behind your own access control (for example a reverse-proxy auth layer or a private network).

There is no generated password to look up, because there is nothing to sign in to.

## ⚠️ Optional OpenAI key — read before setting it

The AI-powered export (generating DDL in another dialect) needs an OpenAI API key, or a custom OpenAI-compatible endpoint. This template ships `OPENAI_API_KEY` **empty**, so AI export is off and everything else works.

**If you set a key, understand the exposure:** ChartDB is a browser app with no login, so the key is delivered to every visitor's browser. Anyone who can reach the domain can extract it and spend your OpenAI credit. Only set a key on an instance you have restricted yourself, use a key with a strict spending limit, and rotate it if the domain was ever public with the key set. Upstream also supports a custom inference endpoint (`OPENAI_API_ENDPOINT` + `LLM_MODEL_NAME`, not to be mixed with the key option) — see the upstream README.

## Updating

The image is pinned to `1.21.0`, the version this template was tested with. To update, change the image tag to a newer release and redeploy; diagrams in visitors' browsers are unaffected.

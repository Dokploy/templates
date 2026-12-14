# MindsDB

Runs [MindsDB](https://mindsdb.com) — an open-source platform that turns
your databases and applications into AI knowledge bases: connect data
sources, then query and build AI agents over them with SQL. The template
deploys the official `mindsdb/mindsdb` image and exposes the web editor on
your Dokploy domain (the app listens on port 47334 internally).

Tested on Dokploy: deployed live and verified — the MindsDB editor loaded
over HTTPS on the Dokploy domain, including the built-in SQL editor and
its starter tutorial.

## First run

1. Open your domain — the editor loads with a sample knowledge base and a
   guided tutorial; no account is needed to look around.
2. Connect your own database or files under **Integrations**, then create
   a knowledge base and query it from the SQL editor.

## Secrets & data

The template needs no generated secrets. Everything MindsDB stores —
integrations, knowledge bases, models and jobs — lives in the
`mindsdb-data` volume and survives redeploys.

## Security note

MindsDB ships without authentication by default, and anyone who can open
the editor can connect data sources and run queries. Restrict the domain
to your own network or VPN, or put an auth proxy in front of it, before
connecting real data.

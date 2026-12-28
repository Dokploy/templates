# Athena

Runs [Athena](https://github.com/jannismilz/athena) `2.3.0`, a wiki with a
built-in MCP server: you edit pages in the browser, and Claude, ChatGPT, Cursor
and other MCP clients search, read and write the same pages. The stack is the
wiki on port 3000, PostgreSQL 18 with pgvector, and Text Embeddings Inference
for semantic search on the CPU.

Plan for a server with 4 GB of memory: the embedding service alone takes about
2 GB. Its image exists for amd64 only, so an ARM host has to emulate it.

## First run

Open the domain and log in as `admin` with the `ADMIN_PASSWORD` from the
environment. Change the password under **Settings → Session**; the one in the
environment is only read on the first start. Nobody can register: an admin
creates further accounts under **Users**.

On the first start the embedding service downloads its model, a few hundred MB.
Keyword search works right away, semantic search once the model is loaded.

## HTTPS or another domain

`PUBLIC_URL` must be exactly the address in the browser, without a path. If it
is not, Athena refuses the login with "Cross-origin request refused". When you
turn on HTTPS or change the domain, set `PUBLIC_URL=https://<your domain>` in
the environment and redeploy.

With a CDN such as Cloudflare in front of Dokploy, also set `TRUST_PROXY=2`, so
the login lockout counts each visitor's own address.

## Connect an AI

The MCP endpoint is `PUBLIC_URL` plus `/mcp`.

- **Claude.ai and other OAuth clients:** add a custom connector with that URL and
  approve it in the browser. Claude.ai needs HTTPS.
- **Clients that send a token:** create one under **Settings → AI access** and
  send it as `Authorization: Bearer <token>`.

## Backups

Everything is in PostgreSQL, uploads included. Set up a backup before you put
real content into it: in Dokploy with a PostgreSQL backup of the service
`athena-db`, database `athena`, user `athena`, or by hand:

```bash
docker exec <app name>-athena-db-1 pg_dump -U athena -Fc athena > athena.dump
```

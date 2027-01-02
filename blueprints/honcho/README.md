# Honcho

Runs [Honcho](https://honcho.dev) — open-source memory infrastructure for
building stateful AI agents. Honcho gives agents user-centric memory,
reasoning and social cognition: your app stores messages and sessions
through its API, and a background **deriver** worker continuously builds
representations of each peer (users, agents, groups) from their
interactions. The template deploys the official
`ghcr.io/plastic-labs/honcho` image (API + deriver) with pgvector
PostgreSQL and Redis.

Honcho is an **API-only service — there is no web UI**. The API listens on
port 8000 internally and is exposed on your Dokploy domain:

- Health check: `GET /health` returns `{"status":"ok"}`
- Interactive API docs (Swagger UI): `/docs`

## Before you deploy — an LLM key is required

Honcho **refuses to start without an LLM provider key**. Set the
`LLM_OPENAI_API_KEY` template variable (shown in the Environment tab) to
an OpenAI — or OpenAI-compatible — API key before deploying. Without a
real key the API may boot, but the deriver's memory-extraction and
reasoning calls will fail.

## First run

1. Set `LLM_OPENAI_API_KEY` as described above and deploy.
2. Open `https://<your-domain>/health` — it should return `{"status":"ok"}`.
3. Browse `/docs` and create your first workspace with
   `POST /v3/workspaces`, then start sending peers, sessions and messages.

## Secrets & data

The PostgreSQL password is generated automatically at deploy time (see
`template.toml`) — you never type or store it yourself. The only secret
you supply is the LLM provider key. Data lives in three volumes:
`honcho-db` (PostgreSQL), `honcho-redis` (cache/queue) and `lancedb-data`
(vector store shared by the API and the deriver); all survive redeploys.

## Security note

Authentication is disabled by default (`AUTH_USE_AUTH=false`), exactly as
in the live trial — anyone who can reach the domain can call the API.
Before using Honcho with real user data, enable auth (see the upstream
configuration docs) or restrict access to the domain on your network.

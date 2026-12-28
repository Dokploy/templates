# Sourcebot

Runs [Sourcebot](https://github.com/sourcebot-dev/sourcebot) `v4.0.1` —
self-hosted code search / codebase Q&A — web UI on port 3000, with
PostgreSQL 16 and Redis 8 in-stack and generated secrets
(`AUTH_SECRET`, `SOURCEBOT_ENCRYPTION_KEY`, database password).

## Authentication / first run

**Open signup for the first account**: open the domain and create the
admin account immediately, before sharing the URL. No repositories are
indexed until you configure code hosts (config.json in the
`sourcebot-data` volume / Sourcebot settings — see upstream docs);
anonymous telemetry is on by default upstream.

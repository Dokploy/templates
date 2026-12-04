# Lazu

Runs [Lazu](https://lazu.ai) ([lazu-ai/lazu](https://github.com/lazu-ai/lazu), AGPL-3.0) — an open-source AI gateway written in Go with a double-entry billing ledger, per-key hard spend caps, and OpenAI, Anthropic, Gemini, and video API routing.

## Services

- **lazu** (`ghcr.io/lazu-ai/lazu/frontend:v0.7.304`): Web console and reverse proxy exposing port `80` to your Dokploy domain.
- **lazu-backend** (`ghcr.io/lazu-ai/lazu/api:v0.7.304`): Core gateway API (`/v1/*` and `/api/*`). Runs automatic schema migrations and bootstraps the billing ledger on first boot.
- **lazu-jobs** (`ghcr.io/lazu-ai/lazu/api:v0.7.304`): Background worker for cache warming and periodic maintenance.
- **lazu-postgres** & **lazu-telemetry** (`postgres:16-alpine`): Separate core ledger and request telemetry databases.
- **lazu-redis** (`redis:7-alpine`): Rate limiting and cache store.

## First run

1. Deploy the template; Dokploy generates strong passwords and secrets automatically (`ROOT_PASSWORD`, `POSTGRES_PASSWORD`, `REDIS_PASSWORD`, `SESSION_SECRET`, `CRYPTO_SECRET`).
2. Once HTTPS is enabled on your domain, update `FRONTEND_BASE_URL` from `http://` to `https://` and redeploy.
3. Open your domain and sign in with `ROOT_USERNAME` (`root`) and `ROOT_PASSWORD` from the environment tab to add upstream provider keys and issue API keys.

Note: Official `ghcr.io/lazu-ai/lazu/*` images are published for `linux/amd64`.

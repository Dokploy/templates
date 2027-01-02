# Autotouch Webhook Starter

Self-hosted TypeScript inbound webhook receiver and B2B lead/company sync service for [Autotouch AI](https://www.autotouch.ai).

## Configuration

- Set `AUTOTOUCH_API_KEY` to your scoped Autotouch Developer API key (`leads:read`, `leads:write`, `companies:read`, `companies:write`) to sync live leads and companies.
- Leave `AUTOTOUCH_API_KEY` empty (or set `DRY_RUN=true`) to run in dry-run preview mode while testing incoming webhook payloads.
- Optionally configure `WEBHOOK_SIGNING_SECRET` to enforce HMAC-SHA256 verification on `X-Webhook-Signature` / `X-Autotouch-Signature` headers.
- Health check endpoint: `GET /api/health`.

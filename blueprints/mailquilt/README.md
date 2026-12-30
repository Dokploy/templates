# Mailquilt

[Mailquilt](https://mailquilt.com) is an open-source (AGPL-3.0) email platform for [campaigns](https://mailquilt.com/campaigns), [visual automations](https://mailquilt.com/automations), and [transactional email](https://mailquilt.com/transactional-api) on your own sending provider.

This Dokploy template deploys `ghcr.io/mailquilt/mailquilt` (`latest`; override via `MAILQUILT_VERSION`) with a dedicated PostgreSQL 18 database and persistent local disk storage (`/var/lib/mailquilt/storage`). Database migrations run automatically on boot, with unlimited subscribers and zero per-contact fees.

## What is included

- **One workspace for every email:** Visual and Markdown campaign editor, A/B testing with Verified-Human-Click auto-winner, visual DAG automations, transactional REST API, TypeScript SDK, SMTP relay, and an OAuth MCP server for AI agents.
- **Built-in [deliverability guardrails](https://mailquilt.com/deliverability):** Live DKIM and DMARC send gates before campaigns leave, SPF bulk checks, automatic `2.0%` hard-bounce and `0.08%` complaint circuit-breakers, per-mailbox-provider diagnostics, and bot-click filtering.
- **Your own sending provider:** Connect native Amazon SES, EU-sovereign Lettermint, Mailgun, Postmark, SendGrid, or any SMTP relay at wholesale rates.

## First-run setup

1. Assign an HTTPS domain in Dokploy and enable TLS before your first sign-in. Mailquilt sets `Secure` session cookies, which browsers drop over plain HTTP off localhost.
2. Open `https://<your-domain>` to create the instance admin account. Self-registration locks automatically after the first admin is created.
3. Back up `ENCRYPTION_KEYS` alongside your PostgreSQL backups. It seals sending provider credentials and signed email links.
4. Connect your sending provider from **Settings → Providers**.

## Links

- [Mailquilt website](https://mailquilt.com)
- [Dokploy self-hosting guide](https://mailquilt.com/docs/self-hosting/dokploy)
- [Environment & S3/OAuth configuration](https://mailquilt.com/docs/self-hosting/configuration)
- [Self-hosting overview](https://mailquilt.com/self-host)

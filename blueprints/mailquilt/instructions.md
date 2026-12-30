## Mailquilt

[Mailquilt](https://mailquilt.com) is an open-source (AGPL-3.0) email platform for [campaigns](https://mailquilt.com/campaigns), [visual automations](https://mailquilt.com/automations), and [transactional email](https://mailquilt.com/transactional-api). Send through your own provider at wholesale rates (for example Amazon SES at $0.10 per 1,000 emails) with unlimited subscribers and zero per-contact fees.

This template deploys `ghcr.io/mailquilt/mailquilt` (`latest`; override via `MAILQUILT_VERSION`) with a dedicated PostgreSQL 18 database and persistent local disk image storage (`/var/lib/mailquilt/storage`). Database migrations run automatically on boot behind a PostgreSQL advisory lock.

### What is included

- **Campaigns, automations, and product email:** Visual and Markdown campaign studio, A/B testing with Verified-Human-Click auto-winners, visual DAG automations, transactional REST API, TypeScript SDK, CLI, drop-in SMTP relay, and an OAuth MCP server with approval gates.
- **Deliverability guardrails:** Live DKIM and DMARC send gates before campaigns leave, SPF bulk checks, automatic `2.0%` hard-bounce and `0.08%` complaint circuit-breakers, per-mailbox-provider diagnostics, and bot-click filtering. See [deliverability details](https://mailquilt.com/deliverability).
- **Your own sending provider:** Connect native Amazon SES, EU-sovereign Lettermint, Mailgun, Postmark, SendGrid, or any SMTP server with 0% sending markup.

### First-run setup

1. Assign an HTTPS domain in Dokploy and enable TLS before your first sign-in. Browsers drop Mailquilt's `Secure` session cookie over plain HTTP off localhost.
2. Open `https://<your-domain>` to create the instance admin account. Self-registration locks automatically as soon as the first admin exists.
3. Save `ENCRYPTION_KEYS` from your Dokploy environment alongside PostgreSQL backups. It seals provider credentials and signed unsubscribe and tracking links.
4. Connect your sending provider from **Settings > Providers** and verify your sending domain.

### Links

- [Mailquilt website](https://mailquilt.com)
- [Dokploy self-hosting guide](https://mailquilt.com/docs/self-hosting/dokploy)
- [Environment, S3/R2, and OAuth configuration](https://mailquilt.com/docs/self-hosting/configuration)
- [Compare Mailquilt with Resend, Postmark, Brevo, Kit, and listmonk](https://mailquilt.com/compare)

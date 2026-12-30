# Mailquilt

Runs [Mailquilt](https://mailquilt.com) (`latest`; override via `MAILQUILT_VERSION`) with a dedicated PostgreSQL 18 database and persistent local image storage (`/var/lib/mailquilt/storage`).

## First-run setup

1. Assign an HTTPS domain in Dokploy and enable TLS before your first sign-in. Mailquilt sets `Secure` session cookies, which browsers drop over plain HTTP off localhost.
2. Open `https://<your-domain>` to create the instance admin account. Self-registration locks automatically after the first admin is created.
3. Back up `ENCRYPTION_KEYS` alongside your PostgreSQL backups — it seals sending provider credentials and signed email links.
4. Connect a sending provider (Amazon SES, Lettermint, Mailgun, Postmark, SendGrid, or SMTP) from **Settings → Providers**.

Full configuration reference: [mailquilt.com/docs/self-hosting/dokploy](https://mailquilt.com/docs/self-hosting/dokploy).

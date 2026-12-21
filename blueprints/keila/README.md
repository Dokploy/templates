# Keila

Runs [Keila](https://github.com/pentacent/keila) `0.40.2` — open-source
newsletter tool (contacts, sign-up forms, campaigns) — web UI on port
4000, with PostgreSQL 16 in-stack.

## Authentication / first run

The root admin account is created on first start from the environment:
**`admin@example.com`** with the generated `admin_password` value in the
stack environment. Public registration is disabled
(`DISABLE_REGISTRATION=true`); add further users under Admin.

System mail (`MAILER_SMTP_*`) ships with placeholder values so the app
boots — replace them with a real SMTP relay, otherwise password-reset
and activation mails will fail. Campaign senders are configured per
project in the UI (SMTP, SES, SendGrid, Mailgun or Postmark).

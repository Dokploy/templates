# Lemmy

Lemmy federated link aggregator (backend + web UI + pict-rs image hosting + PostgreSQL 16 + internal nginx proxy that routes API/ActivityPub traffic to the backend and everything else to the UI). The `lemmy.hjson` config is a Dokploy file mount generated from `template.toml`; it carries the instance hostname, the generated database and pict-rs secrets, and the setup admin.

## Authentication — generated admin password; close registration immediately

The admin account `admin` is created on first start with the generated `admin_password` from the stack environment. There is no default credential. Registration defaults to Require application and no SMTP is configured: log in as admin immediately after deploying and set registration to **Closed** in the site settings until SMTP is set up, and do not leave a fresh instance unattended on a public domain.

The hostname is the federation identity and is **immutable** after first start — deploy on the final domain. Federation is enabled; without SMTP there are no verification or password-reset emails until you add an `email` section to the `lemmy.hjson` file mount and redeploy.

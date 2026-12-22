# Misskey

Misskey decentralized microblogging (fediverse/ActivityPub) server with PostgreSQL 16 and Redis. The instance configuration (`.config/default.yml`) is supplied as a Dokploy file mount generated from `template.toml`; the database password and the setup password are generated per deployment. Uploaded files live in a named volume (ownership fixed to uid 991 by a one-shot init service).

## Authentication — first account is admin, protected by a generated setup password

There is no default account. The first account created becomes the administrator, and creating it requires the generated `setupPassword`: find it in the stack environment as `setup_password` (it is also in the mounted `default.yml`). Claim the admin account immediately after deploying; do not leave a fresh instance unattended on a public domain.

## Caveats

- **The instance URL is immutable.** `url: https://<your-domain>/` is baked into the configuration and into every ActivityPub ID; changing the domain after first start breaks federation identity. Deploy on the final domain from the start.
- Full-text search uses the built-in `sqlLike` provider (no Meilisearch/pgroonga service in this template).
- Federation is on by default once the admin claims the instance; review registration settings in the Control Panel before opening sign-ups. No SMTP is configured.
- Misskey wants at least ~2 GB RAM.

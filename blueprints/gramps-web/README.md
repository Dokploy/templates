# Gramps Web

Runs [Gramps Web](https://github.com/gramps-project/gramps-web) — the
self-hosted web interface for the Gramps genealogy system. Build, browse
and share your family tree online, and sync bidirectionally with Gramps
Desktop. The template deploys the official image
(`ghcr.io/gramps-project/grampsweb:26.11.3`) with a Celery worker (same
image) for background tasks and Redis (`redis:7-alpine`) as the Celery
broker / result backend and rate-limit store. The default setup uses
Gramps Web's built-in SQLite-backed storage on persistent volumes — no
external database is required.

## First run

1. Open the domain. On first run, Gramps Web shows a first-run wizard.
2. Create the account for the owner (admin) user in the wizard — there
   is no default username or password; the first account you create
   becomes the owner.
3. Optionally import a family tree in Gramps XML (`.gramps`) format, or
   start with an empty tree and build it in the web UI.

## Configuration

- `GRAMPSWEB_TREE` is set to `Gramps Web` (a new tree is created if it
  does not exist).
- `GRAMPSWEB_BASE_URL` is set to `https://<your domain>` — it is used
  to build links in e-mails such as password resets.
- `GRAMPSWEB_SECRET_KEY` is generated automatically at deploy time
  (see `template.toml`).
- Celery broker, result backend and rate-limit storage all point at
  the bundled Redis service.

## Data

User accounts, the search index, thumbnails, caches, the Flask secret,
the Gramps database and media files each live in their own named
volume (`gramps_users`, `gramps_index`, `gramps_thumb_cache`,
`gramps_cache`, `gramps_secret`, `gramps_db`, `gramps_media`,
`gramps_tmp`), plus `gramps_redis` for Redis; all survive redeploys.

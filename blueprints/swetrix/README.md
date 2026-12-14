# Swetrix

Runs [Swetrix](https://swetrix.com) — an open-source, privacy-friendly and
cookieless web analytics platform, a self-hosted alternative to Google
Analytics with funnels, custom events, error tracking and performance
monitoring. The template deploys the official Swetrix CE images (frontend and
API, v5.5.4) with ClickHouse for analytics storage, Redis, and the nginx
gateway from upstream's own self-hosting compose — only the gateway is
exposed, on your Dokploy domain (it serves the frontend and routes
`/backend/` to the API).

Tested on Dokploy: deployed live and verified — all five services came up
healthy, the sign-in page loaded over HTTPS on the Dokploy domain, the first
account was registered in the UI and a test project was created.

## First run

1. Open your domain and register the first account — registration is enabled
   by default, and the first user becomes the administrator.
2. Create a project and add the tracking script to your website.
3. **Close registration afterwards**: set `DISABLE_REGISTRATION=true` in the
   template's environment variables and redeploy, so nobody else can sign up.

## Email (SMTP)

Swetrix sends transactional email (password resets, project invitations)
through SMTP. The template exposes `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`,
`SMTP_PASSWORD` and `FROM_EMAIL` — all empty by default, with
`SMTP_MOCK=false`. Until you fill in real SMTP credentials those emails
cannot be delivered; set `SMTP_MOCK=true` instead to have emails written to
the API container logs rather than sent.

## Secrets & data

`SECRET_KEY_BASE` and the ClickHouse and Redis passwords are generated
automatically at deploy time (see `template.toml`) — you never type or store
them yourself. **Never change `SECRET_KEY_BASE` after the first deploy** —
it encrypts auth and session data, and changing it invalidates existing
sessions and stored API keys. Analytics data lives in the
`swetrix-events-data` ClickHouse volume and survives redeploys.

## Security note

Registration is open by default only so you can create the first (admin)
account — flip `DISABLE_REGISTRATION` to `true` as soon as you have signed
up, as described above.

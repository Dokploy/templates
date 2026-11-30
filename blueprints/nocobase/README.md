# NocoBase

Runs [NocoBase](https://www.nocobase.com) — an open-source no-code /
low-code development platform. You model your data in the browser, then
build admin panels, workflows and extensions on top of it without writing
a traditional backend. The template deploys the official
`nocobase/nocobase` image with its own PostgreSQL service, and exposes the
app on your Dokploy domain (the app listens on port 13000 internally).

Tested on Dokploy: deployed live and verified — the sign-in screen loaded
over HTTPS, the initial administrator signed in, and the admin UI (with
its UI-editor start screen) loaded.

## First run

1. Open your domain and sign in with the initial administrator account:
   the email is the `ADMIN_EMAIL` value and the password is the
   `ADMIN_PASSWORD` value of this deployment's environment in Dokploy
   (both are generated at deploy time — see `template.toml`).
2. Change the admin password under your profile settings.
3. Start modeling: create your first collection, then use the UI Editor
   (paintbrush icon, top right) to build pages around it.

## Configuration notes

- `APP_URL` is set from your Dokploy domain at deploy time. NocoBase
  checks the sign-in origin against it, so keep the domain and `APP_URL`
  in sync if you ever change the domain.
- The initial admin is only created on the very first start (empty
  database), via the `INIT_ROOT_*` values wired from the generated
  environment.

## Secrets & data

The app key, the database password and the initial admin password are
generated automatically at deploy time (see `template.toml`) — you never
type or store them yourself. Uploads and app storage live in the
`app-storage` volume and the database in `pg-data`; both survive
redeploys.

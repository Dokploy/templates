# OpenPencil

Runs [OpenPencil](https://openpencil.dev) Cloud — the open-source,
AI-native design editor and Figma alternative that opens `.fig`, `.pen`,
and `.sketch` files — as a self-hosted server with cloud documents,
sharing, and real-time collaboration. The template deploys upstream's
official `ghcr.io/open-pencil/cloud` image with the same supporting
services as upstream's self-hosted example compose file:

- `open-pencil` — the editor, sign-in/account/admin pages, API, and
  collaboration relay (your main domain, port 8787),
- `postgres` — PostgreSQL 17 for accounts, workspaces, and documents,
- `seaweedfs` — S3-compatible object storage for document files (its own
  domain, port 8333), plus a one-shot `bucket` job that creates the
  `openpencil` bucket before the app starts,
- `mailpit` — captures outgoing email (its own domain, port 8025).

## ⚠️ Auth exposure — read before deploying

- **Registration is open.** Anyone who can reach the main domain can
  create an account, and the editor itself can be used without an account
  (`local_editor = true`). Shared links can also be viewed by guests.
  For a private instance, edit the `cloud_toml` config in
  `docker-compose.yml`: set `[authentication.enrollment] mode` to
  `"approval"` (an administrator reviews each new account) or `"closed"`,
  and set `deployment.local_editor = false` to require sign-in.
- **Email confirmation is mandatory, and no real email is sent.**
  Sign-up confirmation and password-reset messages go to the bundled
  Mailpit inbox instead of real mailboxes. The Mailpit domain is
  protected by basic auth — username `admin`, password in the
  `MAILPIT_PASSWORD` environment variable Dokploy generated — because
  anyone who can read that inbox can use the confirmation and reset
  links in it to take over accounts. Keep that password private, and
  remove the Mailpit domain once you configure real SMTP (below).

## First run

1. Open your main domain and sign up with an email address and password.
2. Open your Mailpit domain, sign in as `admin` with the
   `MAILPIT_PASSWORD` value from the template's environment variables in
   Dokploy, and click the confirmation link in the captured email.
3. Sign in on the main domain; you land in your workspace and can create
   or open documents in the editor.

There is no pre-created administrator. To grant the deployment admin
role, sign in once, then run the operator command against the database,
for example from a one-off container with `DATABASE_URL` set:
`node server.mjs admin grant you@example.com` (see the
[self-hosting guide](https://openpencil.dev/cloud/self-hosting/)).

## Configuration notes

- Settings live in the `cloud_toml` compose config in
  `docker-compose.yml` (mounted at
  `/etc/openpencil/openpencil-cloud.toml`), following upstream's
  self-hosted example. Secrets stay in environment variables.
- Generated domains are HTTP. Once you enable HTTPS on the main and
  storage domains in Dokploy, switch `OPENPENCIL_PUBLIC_URL` and
  `S3_ENDPOINT` to `https://…` and redeploy, so verification links and
  presigned document uploads match the page origin. Passkeys are
  disabled in the config because WebAuthn needs a secure context; enable
  `[authentication.passkeys]` once the main domain serves HTTPS.
- Browsers upload and download documents directly to the storage domain
  through presigned URLs, so that domain must stay publicly reachable.
  The server uses the same endpoint for its own storage calls.
- To send real email, point `[email.smtp]` in the config at your SMTP
  server (credentials via the `OPENPENCIL_CLOUD_SMTP_USER` and
  `OPENPENCIL_CLOUD_SMTP_PASSWORD` environment variables), set a real
  `from` address, then remove the `mailpit` service and its domain.

## Secrets & data

The PostgreSQL password, the Better Auth signing secret, the S3 secret
key, and the Mailpit inbox password are generated automatically at
deploy time (see `template.toml`). Documents live in the `storage`
volume and the database in `database`; both survive redeploys. Back up
PostgreSQL and the bucket together.

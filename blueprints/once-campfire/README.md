# Once Campfire

Runs [Campfire](https://once.com/campfire) - the simple, self-hosted
group chat application by 37signals, from the ONCE line: chat rooms,
direct messages, @mentions and mobile support, no subscription, your
data on your own server. The template deploys the official image
(`ghcr.io/basecamp/once-campfire:1.5.13`), following upstream's
self-hosting guide: one container (Thruster + Puma, with Redis and the
job workers inside it) and one storage volume.

Tested on Dokploy: deployed live and verified - the app loaded over
HTTPS on the Dokploy domain, redirected to `/first_run`, the first
admin account was created there, and a message was sent in the default
room.

## Before you deploy: the VAPID keys (Web Push)

Campfire needs an EC key pair for Web Push notifications. Dokploy
cannot generate a key pair, so the two variables start empty. Generate
a pair once with upstream's official command:

```sh
docker run --rm ghcr.io/basecamp/once-campfire:1.5.13 script/admin/generate-secrets
```

It prints `SECRET_KEY_BASE`, `VAPID_PUBLIC_KEY` and `VAPID_PRIVATE_KEY`.
Paste the two VAPID values into the template variables before deploying
(the `SECRET_KEY_BASE` is already generated for you by the template -
keep the template's value). You can also add the VAPID keys later and
redeploy; chat works without them, push notifications do not.

## First run

Open the domain - it redirects to `/first_run`, where you create the
first (admin) account. After that, invite people with the join link
shown in the default room.

## Secrets & data

`SECRET_KEY_BASE` is generated automatically at deploy time (see
`template.toml`); keep it stable across redeploys - changing it
invalidates all sessions. Everything else (SQLite database, uploaded
files, attachments) lives in the single `campfire` volume at
`/rails/storage` and survives redeploys. `TLS_DOMAIN` is deliberately
not set: Dokploy/Traefik terminates HTTPS, per upstream's guidance for
running behind your own SSL proxy.

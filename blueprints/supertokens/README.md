# SuperTokens

Runs the [SuperTokens](https://supertokens.com) core — the open-source
authentication engine behind sign-up, sign-in, sessions, password reset
and MFA. It is an **API-only service**: there is no dashboard to open.
Your own backend (using a SuperTokens SDK) talks to this core over HTTP,
and your frontend talks to your backend. The template deploys the
official PostgreSQL-backed core image with its own PostgreSQL service,
and exposes the core on your Dokploy domain (it listens on port 3567
internally).

Tested on Dokploy: deployed live and verified — the core answered over
HTTPS on the Dokploy domain and its health endpoint returned `Hello`.

## First run

1. Check the core is alive: open `https://<your-domain>/hello` — it
   replies with the plain text `Hello`.
2. In your app's backend, initialize the SuperTokens SDK with
   `connectionURI` set to your Dokploy domain (for self-hosted cores you
   also set an API key — see the note below) and pick a recipe
   (EmailPassword, Passwordless, ThirdParty, ...).
3. Users, sessions and tokens are then managed entirely through your
   app; the core stores them in the bundled PostgreSQL.

## Configuration notes

- This template follows SuperTokens' self-hosting guide, which pairs the
  core with its own PostgreSQL database (the
  `supertokens-postgresql` image variant).
- For production, SuperTokens recommends protecting the core with an API
  key: generate one, set it as the `API_KEYS` environment variable on the
  `supertokens` service, and pass the same key from your backend SDK.
  The key is deliberately not pre-generated here, because it must match
  the value in your own backend's configuration.

## Secrets & data

The PostgreSQL password is generated automatically at deploy time (see
`template.toml`) and is shared by the database and the core's connection
URI. All auth data lives in the `pg-data` volume and survives redeploys.

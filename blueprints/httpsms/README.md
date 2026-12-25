# httpSMS

Runs [httpSMS](https://httpsms.com) — send and receive SMS messages using
your Android phone programmatically via a simple HTTP API, with end-to-end
encryption supported. The template deploys the web UI, the API, PostgreSQL
and Redis, and exposes the web UI on your Dokploy domain (port 3000
internally; the API is proxied under `/v1/` on the same domain).

Upstream ships no published Docker images, so the API and web UI are built
from source (pinned to `v1.3.0`) at deploy time; the first deploy takes a
while.

## ⚠️ Bring your own secret keys — required

**httpSMS will not work until you put your own secret keys in the
environment.** Deploy the template, fill in the variables below in the
Dokploy environment, then redeploy (the web UI bakes the Firebase web
config in at build time, so a redeploy/rebuild is needed after changing
them). The web UI loads immediately after deploy, but sign-in and SMS
sending only work once your keys are set.

- **Firebase** (Authentication + Cloud Messaging): create a Firebase
  project, enable **Email/Password** sign-in, and set the web SDK config:
  `FIREBASE_API_KEY`, `FIREBASE_AUTH_DOMAIN`, `FIREBASE_PROJECT_ID`,
  `FIREBASE_STORAGE_BUCKET`, `FIREBASE_MESSAGING_SENDER_ID`,
  `FIREBASE_APP_ID`, `FIREBASE_MEASUREMENT_ID`.
  Also set `FIREBASE_CREDENTIALS` to your Firebase **service-account
  credentials JSON** as a single line (used by the API).
- **SMTP**: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`,
  `SMTP_FROM_EMAIL` for account/notification emails.
- **Cloudflare Turnstile**: `CLOUDFLARE_TURNSTILE_SITE_KEY` (web) and
  `CLOUDFLARE_TURNSTILE_SECRET_KEY` (API) for the message-search captcha.
- **System user**: after the first deploy, create the system user row in
  the database so the API can process events. Use the generated
  `EVENTS_QUEUE_USER_API_KEY` value from the compose environment and the
  ID `system-user-id`:

  ```sql
  INSERT INTO users (id, api_key, email)
  VALUES ('system-user-id', '<EVENTS_QUEUE_USER_API_KEY>', 'system@domain.com');
  ```

  Then restart the API service.
- **Android app**: install the httpSMS Android app built with your own
  `google-services.json` on the phone that will send/receive SMS — that
  part lives on your phone, outside Dokploy, like any SMS gateway.

Full upstream self-hosting guide:
https://github.com/NdoleStudio/httpsms#self-host-setup---docker

## First run

1. Deploy the template and open your domain — the landing page and login
   page load right away.
2. Fill in your secret keys (above) in the environment and redeploy.
3. Create the system user row and restart the API.
4. Sign up / sign in with your Firebase email/password account, install
   the Android app on your phone, and start sending SMS via the API.

Tested on Dokploy (2026-12-25): deployed from this compose, the web UI
landing page and `/login/` serve with HTTP 200. Without Firebase keys the
API cannot initialize Firebase Auth, so sign-in/SMS stay disabled until
your keys are set — that is expected.

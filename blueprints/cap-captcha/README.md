# Cap CAPTCHA

Runs [Cap](https://trycap.dev) - a privacy-first, self-hosted CAPTCHA
alternative. There are no puzzles and no tracking: the visitor's browser
quietly solves a few small challenges in the background (GPU-resistant
proof-of-work and instrumentation checks), which also helps stop autonomous
AI agents from consuming your resources. The template deploys the official
`tiago2/cap` image with its own Valkey store, and exposes the Cap dashboard
on your Dokploy domain (the app listens on port 3000 internally).

Tested on Dokploy: deployed live and verified - signed in to the dashboard
with the generated admin key and opened the site-key creation flow over
HTTPS on the Dokploy domain.

## First run

1. After deploying, open this app in Dokploy and copy the generated
   `ADMIN_KEY` value from the **Environment** tab - Dokploy created it for
   you at deploy time (see `template.toml`).
2. Open your domain and sign in with that admin key.
3. Create a **site key** for each website you want to protect, add the Cap
   widget to your forms, and verify each token server-side (see the
   [Cap documentation](https://trycap.dev)).

## Secrets & data

The admin key is generated automatically at deploy time (see
`template.toml`) - you never invent or hardcode it. Cap's data lives in the
`cap-data` volume and the Valkey store in `valkey-data`; both survive
redeploys.

## Security note

Anyone with the admin key controls this Cap instance and its site keys.
Keep the generated key private, and rotate it (change `ADMIN_KEY` and
redeploy) if it ever leaks.

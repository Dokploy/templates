# OpenStock

OpenStock is a self-hosted market platform for tracking stock prices, building a personal watchlist, and browsing company profiles, charts, and market dashboards. It uses MongoDB to store accounts and watchlists.

## First run

1. Deploy the template. On a real domain, first set `BETTER_AUTH_URL` to `https://<your-domain>` in the Environment tab and redeploy so sign-in accepts that origin.
2. On first boot, the app creates an initial account automatically. Sign in with email `admin@openstock.local` and the generated `MONGO_ROOT_PASSWORD` value from the Environment tab. That same generated password is the MongoDB root password.
3. Change the account password from the profile page after your first login, or create a separate personal account.
4. Add a Finnhub API key in the Environment tab (`FINNHUB_API_KEY`) and redeploy to enable live quotes, search, and price data. Create a free key on the Finnhub website.

The session-signing secret (`BETTER_AUTH_SECRET`) and the MongoDB root password (`MONGO_ROOT_PASSWORD`) are generated automatically when the template is deployed and are not shown in plaintext here. Declared limitation: the MongoDB root password is applied to the database only when the `mongo-data` volume is first created, so changing `MONGO_ROOT_PASSWORD` later is ineffective on an existing database; the initial sign-in account is created with the current value if it does not exist yet. There is no hardcoded default password in the image.

> [!WARNING]
> Open signup is available. Anyone who can reach the URL can create an account, save watchlists and named lists, and trigger quote and search requests that consume the deployer's Finnhub API rate limit. If you expose this instance publicly, protect it with Dokploy Access or another reverse-proxy authentication layer.

A Finnhub API key must be supplied by the deployer in the Environment tab; market quotes, search, and price data depend on it and no key is bundled.

## Authentication

OpenStock has email-and-password accounts with open registration. Visitors can browse the public company directory (`/s`), company previews (`/s/<ticker>`), and comparison guides (`/compare`) without signing in. An account is required for the dashboard, starred watchlist, and named lists. Password reset by email requires the optional mail setup below.

## Changing the domain

The app's public URL is stored in `BETTER_AUTH_URL` and is checked against the browser's origin during sign-in. After changing the domain, update these environment variables in the Environment tab and redeploy:

- `BETTER_AUTH_URL`: `https://<your-domain>` (use the HTTPS form `https://` for public URLs)

Only if you configured those optional integrations, also update these in the Environment tab:

- `ADANOS_API_BASE_URL`: the base URL for your Adanos sentiment API, if you overrode the default
- `MINIMAX_BASE_URL`: the base URL for your MiniMax AI provider, if you overrode the default
- `NODEMAILER_EMAIL`: the sender address for your mail account, if you configured outbound email

Sign-in cookies are tied to the domain, so users sign in again on the new address. If you configure social sign-in or Inngest, update their callback or endpoint URLs to the new domain as well.

Untested on a real domain: local trials use HTTP on `*.localhost`.

## Optional external services

These features are not enabled by default and can be added in the Environment tab with your own keys:

- **Inngest** (`INNGEST_SIGNING_KEY`, `INNGEST_EVENT_KEY`): background jobs for welcome emails, price alerts, and the weekly digest. Register the app endpoint at `https://<your-domain>/api/inngest` in the Inngest dashboard.
- **Email** (`NODEMAILER_EMAIL`, `NODEMAILER_PASSWORD`): Gmail address and app password for welcome, alert, and password-reset emails. Without them, emails are skipped.
- **AI** (`GEMINI_API_KEY`, `MINIMAX_API_KEY`, or `SIRAY_API_KEY`): AI-written welcome emails and news digests.
- **Market insights** (`ADANOS_API_KEY`, `ALPHAI_API_KEY`): sentiment and scored-news cards on stock pages.
- **Social sign-in** (`GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET`, `GITHUB_CLIENT_ID`/`GITHUB_CLIENT_SECRET`): Google and GitHub login; set the callback URLs to `https://<your-domain>/api/auth/callback/google` and `https://<your-domain>/api/auth/callback/github`.
- **Kit** (`KIT_API_KEY`, `KIT_API_SECRET`, `KIT_WELCOME_FORM_ID`): weekly newsletter broadcasts.

## Excluded services

None of the services in the upstream Docker Compose file are excluded: both `openstock` and `mongodb` are included. The app creates the initial sign-in account on first boot from the generated password. Optional external providers listed above are not part of the upstream Compose stack and are not bundled.

## Declared limitations

- **External market data key required:** A Finnhub API key must be supplied by the deployer in the Environment tab; market quotes, search, and price data depend on it and no key is bundled. Without it, accounts, the public company directory, and watchlist entries still work, but quotes and search results are unavailable.
- **Cached data mode only:** The prebuilt image is compiled in `cached` mode, so quotes refresh hourly. `realtime` mode (15-second quotes and emailed price alerts) requires building the image from source with the realtime data mode selected at build time; setting variables at runtime cannot change it.
- **Alerts shown as a Cloud feature:** In the prebuilt cached image, the Alerts panel directs users to OpenStock Cloud; emailed price alerts are not active without realtime mode and background jobs.
- **Public URL must match the browser origin:** Better Auth rejects sign-in requests whose origin differs from `BETTER_AUTH_URL`. The template defaults to `http://openstock.localhost` for local trials; set `BETTER_AUTH_URL` to `https://<your-domain>` in the Environment tab and redeploy before signing in on a real domain.
- **Release-tag offset:** The pinned prebuilt image `ghcr.io/open-dev-society/openstock:2026.11.22` is the newest release-tagged image published on GHCR; newer upstream source releases do not yet have a matching published image.
- **Background jobs not bundled:** Inngest, email delivery, AI digests, and scheduled alerts are not deployed; add the optional keys above and connect the Inngest endpoint if you need them.
- **Logo shape:** The upstream OpenStock wordmark is a wide 750x140 banner, used as published by the project.

# EmbyStat

Runs [EmbyStat](https://github.com/mregni/EmbyStat) — a personal web
server that calculates all kinds of statistics from your (local) Emby
server: library, user and playback statistics in a web dashboard. The
template deploys the upstream project's own Docker image
(`uping/embystat`, the image documented in the project's README and
wiki) and exposes the web UI on your Dokploy domain (the service
listens on port 6555 internally).

Note: upstream EmbyStat is no longer actively developed (the project
describes itself as alpha). The pinned `beta-linux-x64` tag is the
stable Linux channel documented in the project's Docker wiki page;
there is no version-numbered tag — upstream only publishes
`beta` / `nightly` channel tags.

## First run

1. Open your domain — EmbyStat opens its setup wizard.
2. In the wizard, point EmbyStat at your Emby server (URL and an Emby
   API key / admin credentials from your Emby server) and let it run
   the first synchronisation.
3. Statistics appear on the dashboard once the first sync finishes.

## Data

EmbyStat's configuration and its local statistics database live in
the `config` volume (`/app/config`), so they survive redeploys.

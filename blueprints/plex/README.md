# Plex

Runs [Plex Media Server](https://github.com/plexinc/pms-docker) — the
official Plex Docker image. Plex organizes your movies, TV shows, music
and photos and streams them to Plex apps on all your devices. The
template deploys a single service (`plexinc/pms-docker:1.43.6.11212-fa660d0cd`)
with persistent volumes for configuration, transcoding and media.

## First run

1. Open the domain — it redirects to the Plex web UI at `/web`.
2. Sign in with your Plex account and complete the server setup wizard
   (name the server, add your media libraries from `/data`).
3. This template deliberately does **not** set `PLEX_CLAIM`: claim the
   server from the web UI during setup while signed in. If the server is
   on a different network than your browser and Plex asks for a claim
   token, get one from https://www.plex.tv/claim and add it as the
   `PLEX_CLAIM` environment variable, then redeploy (tokens expire
   after a few minutes).

## Data

- `config` volume → `/config` (server configuration and library metadata)
- `transcode` volume → `/transcode` (temporary transcoding files)
- `data` volume → `/data` (media directory — add your libraries from here)

All volumes survive redeploys. Timezone is set to `Africa/Cairo` via
the `TZ` environment variable; change it in the compose file if needed.

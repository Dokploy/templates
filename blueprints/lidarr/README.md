# Lidarr

Runs [Lidarr](https://github.com/Lidarr/Lidarr) — a music collection
manager for Usenet and BitTorrent users, from the Servarr family. It
monitors RSS feeds for new releases from your favourite artists, then
grabs, sorts and renames them so your media server (Plex, Jellyfin,
Emby) picks them up. The template deploys the `linuxserver/lidarr`
image (the Lidarr team publishes no official Docker image of its own —
the Servarr wiki points to the LinuxServer.io image) and exposes the
web UI on your Dokploy domain (the service listens on port 8686
internally).

## First run

1. Open your domain — on first run Lidarr opens a setup /
   authentication wizard. Create the admin account when prompted and
   sign in; do not leave the instance unauthenticated.
2. Go to **Settings → Media Management** and confirm the root folder
   points at `/music`.
3. Add your indexers under **Settings → Indexers** and a download
   client under **Settings → Download Clients**, then add your first
   artist.

## Your library paths

The template maps two host paths into the container — set them at
deploy time:

- `MUSIC_PATH` → `/music` — where finished music lives (your media
  library).
- `DOWNLOADS_PATH` → `/downloads` — where your download client puts
  files.

The host folders must be writable by the container user (PUID 1000 by
default). Lidarr's own database and settings live in the `config`
volume (`/config`), so they survive redeploys.

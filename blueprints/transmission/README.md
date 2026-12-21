# Transmission

Runs [Transmission](https://github.com/transmission/transmission) — the
fast, easy and free BitTorrent client — using the maintained
LinuxServer.io image (`linuxserver/transmission:4.0.6`; the upstream
project itself ships no Docker image). Transmission's daemon serves a
full web UI on port 9091, so you can add, monitor and remove torrents
from any browser.

## First run

1. Open the domain — the Transmission web UI loads directly.
2. Click the folder / wrench icons in the web UI to set your download
   location and preferences; add a torrent by URL, magnet link or
   `.torrent` file upload.

## Optional web UI authentication (recommended for public exposure)

The template exposes two optional variables:

- `USER` — set `transmission_user` in the template variables to
  protect the web UI with a username.
- `PASS` — `transmission_password` (generated automatically at deploy
  time by default). Set a username and keep this password to enable
  HTTP authentication on the web UI / RPC interface.

Leave the username empty only on a private network — anyone who can
reach the domain can otherwise control the client.

## Configuration & data

- Runs as `PUID=1000` / `PGID=1000` with `TZ=Africa/Cairo` (edit the
  compose to change them).
- Peer port 51413 (TCP/UDP) is declared alongside the web UI port;
  publish it on your host / firewall if you want incoming peer
  connections.
- Configuration lives in the `config` volume, finished downloads in
  `downloads`, and torrent files dropped into `watch` are picked up
  automatically; all survive redeploys.

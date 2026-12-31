# Jackett

[Jackett](https://github.com/Jackett/Jackett) (GPL-2.0) works as a proxy server: it translates queries from apps such as Sonarr, Radarr, Lidarr and qBittorrent into tracker-site-specific HTTP queries, parses the response, and sends results back as Torznab/TorrentPotato feeds. It is a single maintained repository of indexer scraping and translation logic, so the other apps don't each have to maintain it.

This template deploys the LinuxServer.io image upstream's README points to (`lscr.io/linuxserver/jackett:latest`, tested with Jackett 0.25.307) plus a small Caddy sidecar. Jackett's config and API key are stored in the `jackett-config` volume; `jackett-downloads` covers the image's `/downloads` path. `AUTO_UPDATE` is off — update by pulling a newer image and redeploying, as LinuxServer recommends.

## ⚠️ No admin password by default — set one immediately

A fresh Jackett has external access enabled with **no admin password**, and Jackett itself shows a red security warning about it. Anyone who can reach this domain can open the dashboard, add or change indexers (including any tracker credentials you enter), copy the API key shown at the top of the dashboard, and set an admin password themselves to lock you out.

**Immediately after deploying, open the dashboard and set an admin password in Jackett's settings**, before sharing the link. There is no generated password to look up — the password is the one you set there. Even with a password set, only add indexers you are allowed to use, and consider restricting the domain to your own network.

## Why the proxy sidecar?

The domain points at a small Caddy sidecar (`jackett-proxy`, port 8080) instead of Jackett directly. It sets `X-Forwarded-Proto: https` so Jackett knows the public scheme is HTTPS; without it, behind Dokploy's HTTPS domain Jackett generates `http://` redirect/login URLs and the dashboard login flow breaks. Torznab clients (Sonarr/Radarr) use the same public domain and the API key from the dashboard.

## Configuration

- `TZ` defaults to `UTC`; change it to your timezone if you want timestamps in local time.
- Optional FlareSolverr and OMDb integrations are supported upstream but not bundled here; see the upstream README.

## Updating

The image follows `latest` (Jackett releases very frequently; this template was tested with 0.25.307). Redeploy to pull the current stable build; the config volume is kept.

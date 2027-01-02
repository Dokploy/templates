# ZoneMinder

ZoneMinder is an open-source CCTV and video surveillance application supporting IP, USB, and analog cameras with a web console.

## First Run

Open the assigned domain. On first visit ZoneMinder shows its privacy notice. Accept or decline telemetry to reach the console. The web UI is served at `/zm`.

## Authentication

ZoneMinder 1.38 starts with authentication off (`OPT_USE_AUTH` is disabled). The login system exists, and the default account is `admin` / `admin`. Anyone who can reach the URL can use the console until authentication is enabled.

To enable authentication, open **Options > Authentication > OPT_USE_AUTH**, then log in as `admin` / `admin` and change that password under **Options > Users**.

If exposing ZoneMinder to the internet, enable authentication immediately.

## Persistence

Events and images live in `/var/cache/zoneminder` (`events`). Logs live in `/var/log/zm` (`logs`). Extra config such as `go2rtc.yaml` lives in `/config` (`config`). The MariaDB database lives in `db-data`. `/dev/shm`, `/run`, and `/tmp` are tmpfs mounts from the official compose.

## Excluded services

- `pyzm-serve`: object detection is behind the official `ml` profile and needs the `-es` image. Feature loss: no object-detection sidecar.
- Host ports 8555 and 9000: Dokploy domains route HTTP only. Feature loss: WebRTC live view and the event-server WebSocket are not published.

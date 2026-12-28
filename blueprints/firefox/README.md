# Firefox

Runs [docker-firefox](https://github.com/jlesage/docker-firefox) by
jlesage — Mozilla Firefox inside a Docker container, usable from any
web browser. The template deploys a single service
(`jlesage/firefox:v26.11.3`) with a persistent volume for the browser
profile and configuration.

## First run

1. Open the domain — the noVNC web interface loads and connects to the
   Firefox session automatically.
2. Firefox starts on first load (`KEEP_APP_RUNNING=1` restarts it if
   it closes). No login or password is configured by default.

> **Security note:** by default this container has no access password —
> anyone who can open the domain can use the browser session. Set the
> `VNC_PASSWORD` (and/or `WEB_AUTHENTICATION`) environment variables in
> Dokploy before exposing it publicly for real use. The raw VNC port
> 5900 is intentionally **not** exposed by this template; only the web
> interface on port 5800 is routed.

## Data

- `config` volume → `/config` (Firefox profile, downloads and settings)

The volume survives redeploys. Display size defaults to 1280×768
(`DISPLAY_WIDTH` / `DISPLAY_HEIGHT`); timezone is `Africa/Cairo` via
the `TZ` environment variable.

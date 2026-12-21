# Koel

Runs the official [Koel](https://github.com/koel/koel) Docker image
`phanan/koel:10.0.0` (Apache + PHP, port 80) with MariaDB 11.8
in-stack. The music library lives in the `koel-music` volume
(`/music`); a `koel-init` sidecar runs `koel:init` on deploy to create the default admin (the image entrypoint alone only runs migrations when config comes from environment variables).

## Authentication / first run

**Default admin account**: `admin@koel.dev` / `KoelIsCool` — log in and
change the password (and email) immediately in the web interface,
before sharing the URL. The library starts empty; add music files to
the `/music` volume and trigger a scan from the UI.

The domain points at a small Caddy proxy (`koel-proxy`, port 8080)
that sets `X-Forwarded-Proto: https` before forwarding to Koel.
Koel runs with `FORCE_HTTPS=true` and builds its frontend
`base_url` from the forwarded proto; without it the page embeds an
`http://` base URL and browsers block the login POST as mixed
content. Keep the domain on the proxy service.

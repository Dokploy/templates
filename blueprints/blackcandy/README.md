# Black Candy

Runs [Black Candy](https://github.com/blackcandy-org/blackcandy) `3.2.2` — a self-hosted music streaming server and personal music center with a web player and official mobile apps. This template uses the built-in SQLite database, so it is a single container with no external database to provision.

## First run

1. Deploy and open the domain.
2. Log in with the initial admin account `admin@admin.com` / `foobar`.
3. **Change that password immediately** — it is a public upstream default.
4. Put music files in the `blackcandy-media` volume (mounted at `/media_data`) and let Black Candy scan the library from the admin settings.

Enable HTTPS on the domain. `FORCE_SSL=true` is set because Dokploy terminates TLS at the domain: without it Rails sees plain HTTP behind the proxy, the browser's `https://` Origin never matches the request URL, and login fails CSRF validation (found in the live trial). A small Caddy `proxy` service fronts the app and sets `X-Forwarded-Proto: https`, so login also works behind TLS-terminating proxies that do not forward the original scheme (with `FORCE_SSL` alone that setup redirect-loops).

## Data

Application data (SQLite database and uploads) lives in the `blackcandy-storage` volume mounted at `/rails/storage`; your music library lives in `blackcandy-media` at `/media_data`. Back up both volumes together with the generated `secret_key_base` value — changing it invalidates existing sessions. PostgreSQL is supported upstream if SQLite is not enough.

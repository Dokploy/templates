# Gonic

Lightweight Subsonic-compatible music streaming server with a web player.

## First login

- Default login: **admin / admin**
- **Change the password immediately after your first login** in the admin panel.
- A sample song is seeded into the music volume by the `gonic-init` service on first deploy, so the library is not empty; add your own music to the `gonic-music` volume and rescan (a scan also runs at start).
- Data, playlists and cache live in the `gonic-data`, `gonic-playlists` and `gonic-cache` volumes.

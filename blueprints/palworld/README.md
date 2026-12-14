# Palworld

Runs a [Palworld](https://github.com/thijsvanloef/palworld-server-docker)
dedicated server using the `thijsvanloef/palworld-server-docker:v2.8.1-linux`
image. The server downloads/updates the game on boot, takes scheduled
backups, and exposes RCON plus a REST API for administration.

Palworld clients connect over UDP, so the game ports are published on
the host (Traefik cannot route UDP game traffic):

- **Game:** `<your-server>:8211` (UDP) — enter this address in the
  game's dedicated-server connect box, with the generated
  `SERVER_PASSWORD`
- **Steam query:** `27015` (UDP)

The template domain points at the **REST API** (port 8212, HTTP Basic
auth with the generated `ADMIN_PASSWORD`, user `admin`) — for example
`GET https://<your-domain>/v1/api/info`. It is an admin API, not a game
endpoint; keep the password private.

## First run

1. Deploy the template. First boot downloads the full game server
   (several GB) and can take a while; watch for the log line announcing
   the server is running.
2. Connect from Palworld's multiplayer menu → "Join Multiplayer Game"
   → enter `<your-server>:8211` and the server password at the bottom.
3. In game, open the console with the admin password
   (`/AdminPassword <ADMIN_PASSWORD>`) to use admin commands.

## Requirements

Palworld is a heavy server: plan on **at least 4 CPU cores and 8 GB of
free RAM** (16 GB recommended for larger worlds). The game files and
saves live in the `data` volume, so disk usage grows with your world.

## Configuration

Environment variables in the compose file control the world:
`PLAYERS`, `SERVER_NAME`, difficulty and rate multipliers
(`EXP_RATE`, `PAL_CAPTURE_RATE`, ...), backups (`BACKUP_ENABLED`,
`BACKUP_CRON_EXPRESSION`), auto-updates and auto-reboots. See the
upstream docs for the full list.

## Data

- `data` volume → `/palworld` (game files, `Pal/Saved` world saves,
  backups)

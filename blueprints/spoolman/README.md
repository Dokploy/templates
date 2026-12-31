# Spoolman

[Spoolman](https://github.com/Donkie/Spoolman) is a self-hosted (MIT) web service to manage your 3D-printer filament spools and monitor their usage: manufacturers, filaments and individual spools with remaining weight, a label designer, a REST API, and integrations that subtract filament as prints run (Klipper via Moonraker, OctoPrint).

This template deploys upstream's official `ghcr.io/donkie/spoolman:0.27.1` image on port 8000. The SQLite database is stored in the `spoolman-data` volume, so your inventory survives redeploys.

## ⚠️ No login

Spoolman has **no login and no account system**. Anyone who can reach the domain can read and change your whole inventory — add, edit and delete spools, filaments and manufacturers — through the web UI and the REST API. Upstream intends Spoolman for a trusted home network; read its security guidance before exposing an instance. If the domain is reachable from the internet, put it behind your own access control (for example a reverse-proxy auth layer) or a private network.

There is no generated password to look up, because there is nothing to sign in to.

## Configuration

- `SPOOLMAN_ALLOWED_HOSTS` is set to the generated domain. If you attach a different domain in Dokploy, update this variable to the new host and redeploy, or Spoolman may reject requests.
- `TZ` defaults to `UTC`; change it to your timezone if you want timestamps in local time.

## Updating

The image is pinned to `0.27.1`, the version this template was tested with. To update, change the image tag to a newer release and redeploy; the data volume is kept.

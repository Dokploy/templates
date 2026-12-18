# Maintainerr

Runs [Maintainerr](https://github.com/Maintainerr/Maintainerr) `3.34.0` — a rule-based collection manager that automatically cleans up watched or forgotten media on Plex, Jellyfin and Emby, optionally integrating with Sonarr, Radarr and Seerr.

## First run

1. Deploy and open the domain.
2. Pick your media server and connect it (URL + token/API key), then add Sonarr, Radarr or Seerr under Services if you use them.
3. Create rules and collections; review what a rule matches before enabling automatic deletion.

## Security

**Maintainerr has no built-in login.** Anyone who can reach the domain can change rules and trigger deletions on your media server. Do not expose this template on the public internet without an authenticating reverse proxy, VPN or equivalent access control in front of it.

## Data

The database and logs live in the `maintainerr-data` volume mounted at `/opt/data`. Back up that volume before upgrading or downgrading.

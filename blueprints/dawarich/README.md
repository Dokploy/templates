# Dawarich

Dawarich 1.26.1 (`freikin/dawarich:1.26.1`) with PostGIS 17 and Redis 8, plus the Sidekiq worker. `APPLICATION_HOSTS` is set from the deployment domain and the protocol is https; a small Caddy sidecar forwards `X-Forwarded-Proto: https` so Rails' force-SSL does not redirect-loop behind Dokploy's proxy.

## Authentication — first registered user is the admin

There is no default credential: **the first account registered becomes the administrator**. Register immediately after deploying, before sharing the URL, then close public registration in the admin settings if you do not want other users. Location history is sensitive data — treat the admin password accordingly.

## Caveats

- Reverse geocoding uses external services unless you configure your own; check Dawarich's docs for the privacy trade-offs.
- `SECRET_KEY_BASE` is generated per deployment; changing it invalidates sessions.

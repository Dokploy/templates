# Zammad

Zammad 7.3.1 (official `ghcr.io/zammad/zammad` image, following the official `zammad-docker-compose` layout: init, Rails server, websocket, scheduler and nginx services) with PostgreSQL 17, Redis 8 and Memcached. The public entry point is the nginx service on port 8080.

**Elasticsearch is disabled** (`ELASTICSEARCH_ENABLED=false`, the upstream-supported scenario for small installs): it needs a host kernel setting (`vm.max_map_count`) that a one-click template cannot set, and several GB of RAM. Ticket search falls back to the database; enable Elasticsearch yourself if you need full-text search at scale.

## Authentication — first visitor creates the admin

On first start Zammad shows the getting-started wizard: **the first visitor creates the administrator account**. Complete it immediately after deploying, before sharing the URL. There is no default credential.

## Caveats

- Zammad is heavy: budget at least ~4 GB RAM for the stack.
- Email channels, backups and the FQDN/https settings are configured inside Zammad after first login.

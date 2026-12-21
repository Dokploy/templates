# Kuzzle

Deploy, then open the generated domain: the root URL answers with the Kuzzle server info JSON (API routes and version), which confirms the API is up.

Kuzzle is API-first and ships no bundled web UI. Create the first administrator, then manage data and security either way:

- With the hosted Kuzzle Admin Console (https://console.kuzzle.io): add a new environment pointing at your generated domain (port 443, HTTPS on) and create the first admin account from there.
- Or with one API call before any admin exists: `POST https://<your-domain>/users/_first?strategy=local` with a JSON body holding your chosen `content` (profileIds `["admin"]`) and `credentials.local` (username and password).

Elasticsearch data and the Redis cache live in persistent volumes; back up the Elasticsearch volume before upgrades. Elasticsearch may require the host kernel setting `vm.max_map_count=262144` on some servers.

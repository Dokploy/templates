# Mathesar

Mathesar spreadsheet-like UI for PostgreSQL, with its own PostgreSQL 17 for internal data. A small Caddy proxy sidecar forwards the HTTPS scheme/host so Django accepts form posts behind Dokploy's proxy. The database password and Django `SECRET_KEY` are generated per deployment (keep the secret key: it encrypts saved database passwords).

## Authentication — first visitor creates the admin, claim immediately

There is no default account. The first visitor is prompted to create the administrator account — open the site and claim it immediately after deploying, and do not leave a fresh instance unattended on a public domain.

# drawDB

[drawDB](https://github.com/drawdb-io/drawdb) is a free, open-source (AGPL-3.0) database diagram editor and SQL generator that runs in your browser. Build entity-relationship diagrams visually, import and export SQL scripts, and generate migrations for MySQL, PostgreSQL, SQLite, MariaDB, SQL Server and Oracle — without creating an account.

This template deploys upstream's official `ghcr.io/drawdb-io/drawdb:v1.9.0` image, which serves the editor on port 80. There is no database and no volume: **diagrams are stored in each visitor's browser storage**, so back up your work by exporting it, and expect a different browser or device to start empty.

## ⚠️ No login

drawDB has **no login and no account system** — anyone who can reach the domain can open the editor. Nothing is stored on the server and visitors cannot see each other's diagrams, so this does not expose your data, but the domain itself is not private. If you need access restricted, put the domain behind your own access control (for example a reverse-proxy auth layer or a private network).

There is no generated password to look up, because there is nothing to sign in to.

## Optional sharing backend

Sharing diagrams needs the separate [drawdb-server](https://github.com/drawdb-io/drawdb-server). If you run one, set `VITE_BACKEND_URL` in the environment to its URL and redeploy; no rebuild is needed. Left empty (the default), the editor works fully standalone without sharing. The paid drawDB Pro cloud features (cloud sync, teams, AI) are a hosted service and are not part of this image.

## Updating

The image is pinned to `v1.9.0`, the version this template was tested with. To update, change the image tag to a newer release and redeploy; diagrams in visitors' browsers are unaffected.

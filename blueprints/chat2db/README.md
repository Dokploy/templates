# Chat2DB

Chat2DB is an open-source database client with a browser interface for browsing schemas, writing and running SQL queries, and visualizing query results. It does not bundle a database; you connect it to your own MySQL, PostgreSQL, Oracle, SQL Server, SQLite, or other supported databases. A small nginx front end serves the web domain and returns 404 for dotfile paths.

## First run

1. Deploy the template and open the domain assigned to it. On first boot, the container generates a 32-byte AES-256-GCM encryption key at `/root/.chat2db-community/encryption.key` on the named volume `chat2db-data` and stores Chat2DB's local settings there.
2. Add a database connection in the web UI using the service name and port of a database container on the same Dokploy network. To connect to a database running on the Docker host instead, add `extra_hosts: ["host.docker.internal:host-gateway"]` to the `chat2db` service in `docker-compose.yml` and redeploy, then enter `host.docker.internal:<port>` in the connection form; the host database must listen on an interface reachable from the Docker bridge rather than only the host loopback interface.
3. Back up the `chat2db-data` volume: replacing or losing it generates a new encryption key, making previously saved datasource passwords and API keys unreadable.

> [!WARNING]
> This app has no login. Without authentication, unauthenticated visitors can:
> - Visitors can create, edit, and delete saved database connections using the deployer's database credentials, including connections to host.docker.internal
> - Visitors can run arbitrary SQL against connected databases, read table contents, and export large values
> - Visitors can create, edit, or delete saved queries and connection settings stored in the chat2db-data volume
> Protect the deployment with Dokploy Access or another authenticating reverse proxy before exposing it beyond localhost.

## Authentication

There is no user account or password prompt in Chat2DB Community. Access control must be provided at the reverse proxy or network layer.

## Changing the domain

The web route is attached to the `chat2db-proxy` service on port `80` and forwards to `chat2db:10825`. After changing the domain in Dokploy, open the new `https://` address (or `http://` on the local trial domain). Untested on a real domain: local trials use HTTP on `*.localhost`.

## Excluded services

None of the services in the upstream Compose file are excluded: the single `chat2db` service is included. The upstream host bind mount for `~/.config/chat2db-community/encryption.key` is replaced by a generated key on the `chat2db-data` volume so no host file must be created before deployment.

## Declared limitations

- **No built-in authentication:** access control is external to the app; see the warning above.
- **No bundled database:** Chat2DB is a client. Supply your own database connections; external databases must be reachable from the container network.
- **Generated encryption key lifecycle:** the key is created once on the `chat2db-data` named volume. Losing or recreating that volume invalidates stored datasource passwords and AI keys.
- **Upstream env key file replaced:** upstream Compose requires a pre-created encryption-key bind mount; this template generates the same AES-256-GCM key inside the container instead.
- **Web profile and origin policy:** Chat2DB Community only accepts state-changing browser requests from a short hardcoded list of `localhost` origins in its release profile. This template runs the official `dev` Spring profile shipped in the image so the app works when served through a Dokploy domain. That profile disables the origin allowlist, so Dokploy Access or another authenticating reverse proxy is mandatory before exposing the URL; the app itself has no login and trusts every origin.
- **SQLite JDBC driver:** other database drivers are downloaded on demand by the app from Chat2DB's CDN; for SQLite connections, the template fetches the pinned `sqlite-jdbc-3.39.3.0.jar` on first boot, verifies its SHA-256 checksum, and caches it in `/root/.chat2db-community/jdbc-lib` on the `chat2db-data` volume. The driver version is fixed to the app's published driver URL and can change on a future app upgrade; existing SQLite files remain readable, and other database types still use the app's built-in driver download mechanism.

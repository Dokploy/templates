# Bagisto

Bagisto is an open-source e-commerce platform built on Laravel. This template deploys the official single-container production appliance (`webkul/bagisto:2.5.3`), which bundles the Nginx web server, PHP-FPM, MySQL 8.0 with a pre-seeded catalog, the queue worker, Reverb real-time notifications, and the Laravel scheduler.

## First run

1. Deploy the template and open the domain assigned to it. The storefront is available immediately with the sample catalog.
2. Sign in to the admin panel at `/admin/login` with the documented upstream default credentials: email `admin@example.com` and password `admin123`.
3. Change the admin password in the admin panel at /admin/account after the first login; this updates the admin account password in the bundled database and invalidates existing admin sessions.
4. On a real domain, set `APP_URL` to `https://<your-domain>` in the Environment tab and redeploy so generated store links and Reverb websocket URLs match the served origin.

`APP_KEY` is generated automatically per deployment. The bundled MySQL database uses the appliance's internal local credentials and is not exposed outside the container.

> [!WARNING]
> The image ships with the publicly documented default administrator login `admin@example.com` / `admin123`. Anyone who can reach the admin panel can sign in with those credentials, change products, prices, orders, and customer data, and access the admin API. Change the password immediately after the first login and put the deployment behind Dokploy Access or a private network before exposing it publicly.

## Authentication

The storefront allows public browsing and customer registration. The `/admin` area requires a login; there is no public admin signup. Password reset and outbound customer email require configuring an SMTP provider in the Environment tab (not enabled by default).

## Changing the domain

The application's public URL is stored in `APP_URL`. After changing the domain, update it in the Environment tab and redeploy:

- `APP_URL`: `https://<your-domain>` (use the HTTPS form `https://` for public URLs)

Sign-in cookies and generated links are tied to the domain, so sign in again on the new address. Untested on a real domain: local trials use HTTP on `*.localhost`.

## Excluded services

The upstream development `docker-compose.yml` is replaced by the single-container production appliance, so all of its development orchestration services are excluded. The appliance already includes Nginx, PHP-FPM, bundled MySQL 8.0, the queue worker, Reverb, and cron scheduling.

- `laravel.test`: The Laravel Sail development container and its host source bind mount are replaced by the official single-container production appliance webkul/bagisto:2.5.3, which bundles Nginx, PHP-FPM, MySQL 8.0, the queue worker, Reverb and the scheduler. Feature loss: Sail's host source bind mount and development tooling (Xdebug, local Artisan container) are not present; all application code and the pre-seeded store are baked into the production image.
- `nginx`: None; Nginx is bundled in the production appliance.
- `apache`: None; Nginx is bundled in the production appliance.
- `litespeed`: None; Nginx is bundled in the production appliance.
- `mysql`: None; MySQL 8.0 is bundled inside the appliance.
- `mariadb`: MariaDB is not available; bundled MySQL 8.0 is used instead.
- `pgsql`: PostgreSQL is not available; bundled MySQL 8.0 is used instead.
- `redis`: Redis-backed cache and queues are not available.
- `elasticsearch`: Elasticsearch-backed catalog search is not available.
- `kibana`: Kibana dashboards are not available.
- `mailpit`: No bundled mail catcher; outbound email requires an external SMTP provider.

## Declared limitations

- **Single-container production appliance:** the published `webkul/bagisto:2.5.3` image replaces the upstream `sail-8.4/app` development build and all of its companion compose services, so the deployment is one service with named volumes rather than the upstream development stack. The Laravel Sail development container and its host source bind mount are replaced by the official single-container production appliance webkul/bagisto:2.5.3, which bundles Nginx, PHP-FPM, MySQL 8.0, the queue worker, Reverb and the scheduler.
- **Bundled database credentials:** MySQL runs inside the container with the appliance's built-in `bagisto` database and local credentials, reachable only within the container. Do not override the database password unless you also point the database host at an external database; a generated password would break the bundled connection. To use an external MySQL or MariaDB service on the Docker host, set the database host, port, database name, username and password in the Environment tab and redeploy (the variable names are documented in the [Bagisto production image guide](https://raw.githubusercontent.com/bagisto/bagisto/a11ea36384a8dd77a20bae6930e2da68359ad852/docker/production/README.md)). The host database must listen on an interface reachable from the Docker bridge rather than only the host loopback interface, and `host.docker.internal` is already resolvable from the container. When the database host is external, the image stops its bundled MySQL, and existing data in the `bagisto-db` volume is not migrated automatically.
- **Default administrator credentials:** the image pre-seeds `admin@example.com` / `admin123`; changing that password is a one-time in-app step documented above.
- **Outbound email and Elasticsearch search:** not bundled; optional SMTP and search integrations are left to the deployer.
- **Host service access:** the upstream development environment names XDEBUG_CONFIG, DB_HOST, MEMCACHED_HOST, REDIS_HOST, MAIL_HOST, REVERB_HOST and VITE_HOST for local or host services. This appliance bundles its own database, cache, queue and Reverb, so only an external database or SMTP relay is normally needed. To reach a service running on the Docker host, enter host.docker.internal in the database host or mail host setting in the Environment tab; the container already resolves host.docker.internal and the host service must listen on an interface reachable from the Docker bridge rather than only the host loopback interface.
Limitation: credential rotation of the default admin password is a manual in-app step and was not executed on persisted state during automated verification, and changing it invalidates existing admin sessions.
- **Logo shape:** the upstream Bagisto storefront logo is a wide wordmark (131x29), used as published by the project.

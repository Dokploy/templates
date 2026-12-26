# Vvveb CMS

Runs [Vvveb](https://github.com/givanz/Vvveb) using the official `vvveb/vvvebcms` image with MySQL. On first boot the container downloads the latest application package from [vvveb.com](https://www.vvveb.com/download.php) into the `vvveb-data` volume when `public/index.php` is not present yet.

## First run

1. Wait for MySQL to become healthy and for the first-start download to finish (check deployment logs for unzip activity).
2. Open the assigned domain. If the app is not installed yet, complete the web installer **or** run the CLI install once inside the `vvveb` container:

   ```bash
   php cli.php install module=index host=db user=vvveb password="$MYSQL_PASSWORD" database=vvveb \
     admin[email]=admin@vvveb.local admin[password]="$ADMIN_PASSWORD" engine=mysqli
   ```

   During local template verification, `dtm verify` runs that CLI once with a generated admin email and password.

## Authentication

The admin area requires login after installation.

- **Email**: set during install (trial default `admin@vvveb.local`)
- **Password**: generated during the first-run CLI install on a fresh stack (`dtm verify`)

The public storefront is available without logging in.

Generated database credentials:

- **MYSQL_ROOT_PASSWORD**: MariaDB/MySQL root password (internal; shown in Environment tab).
- **MYSQL_PASSWORD** / **DB_PASSWORD** / **VVVEB_PASSWORD**: application database user `vvveb` (source: `template.toml` `${password:32}` helpers).

## Data

- **db-data**: MySQL data directory at `/var/lib/mysql`.
- **vvveb-data**: Vvveb application tree at `/var/www/html` (config, themes, plugins, media, storage, and caches).

## Excluded services

- **phpmyadmin** — no built-in phpMyAdmin UI in the template; use external MySQL tools if needed (upstream optional sidecar on a separate host port).
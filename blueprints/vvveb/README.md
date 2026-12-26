# Vvveb CMS

Runs [Vvveb](https://github.com/givanz/Vvveb) using the official `vvveb/vvvebcms` image with MySQL. On first boot the container downloads the latest application package from [vvveb.com](https://www.vvveb.com/download.php) into the `vvveb-data` volume when `public/index.php` is not present yet.

> [!WARNING]
> **No admin account is created for you.** This template does not generate an admin email or password, and there is no default admin login. The first visitor who opens the assigned domain and completes the setup wizard becomes the admin and takes over the site. Open the domain and finish the wizard yourself immediately after deploying, before sharing the domain with anyone. If the wizard has already been completed by someone else, delete the stack including its volumes and redeploy fresh.

## First run

1. Wait for MySQL to become healthy and for the first-start download to finish (check deployment logs for unzip activity).
2. Open the assigned domain right away and complete the web installer. If the installer asks for database details, use host `db`, database `vvveb`, user `vvveb`, and the `MYSQL_PASSWORD` value shown in the Environment tab.
3. In the wizard, create the admin account with your own email, username, and a strong password, and keep them somewhere safe — they are the only admin credentials for this site.

### Optional: CLI install instead of the wizard

Only before anyone has completed the web wizard, you can install from a terminal inside the `vvveb` container instead. Replace every `<...>` placeholder with your own value first — the template defines no `ADMIN_PASSWORD` variable and generates no admin password:

```bash
php cli.php install module=index host=db user=vvveb password=<MYSQL_PASSWORD-from-Environment-tab> database=vvveb admin[email]=<your-email> admin[username]=admin admin[password]=<choose-a-strong-password> engine=mysqli
```

## Authentication

After installation, log in to the admin area at `/admin` with the email and password you set in the setup wizard (or in the optional CLI install above). There are no generated or default admin credentials to look up.

The public storefront is available without logging in.

Generated database credentials (internal only — these are not admin logins):

- **MYSQL_ROOT_PASSWORD**: MySQL root password (shown in the Environment tab).
- **MYSQL_PASSWORD** / **DB_PASSWORD** / **VVVEB_PASSWORD**: password for the application database user `vvveb` (source: `template.toml` `${password:32}` helpers; shown in the Environment tab).

## Data

- **db-data**: MySQL data directory at `/var/lib/mysql`.
- **vvveb-data**: Vvveb application tree at `/var/www/html` (config, themes, plugins, media, storage, and caches).

## Excluded services

- **phpmyadmin** — no built-in phpMyAdmin UI in the template; use external MySQL tools if needed (upstream optional sidecar on a separate host port).

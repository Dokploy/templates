# Piwigo

Runs the official [Piwigo](https://github.com/Piwigo/Piwigo) Docker image
`piwigo/piwigo:16.5.0b` (Piwigo 16.5.0, Alpine + nginx + php-fpm, port 80)
with MariaDB 11.8 in-stack.

## Authentication / first run

**Web installer, open to the first visitor**: open the site immediately
after deploy and complete the installation before sharing the URL.
Database settings for the installer:

- Host: `piwigo-mariadb:3306`
- User: `piwigodb_user`
- Password: the generated `db_password` value in the stack environment
- Database name: `piwigodb`

Then create the webmaster (admin) account in the same installer.
Visitor registration is enabled by default afterwards — disable it in
Administration → Configuration → Options if the gallery is private.

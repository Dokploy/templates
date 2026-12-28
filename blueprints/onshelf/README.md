# OnShelf

Runs [OnShelf](https://github.com/jduncan-rva/onshelf) `v2026.12.28-d0d7404`, a
home library and reading tracker. It is one container on port 8089 that keeps
its SQLite databases and book covers in the `onshelf-data` volume.

## First run

Open the domain right after deploying and create the admin account. OnShelf has
no default login, so the first visitor to the page becomes the admin.

## HTTPS

Phone browsers only allow the barcode camera and the offline check over HTTPS.
Turn on HTTPS for the domain in Dokploy, set `ONSHELF_COOKIE_SECURE=1` in the
environment and redeploy. Leave it at `0` while the domain is on plain HTTP,
otherwise the browser drops the session cookie and you cannot stay logged in.

## More settings

Compose only passes on the variables listed in `docker-compose.yml`. To use
single sign-on, a Google Books key or another setting from the
[configuration reference](https://onshelf.cc/docs/reference/), add the variable
to `environment` there as well.

## Backups

Back up the `onshelf-data` volume, and keep `ONSHELF_MASTER_KEY_BASE64`
somewhere else. OnShelf uses that key to encrypt saved credentials such as
Audiobookshelf tokens and AI provider keys. With a different key it still starts,
but you have to enter those credentials again.

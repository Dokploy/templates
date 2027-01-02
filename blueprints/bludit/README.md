# Bludit

Runs [Bludit](https://www.bludit.com/) - a flat-file CMS and blog
engine: no database, all content is stored in JSON files. The
template deploys the official image (`bludit/docker:3.20.0`) with the
content directory on a persistent volume.

Tested on Dokploy: deployed live and verified - the installer wizard
loaded over HTTPS on its Dokploy domain, the installation completed
and the admin dashboard opened normally.

## First run

1. Open the domain - the installer (`/install.php`) starts
   automatically on first visit.
2. Pick the language and set the admin password in the wizard, then
   sign in at `/admin`.

## Secrets & data

The template generates no secrets - the admin password is the one
you choose in the installer. Posts, pages, users and uploads live in
the `bludit-content` volume and survive redeploys.

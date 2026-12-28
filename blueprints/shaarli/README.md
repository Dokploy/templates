# Shaarli

Runs [Shaarli](https://github.com/shaarli/Shaarli) - the personal,
minimalist, database-free bookmarking service. The template deploys
the official image (`shaarli/shaarli:v0.16.11`) with the data and
cache directories on persistent volumes.

Tested on Dokploy: deployed live and verified - the installer loaded
over HTTPS on its Dokploy domain, the installation completed and the
bookmarks home page opened with the default welcome links.

## First run

1. Open the domain - the "Install Shaarli" wizard starts on first
   visit.
2. Choose the admin username and password in the wizard and click
   Install, then sign in and start adding links.

## Secrets & data

The template generates no secrets - the admin account is the one
you create in the installer. Bookmarks live as files in the
`shaarli-data` volume (no database) and survive redeploys.

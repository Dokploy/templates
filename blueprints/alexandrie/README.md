# Alexandrie

Runs [Alexandrie](https://alexandrie-hub.fr) - a self-hosted, open-source
knowledge base with an extended Markdown editor (a Notion / Obsidian /
Confluence alternative). The template deploys the official images
(`ghcr.io/smaug6739/alexandrie-frontend:v8.14.4` and
`ghcr.io/smaug6739/alexandrie-backend:v8.14.4`) with MySQL 8 and a
RustFS S3-compatible storage sidecar, mirroring upstream's own compose.

Alexandrie needs **two domains**, and the template generates both: the
frontend on the main domain and the Go API backend on a second domain
(the frontend talks to the API at that address, as in upstream's layout).

Tested on Dokploy: deployed live and verified - all four services came
up, the frontend loaded over HTTPS on its Dokploy domain, the API
answered on its own domain, the first (owner) account was registered
through the sign-up page and the dashboard opened normally.

## First run

1. Open the frontend domain and register the first account - it becomes
   the owner account. (Sign-up can be disabled afterwards in Settings.)
2. Create a workspace and start writing.

## Secrets & data

The MySQL passwords, the backend JWT secret and the S3 secret key are
generated automatically at deploy time (see `template.toml`) - you never
type or store them yourself. Notes and metadata live in the `mysql_data`
MySQL volume; uploaded files live in the `rustfs_data` volume. Both
survive redeploys. SMTP variables are left empty in the compose file;
fill them in if you want password-reset and notification emails.

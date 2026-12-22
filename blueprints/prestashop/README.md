# PrestaShop

PrestaShop 9 e-commerce platform with MariaDB. The shop installs itself unattended on first start (`PS_INSTALL_AUTO=1`, takes a few minutes) for the deployed domain; database and admin passwords are generated per deployment. A small Caddy sidecar forwards `X-Forwarded-Proto: https` so the shop's SSL redirect does not loop behind Dokploy's proxy. `PS_DOMAIN` is baked in at install time — deploy with the final domain from the start.

## Authentication — generated admin password

Back-office login: `admin@example.com` with the generated `admin_password` from the stack environment. The installer renames the back-office folder to a random `admin…` name for security; the exact admin URL is printed in the container logs on first start (look for the renamed admin folder) — record it, it is not guessable. Change the admin email/password after first login.

## Caveats

- Upgrades are not a simple image-tag change; follow PrestaShop's upgrade procedure and back up the volumes and database first.
- The whole shop (code, modules, uploads) lives in the `prestashop-data` volume.

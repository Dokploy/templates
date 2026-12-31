# HumHub

HumHub 1.19 from the official `humhub/humhub` image (FrankenPHP/Caddy, cron and queue workers included) with MariaDB 11.8. `SERVER_NAME=:80` serves plain HTTP inside the stack so Dokploy's proxy terminates HTTPS; a small Caddy sidecar forwards `X-Forwarded-Proto: https` and rewrites absolute http redirect locations so the installer stays https; the database connection is preconfigured via environment variables.

## Authentication — web installer creates the admin

On first start the HumHub web installer runs: **the first visitor completes it and creates the administrator account**. Do that immediately after deploying, before sharing the URL. There is no default credential.

## Caveats

- No mail server is configured; set up SMTP inside HumHub for invitations and notifications.
- The `1.19` tag follows the 1.19 maintenance line; bump it deliberately for minor/major upgrades.

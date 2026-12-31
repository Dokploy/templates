# Krayin CRM

Krayin CRM (Laravel) with MySQL 8.4. An nginx proxy sidecar forwards the HTTPS scheme/host and rewrites the absolute `http://` URLs Laravel generates behind a TLS-terminating proxy (the image does not trust forwarded-proto headers), so the login form posts over HTTPS.

## Authentication — default credential, change it immediately

The upstream image seeds an administrator: `admin@example.com` / `admin123` at `/admin/login`. This is a public default credential — log in and change the password immediately after deploying, and do not leave a fresh instance unattended on a public domain.

A one-shot `krayin-init` sidecar runs migrations and seeders against MySQL on each deploy (the image does not install into an external database by itself), then the app starts. The Laravel `APP_KEY` and both database passwords are generated per deployment. `APP_DEBUG` is off. Note the official Docker image (2.2.0) lags upstream patch releases; check upstream before production use.

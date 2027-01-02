# Corteza

Corteza low-code platform (server + web apps in one image, amd64) with PostgreSQL 15. The database password and `AUTH_JWT_SECRET` are generated per deployment.

## Authentication — first signup becomes admin, claim immediately

There is no default account. The first account created through the sign-up form becomes the administrator; without SMTP, sign-ups auto-confirm. Open the site and claim it immediately after deploying, then consider closing sign-up in the admin settings — do not leave a fresh instance unattended on a public domain.

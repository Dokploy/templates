# Tinode

Tinode instant-messaging server (PostgreSQL build) with its bundled web app on port 6060. The database password, `AUTH_TOKEN_KEY` (token signing; replaces the image's published default) and `UID_ENCRYPTION_KEY` (set before first start, never change it afterwards) are generated per deployment. `SAMPLE_DATA` is empty, so no demo users and no stock root account are created. `API_KEY_SALT` stays at the image default on purpose: the stock web/mobile clients carry an API key derived from it.

## Authentication — OPEN self-registration

Anyone who can reach the site can register an account in the web app; there is no environment switch that closes registration and no default/admin account. Do not expose a fresh instance publicly unless open sign-up is intended. Promoting a user to root is a manual `init-db --make_root=<usr...>` exec inside the container (not deploy-only). Push notifications and calls need FCM/TURN configuration and are not set up here. Upstream still describes Tinode as beta-quality software.

# Mediary Scout

Use Docker Compose 2.30 or newer. The first deployment uses a `post_start` hook to set the instance password over loopback.

## Before deploying

1. In **Advanced**, enable **Isolated Deployments**. Check this setting after a Base64 import.
2. In **Domains**, route the root path to `mediary-scout` on port `3301`. Enable HTTPS with a valid certificate and redirect HTTP to HTTPS. Dokploy may create an HTTP domain even when the template requests HTTPS.
3. In **Environment**, check that `MEDIA_TRACK_PROXY_ORIGIN` matches the public URL exactly, for example `https://media.example.org`. Use a lowercase hostname without a port, path or trailing slash. Update both settings if the domain changes.

## First sign-in

Deploy and open the HTTPS URL. Sign in with `MEDIARY_INITIAL_PASSWORD` from **Environment**, then change the password in Settings. This is a single-user instance with full administrative access. Redeploying preserves the current password.

The local interface on port `3000` does not require a password. Keep it on loopback for initialization and health checks. Never route a domain to it or publish it on the host. The built-in tunnel is optional and does not need to be enabled for Dokploy.

## Updates and backups

Keep the generated environment values when updating. Reimporting the template generates new credentials that will not match an existing database. Back up both the PostgreSQL database and the `mediary-data` volume.

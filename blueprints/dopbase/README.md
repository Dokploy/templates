# Dopbase

Runs [Dopbase](https://github.com/dophq/dopbase) `0.2.6`, a self-hosted secrets
manager. The server and Admin UI share port 8840. The SQLite database and the
master key are in the `dopbase-data` volume, so protect and back up that volume.

## First start

1. Turn on HTTPS first if you have a domain. Add it in the service's domain
   settings on port `8840`, with HTTPS and a Let's Encrypt certificate. In
   **Environment**, change `DOPBASE_PUBLIC_URL` to `https://<your domain>`,
   then redeploy.
2. Open **Logs** and follow the setup link to create the root account.

The generated domain uses plain HTTP, which is fine for a first look. Don't
store real secrets until HTTPS is on. Keep `DOPBASE_PUBLIC_URL` the same as the
address in your browser: the setup and sign-in links use it, and you can't sign
in over plain HTTP once it starts with `https://`.

Dopbase's official image reports errors to the project's Sentry. Add
`DOPBASE_ERROR_REPORTING: "false"` to the service's environment to turn it off.

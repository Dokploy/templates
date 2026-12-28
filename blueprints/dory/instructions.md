Registration works without email verification by default. Restrict access and enable HTTPS in Dokploy before creating an account.

Set `DORY_URL` to the exact public origin, including the scheme and any nonstandard port, then redeploy. Keep this value in sync when changing the domain.

Back up both volumes and the generated environment variables. Keep `DS_SECRET_KEY` unchanged so Dory can read stored credentials after a restore.

You can connect a database and run SQL without an AI provider. See the [self-hosting guide](https://www.getdory.dev/docs/deploy/self-hosting) for optional AI and email settings.

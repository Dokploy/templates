## Before you deploy

Use Docker Compose with **Isolated Deployments** enabled. Start with 2 CPUs and 4 GiB of RAM for a small installation.

1. Under **Domains**, configure HTTPS for the `heym` service on port `4017`. Use a hostname you control and a valid certificate.
2. In **Environment**, set `FRONTEND_URL` to the exact public HTTPS origin, including any nonstandard port. Set `HEYM_ADMIN_EMAILS` to your own email address. Use one address for initial setup.
3. Keep the generated `POSTGRES_PASSWORD` and deploy. Wait for both services to become healthy.

## Create the first administrator

Open a terminal in the `heym` container and run the following command. Enter a new password at the hidden prompt.

```sh
cd /app/backend && .venv/bin/python -m app.bootstrap_admin "$HEYM_ADMIN_EMAILS"
```

Sign in at `FRONTEND_URL` with that email and password. The command only works while the user table is empty. Public registration stays disabled.

## Updates

The template uses `ghcr.io/heymrun/heym:latest`. Pulling the image and redeploying can install a new release. To stay on a specific version, replace `latest` with that release's image tag before deploying.

## Storage and sandbox tools

Back up PostgreSQL and the Heym data volume. Keep a separate secure backup of `/app/data/.heym-secrets`. Restoring encrypted credentials requires the original keys.

This template runs without a Docker socket. Features that require a sandbox, including Python tools, Code nodes, MCP stdio, custom Playwright code, Codex and OpenCode, are unavailable. See the [deployment guide](https://heym.run/docs/getting-started/running-and-deployment) for runtime options.

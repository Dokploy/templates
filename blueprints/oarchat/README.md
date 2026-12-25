# OarChat

Runs [OarChat](https://oarchat.com/) (`ghcr.io/oarchat/oarchat:v1.0.5`, multi-arch `linux/amd64` + `linux/arm64`) alongside PostgreSQL 16 with automatic domain routing on port `8091` and auto-generated `POSTGRES_PASSWORD` and `JWT_SECRET`.

## Create Your First Zero-Peek Ops Console Owner

Once the `oarchat` container passes `/readyz`, open a terminal on the `oarchat` container and create your initial workspace owner:

```bash
oarchat-server --create-admin \
  --email ops@example.com \
  --password "<strong-password>" \
  --name "Workspace Owner" \
  --role owner
```

Because `DB_MANAGED_CONFIG=true` is enabled, optional Resend email, Google OAuth, and Cloudflare R2 / S3 storage can be configured later inside the Zero-Peek Ops Console.

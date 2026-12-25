# Halo

Halo 2.28 (`halohub/halo:2.28`) with PostgreSQL 15.4. JVM heap is capped (`-Xmx768m`) and the external URL is set from the deployment domain, so generated links stay https behind Dokploy's proxy.

## Authentication — first visitor creates the admin

On first start Halo shows a setup screen: **the first visitor creates the administrator account**. Complete it immediately after deploying, before sharing the URL. There is no default credential.

## Caveats

- The external URL is baked into generated links; changing the domain later requires updating `--halo.external-url` and restarting.

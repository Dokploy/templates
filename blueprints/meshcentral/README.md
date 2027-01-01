# MeshCentral

MeshCentral remote-management server behind Dokploy's HTTPS proxy (TLS offload mode: Dokploy terminates TLS, MeshCentral serves plain HTTP internally on port 443 and is told the public hostname). A small Caddy proxy sidecar forwards the HTTPS scheme/host, which MeshCentral needs to avoid redirecting browsers to itself.

## Authentication — first account becomes admin, claim immediately

There is no default account. The first account created becomes the administrator; open the site and create it immediately after deploying. `ALLOW_NEW_ACCOUNTS=false` is set so self-registration is closed once the admin exists (the first account can still be created).

This is a high-privilege remote-management tool: enrolled agents can be controlled remotely. Keep the admin password strong, and note agent enrollment uses the public hostname baked in at deploy time — changing the domain later requires re-enrolling agents. Agent ports beyond HTTPS/WebSocket are not exposed by this template. The session key is regenerated on each container restart (`REGEN_SESSIONKEY=true`) instead of keeping the image's public default, so existing browser sessions are invalidated on restart.

# Squidex

Squidex headless CMS with MongoDB (event store + content store). `URLS__BASEURL` is set to the deployed HTTPS domain — login redirects depend on it matching the public URL exactly. HTTPS is terminated by Dokploy's proxy, so `URLS__ENFORCEHTTPS` stays off inside the container; a small Caddy sidecar forwards `X-Forwarded-Proto: https` so Squidex's OIDC login redirects stay on https instead of downgrading to http.

## Authentication — generated admin password, local login only

Admin login: `admin@example.com` with the generated `admin_password` from the stack environment (generated with upper/lowercase, digit and special character to meet Squidex complexity rules; it is re-applied on every start, so change it in the environment, not only in the UI). The bundled Google/GitHub/Microsoft OAuth client IDs are blanked, so only local email/password login is offered — configure your own OAuth apps if you want social login.

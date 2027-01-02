# Huginn

Runs [Huginn](https://github.com/huginn/huginn) `v2026.11.30` (official
all-in-one image with built-in MySQL, persisted in the `huginn-mysql`
volume) — web UI behind a small Caddy proxy (port 8080) that sets
`X-Forwarded-Proto: https`, so Rails' CSRF origin check matches the
browser's https Origin with `FORCE_SSL=true` (without it, login fails
with 422 "The change you wanted was rejected"). A busybox init service chowns the volume
to uid 1001, which the image requires. `ENABLE_SMOKESCREEN=true` blocks
agents from reaching private/loopback addresses.

## Authentication / first run

**Login: `admin` / the generated `admin_password`** (see the template
environment variables after deploy). Registration requires the generated
`invitation_code` (`REQUIRE_INVITATION_CODE=true`) — keep both secret and
change the admin password after first login. SMTP is not configured;
set the `SMTP_*` variables if you want email agents/digests.

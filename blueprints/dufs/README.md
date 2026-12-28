# Dufs

Runs [Dufs](https://github.com/sigoden/dufs) - a single-binary file
server written in Rust, with uploads, downloads, search, WebDAV and
access control. The template deploys the official image
(`sigoden/dufs:v0.47.0`).

The server is started with an auth rule in the `@/:rw` form (the
form Dufs accepts): the `admin` account has read/write access to
everything, and anonymous requests are rejected with 401.

Tested on Dokploy: deployed live and verified - anonymous requests
returned 401 and the file UI loaded over HTTPS on its Dokploy domain
after signing in as admin.

## First run

1. Open the domain and sign in:
   - Username: `admin`
   - Password: the generated `DUFS_ADMIN_PASSWORD` value (see the
     compose environment in Dokploy, generated at deploy time).
2. Upload and share files from the web UI, or mount the same URL as
   a WebDAV share.

## Secrets & data

The admin password is generated automatically at deploy time (see
`template.toml`) and passed to Dufs through its command line - it is
never hardcoded in the template. Files live in the `dufs-data`
volume and survive redeploys.

# mybibli

Runs [mybibli](https://github.com/guycorbaz/mybibli) `1.32.0`, a home library
catalog for books, comics, CDs and films, on port 8080 with MariaDB 10.11
in-stack. The image is published for `amd64` only.

## First run

Open the domain right after deploying. A setup wizard creates the admin
account, and until it is completed anyone who can reach the domain can do so.

## Before you expose it to the internet

Upstream builds mybibli for a home network. Logins are not rate-limited, there
is no second factor, and visitors can browse the catalog without signing in.
Prefer a VPN or restrict access to the domain.

When you enable HTTPS on the domain, also set `MYBIBLI_COOKIE_SECURE=true` in
the stack environment and redeploy. The template starts with `false` because
browsers drop secure cookies over plain HTTP, which makes logging in impossible.

## Backups

Backups made in Admin → Backups land in the `mybibli-backups` volume. They
contain password hashes, so keep copies private.

# Traggo

Runs [Traggo](https://traggo.net/) - a self-hosted, tag-based time
tracker with dashboards, list and calendar views. The template
deploys the official image (`traggo/server:0.8.3`) with SQLite
storage on a persistent volume.

Traggo has **no registration page**: the first user is created from
the `TRAGGO_DEFAULT_USER_NAME` / `TRAGGO_DEFAULT_USER_PASS`
environment variables at first start, so this template sets them -
without them you would be stuck at the login screen (or on the
upstream `admin` / `admin` fallback).

Tested on Dokploy: deployed live and verified - the login page
loaded over HTTPS on its Dokploy domain and the admin sign-in opened
the timesheet/calendar view normally.

## First run

1. Open the domain and sign in:
   - Username: `admin`
   - Password: the generated `TRAGGO_DEFAULT_USER_PASS` value (see
     the compose environment in Dokploy, generated at deploy time).
2. Create your tags and start tracking. Additional users are created
   from the Admin -> Users page.

## Secrets & data

The admin password is generated automatically at deploy time (see
`template.toml`). The SQLite database lives in the `traggo-data`
volume (`/data/traggo.db`) and survives redeploys.

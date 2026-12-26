# ZoneMinder

ZoneMinder is an open-source CCTV and video surveillance application supporting IP, USB, and analog cameras with a web console.

## First Run

On first visit, ZoneMinder displays its Privacy Notice. Accept or decline telemetry to proceed to the main ZoneMinder Console.

## Authentication

By default, ZoneMinder starts without authentication enabled (`OPT_USE_AUTH` is off). To enable authentication, open **Options → System → OPT_USE_AUTH** in the ZoneMinder web UI and change the default `admin` / `admin` account password under **Options → Users**.

If exposing ZoneMinder to the internet, enable authentication immediately or protect it behind a reverse proxy with auth.

## Persistence

Recordings, configuration, logs, and the MariaDB database are stored in the `zoneminder-data`, `zoneminder-config`, `zoneminder-logs`, and `db-data` named volumes.

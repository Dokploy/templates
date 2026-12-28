# Lychee

Runs [Lychee](https://github.com/LycheeOrg/Lychee) `v7.13.1` —
photo management/gallery — web UI on port 8000 (FrankenPHP; v7 moved
from port 80), with a queue worker from the same image
(`LYCHEE_MODE=worker`) and MariaDB 11.8 in-stack. `APP_KEY` and the
database password are generated; uploads/logs/tmp are named volumes.

## Authentication / first run

**First-visit setup**: the first visitor is asked to create the
administrator account. Open the domain and create it immediately after
deploy, before sharing the URL.

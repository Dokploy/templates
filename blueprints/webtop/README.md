# Webtop

Runs [Webtop](https://github.com/linuxserver/docker-webtop) - a
LinuxServer.io container with a full desktop environment accessible
from any modern web browser. This template uses the `ubuntu-xfce`
flavor (Ubuntu with the XFCE desktop). Upstream ships flavor tags
rather than semver releases, so `ubuntu-xfce` is upstream's own
rolling flavor tag.

Tested on Dokploy: deployed live and verified - the web desktop UI
answered on its Dokploy domain over HTTPS on port 3000.

## First run

1. Open the domain - the desktop loads directly in the browser
   (no password is set by this template).
2. Your home directory is the `/config` volume and survives
   redeploys; system-level packages installed with apt do not -
   update them with apt inside the desktop instead of upgrading the
   container.

## Configuration

The container runs as user/group 1000 (`PUID`/`PGID`) with
`TZ=Africa/Cairo`. To protect the desktop, set a `PASSWORD`
environment variable on the stack in Dokploy after the first trial.

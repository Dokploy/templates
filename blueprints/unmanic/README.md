# Unmanic

Unmanic library optimiser: configure libraries and plugins in the web UI; it transcodes/processes media files in `/library` (a named volume here — point a library at `/library`, or replace that volume with your media folder). Settings persist in `/config`, the transcode cache in `/tmp/unmanic`.

## Authentication — NO LOGIN AT ALL

Unmanic has no login and no default credential to change: anyone who can reach the site has full control, and plugins can run commands on your media files. Only expose it behind your own authenticated reverse proxy or on a private network — never leave it running unattended on a public domain.

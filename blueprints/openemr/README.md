# OpenEMR

OpenEMR electronic health record and practice-management system with MariaDB 11.8 and a small Caddy proxy sidecar that forwards the HTTPS scheme/host. First boot auto-installs (schema creation takes a few minutes — wait for the login page).

## Authentication — generated admin password

The administrator `admin` is created during auto-install with the generated `admin_password` from the stack environment; the database and MariaDB root passwords are also generated. There is no default credential (the upstream example `admin`/`pass` is not used). This is medical-record software: keep the image updated, use a real domain with HTTPS, and do not put real patient data on a trial instance.

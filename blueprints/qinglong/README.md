# Qinglong

Qinglong 2.25.0 (`whyour/qinglong:2.25.0`), a panel for running scheduled scripts. All state lives in the `/ql/data` volume.

## Authentication — first visitor creates the admin; RCE by design

On first start a setup wizard creates the administrator account: **complete it immediately, before sharing the URL**. There is no default credential.

**Warning: Qinglong is remote code execution by design.** Anyone who can log in can run arbitrary scripts/shell commands inside the container on a schedule. Treat the admin password like a server login, keep the instance private where possible, and never expose it with a weak password.

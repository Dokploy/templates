# Errbit

Runs [Errbit](https://github.com/errbit/errbit) `0.11.7` — the
open-source, Airbrake-compatible error catcher — web UI on port 80
(Thruster in front of Puma), with MongoDB 7 in-stack. A one-shot
`errbit-init` sidecar runs `rails errbit:bootstrap` (indexes + admin
seed) so the template is deploy-and-done with no shell access.

## Authentication / first run

Log in as **`admin@example.com`** (username `errbit`) with the generated
`admin_password` value in the stack environment. Note the init sidecar
re-seeds that admin on redeploy, resetting its password to the
environment value. SMTP is not configured, so error notification emails
will not be sent until you add mail settings.

# Zoraxy

Runs [Zoraxy](https://github.com/tobychui/zoraxy) - a general
purpose HTTP reverse proxy and forwarding tool with a web management
interface. The template deploys the image the project itself points
to (`zoraxydocker/zoraxy:v3.3.5`) and wires only the management UI
(port 8000) to the domain.

Tested on Dokploy: deployed live and verified - the account setup
page loaded over HTTPS on its Dokploy domain, the admin account was
created and the Zoraxy status dashboard reported Online.

## First run

1. Open the domain - the first visit shows the Account Setup page.
2. Create the administrator username and password, then sign in and
   start adding proxy rules.

Note: this template exposes the management interface only. Zoraxy's
proxy listeners (ports 80/443 on the host) are not published -
Dokploy already terminates public traffic, so use Zoraxy here to
learn and manage its configuration, or run it standalone where it
can own the edge ports.

## Secrets & data

The template generates no secrets - the admin account is created by
you on first visit. Configuration lives in the `zoraxy-config`
volume and survives redeploys.

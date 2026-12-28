# Statusnook

Runs [Statusnook](https://statusnook.com) - an open-source status page
and endpoint monitoring tool. Deploy a status page for your services
and start monitoring endpoints in minutes.

A note on the image: upstream publishes the Docker image under the
`latest` tag only, so the template pins it **by digest**
(`goksan/statusnook:latest@sha256:9b2c87...`) to the exact build that
was trialled - that build is the v0.3.0 release (the image was pushed
the same hour as the v0.3.0 GitHub release).

Tested on Dokploy: deployed live and verified - the status page loaded
over HTTPS on the Dokploy domain, the first-run setup wizard was
completed (domain + admin account), and a first monitor was created in
the UI.

## First run

Statusnook has no environment-based configuration. On first visit it
opens a setup wizard:

1. Enter your Dokploy domain when the wizard asks for the Domain.
2. Create the admin user in the wizard.
3. Add monitors and services from the admin area.

## Data

All state (monitors, alerts, history, the admin account) lives in the
`statusnook-data` volume and survives redeploys.

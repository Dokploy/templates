# GoCD

GoCD is a continuous delivery server for automating build-test-release pipelines. This template runs the official `gocd/gocd-server` image on HTTP port 8153.

## First Run

On first boot with an empty `/godata` volume, GoCD opens a "Add a New Pipeline" setup wizard at the domain root. Create your first pipeline there (material repository, pipeline/stage/job names, and a task); afterwards the dashboard is available at `/go/pipelines`. To execute pipeline jobs, register a GoCD agent (for example `gocd/gocd-agent`) pointed at this server; the server image alone runs the dashboard and API.

All configuration (including `/godata/config/cruise-config.xml`), pipeline history database, artifacts, plugins, and logs are stored in the `gocd-data` named volume at `/godata`; SSH keys and home-directory data are stored in `gocd-home` at `/home/go`.

## Auth

GoCD has no login or authentication enabled by default; the dashboard and API are open to anyone who can reach the domain (live sessions are shown as `anonymous`). Enable authentication and authorization in GoCD's admin settings (local users, LDAP, or OAuth plugins) before exposing the instance publicly. See the [GoCD authentication docs](https://docs.gocd.org/current/configuration/dev_enable_authentication.html).

## Credentials

None by default. Create admin credentials inside GoCD after enabling authentication.

## Excluded services

- `trivy`: upstream CI compose helper that scans container images with Aqua Trivy; excluded because it is not part of the GoCD server. Feature loss: no container image vulnerability scanning from this stack.

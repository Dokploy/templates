# Rill

Runs [Rill](https://github.com/rilldata/rill) `v0.93.7` (Rill Developer) —
operational BI on DuckDB — web UI on port 9009. The project (SQL models,
YAML metrics/dashboards, DuckDB data) persists in the `rill-project`
volume and starts empty; build models from the UI or replace the volume
contents with an existing Rill project.

## Authentication

Rill Developer is a single-user local tool with no login of its own, so the
template puts a small Caddy proxy with HTTP basic auth in front of it. The
username and password are `rill_username` / `rill_password` in the
template's environment. Sharing, SSO and scheduled deploys are Rill Cloud
features.

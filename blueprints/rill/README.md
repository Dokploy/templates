# Rill

Runs [Rill](https://github.com/rilldata/rill) `v0.93.7` (Rill Developer) —
operational BI on DuckDB — web UI on port 9009. The project (SQL models,
YAML metrics/dashboards, DuckDB data) persists in the `rill-project`
volume and starts empty; build models from the UI or replace the volume
contents with an existing Rill project.

## Authentication

**No login.** Rill Developer is a single-user local tool; anyone who can
reach the domain can view and edit the project. Only expose it behind
your own authentication / private network. Sharing, auth and scheduled
deploys are Rill Cloud features.

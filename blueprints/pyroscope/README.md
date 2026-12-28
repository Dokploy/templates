# Pyroscope

Runs [Grafana Pyroscope](https://github.com/grafana/pyroscope) `1.18.1` — a
continuous profiling platform. Point a Pyroscope client SDK (or Grafana Alloy)
at port 4040 to push profiles, then explore flame graphs in the web UI on the
same port, or add Pyroscope as a data source in Grafana.

## No login — read before deploying

**Pyroscope has no built-in authentication** in this single-container setup
(tenant/auth is normally handled by a fronting proxy or Grafana Cloud).
Anyone who can reach the domain can query and push profiles. Keep it on a
private network or behind an authenticating reverse proxy.

## Data

Profiles are stored on the local filesystem in the `pyroscope-data` volume
mounted at `/data` and survive redeploys. For larger installs, switch the
storage backend to S3/GCS/Azure per the upstream documentation.

# Jaeger

Runs [Jaeger](https://github.com/jaegertracing/jaeger) `2.23.0` in all-in-one
mode (collector + query + web UI in one container, built on the OpenTelemetry
Collector). Open the domain to search and visualise traces on port 16686.
Send traces with OTLP to ports 4317 (gRPC) / 4318 (HTTP) inside your network.

## No login — read before deploying

**Jaeger has no built-in authentication.** Anyone who can reach the domain
can see all traces. Do not expose it on the public internet without an
authenticating reverse proxy, VPN or equivalent access control in front.

## Data

The default all-in-one configuration stores traces **in memory**; they are
lost when the container restarts. This template is for evaluation and small
setups. For durable storage, configure a Jaeger storage backend (e.g.
Elasticsearch/OpenSearch or Badger) per the upstream documentation.

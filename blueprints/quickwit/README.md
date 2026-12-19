# Quickwit

Runs [Quickwit](https://github.com/quickwit-oss/quickwit) `0.9.3` as a
single node (all services in one container). The web UI and REST API are
on port 7280; the gRPC / OpenTelemetry endpoint is on 7281 inside your
network. Data persists in the `quickwit-data` volume (`/quickwit/qwdata`).

## No login — read before deploying

**Quickwit has no built-in authentication.** Anyone who can reach the
domain can read all indexed logs and delete indexes. Do not expose it on
the public internet without an authenticating reverse proxy, VPN or
equivalent access control in front.

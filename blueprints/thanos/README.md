# Thanos

Runs the [Thanos](https://github.com/thanos-io/thanos) `v0.42.5` Query
(Querier) component: Prometheus-compatible PromQL API and web UI on port
10902, StoreAPI gRPC on 10901 (in-stack only). The Querier is stateless.

## No login, no data until wired — read before deploying

Thanos components have no authentication of their own: anyone who can
reach the domain can query it. Keep the domain private (VPN /
authenticating proxy). To see metrics, point the Querier at StoreAPI
endpoints (Thanos Sidecar / Store Gateway / Receiver) by adding
`--endpoint=<host>:10901` arguments to the command in the stack and
redeploying; a fresh deploy shows an empty UI with no stores connected.

![Redix](./banner.svg)

# Redix

Deploy a standalone Redix server with four shards. Compose rebuilds from the current Redix `main` branch on deployment using the upstream Dockerfile. This can include unreleased changes. Restarting a container alone does not fetch updates.

Connect a Redis client on the same Docker network to `redix:6380` using the generated `REDIX_PASSWORD` from the Dokploy environment. The service publishes no host port or HTTP route. Keep access to the deployment environment and container configuration restricted.

Run `redis-cli -p 6380 PING` inside the container to check the connection. The CLI reads the password from `REDISCLI_AUTH` and should return `PONG`.

The `redix-data` volume stores the journal at `/data/data.rrj`. Retain the volume across redeployments and back it up before upgrades.

[Configuration](https://github.com/redixhq/redix/blob/main/docs/start/02-configuration.md) · [License](https://github.com/redixhq/redix/blob/main/LICENSE)

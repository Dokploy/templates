# BTCPay Server

Self-hosted, open-source Bitcoin payment processor with a bundled Bitcoin Core node, NBXplorer blockchain indexer, and PostgreSQL database.

## First run and authentication

- There is no default administrator password. On the first visit, BTCPay Server redirects to the registration page (`/register`) where the first visitor creates the Server Administrator account.
- Complete registration immediately after deployment so an unauthorized visitor cannot claim the administrator account.
- After the first administrator account is created, additional public accounts cannot self-register unless an administrator turns on public accounts in **Server Settings → Policies**.
- PostgreSQL authentication is configured automatically with a generated `POSTGRES_PASSWORD` stored in Dokploy's **Environment** tab.

## Bitcoin network configuration

- `NBITCOIN_NETWORK` defaults to `regtest` (matching the official `btcpayserver-docker` compose fragments) so the stack starts immediately without downloading the Bitcoin blockchain.
- To connect to a live or public test network, set `NBITCOIN_NETWORK` to `mainnet`, `testnet`, or `signet` in Dokploy's **Environment** tab and redeploy.
- Running `mainnet` requires substantial disk space and initial blockchain synchronization time before Bitcoin payments can be verified.

## Changing the domain

BTCPay Server derives its public URL from the reverse-proxy `Host` and `X-Forwarded-Proto` headers, and serves under `BTCPAY_ROOTPATH` (default `/`). To move the deployment to a custom domain:

1. Update the domain in Dokploy's **Domains** tab (for example `https://btcpay.example.com`) and enable HTTPS.
2. Keep `BTCPAY_ROOTPATH=/` (or update it if hosting under a subpath) and redeploy if changed.

Untested on a real domain.

## Excluded services

- **Nginx reverse proxy (`btcpayserver-nginx`)**: excluded because Dokploy's Traefik reverse proxy handles HTTP/HTTPS routing and TLS certificates.
- **Tor (`btcpayserver/tor`)**: optional privacy service in `btcpayserver-docker`; excluded, so `.onion` hidden services and Tor-routed node connections are not enabled by default.
- **Lightning Network (`lnd`, `clightning`)**: optional add-on services in `btcpayserver-docker`; excluded, so only on-chain Bitcoin payments are configured out of the box.
- **Altcoin daemons (`litecoin`, `elements`, etc.)**: optional add-on services; excluded, so only Bitcoin (`btc`) is enabled by default.

## Connecting to host services

The `btcpayserver` service maps `host.docker.internal` to the Docker host gateway. To connect BTCPay Server to a service running on the Docker host (such as a host Lightning node or external service), enter `host.docker.internal:<port>` as the service address in the application UI or environment configuration, and ensure the host service is listening on an interface reachable from containers (for example `0.0.0.0` or the Docker bridge, not only `127.0.0.1`).

## Data persistence

All stateful data is stored in named Docker volumes:

- `btcpay_datadir` (`/datadir`) and `btcpay_pluginsdir` (`/root/.btcpayserver/Plugins`) for BTCPay Server configuration and plugins
- `nbxplorer_datadir` (`/datadir`) for NBXplorer index state and RPC cookie sharing
- `bitcoin_datadir` (`/data`) and `bitcoin_wallet_datadir` (`/walletdata`) for Bitcoin Core blockchain and wallet data
- `postgres_datadir` (`/var/lib/postgresql`) for PostgreSQL databases

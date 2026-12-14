# Termix

Runs [Termix](https://termix.site/) — a self-hosted, plugin-based server
management platform: SSH terminal, tunnels, file management, credentials
vault and host monitoring for all your servers, from one web dashboard.
The template deploys the official `ghcr.io/termix-ssh/termix` image and
exposes the dashboard on your Dokploy domain (the app listens on port
8080 internally).

Tested on Dokploy: deployed live and verified — the registration screen
loaded over HTTPS, the first account was created, and the dashboard
loaded showing a healthy database and host overview.

## First run

1. Open your domain and fill in the **Create Account** form — the first
   account you register becomes the administrator.
2. Add your first server under **Hosts → Add Host**, and store its SSH
   key or password under **Credentials**.
3. Open a terminal, tunnel or file manager session straight from the
   host's card.

## Secrets & data

The template needs no generated secrets: Termix keeps its users, hosts,
credentials and settings in its own database inside the `termix-data`
volume, which survives redeploys.

## Security note

Termix stores SSH credentials and can open shells on your servers.
Create the admin account immediately after the first deploy (registration
stays open until then), use a strong password, and consider restricting
the domain to your own network or VPN.

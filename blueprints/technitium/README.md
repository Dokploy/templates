# Technitium DNS Server

Runs [Technitium DNS Server](https://github.com/TechnitiumSoftware/DnsServer) -
a self-hosted authoritative and recursive DNS server. The template
deploys the official image (`technitium/dns-server:15.6.2`) and wires
the web console (port 5380) to the domain.

Tested on Dokploy: deployed live and verified - the web console
loaded over HTTPS on its Dokploy domain, the admin password was
changed through the console, and the dashboard and the DNS App Store
pages opened normally.

## First run

1. Open the domain and sign in with the default credentials
   `admin` / `admin`.
2. Change the admin password immediately (top-right user menu), then
   configure your zones, forwarders and blocking lists.

Note: this template exposes the web console only. The DNS service
ports (53 UDP/TCP and the encrypted DNS ports) are not published -
Dokploy domains route HTTP only. To serve DNS for a network, run the
server where port 53 can be bound directly on the host.

## Secrets & data

The template generates no secrets - the console account is created by
the image with the documented default above. All configuration lives
in the `technitium-config` volume and survives redeploys.

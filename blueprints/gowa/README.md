# Gowa

Runs [Gowa](https://github.com/aldinokemal/go-whatsapp-web-multidevice) (Go
WhatsApp Web Multi-Device) — it pairs WhatsApp accounts to a web dashboard
and a REST API, so you can send and receive messages, manage groups and
chats, and schedule sends programmatically. The template deploys the
official `aldinokemal2104/go-whatsapp-web-multidevice` image and exposes
the dashboard on your Dokploy domain (the app listens on port 3000
internally).

Tested on Dokploy: deployed live and verified — the dashboard loaded over
HTTPS, HTTP Basic Auth gated the UI, and creating a device slot reached the
pairing screen.

## First run

1. Open your domain and sign in with username `admin` and the generated
   password — you can read it in this deployment's environment in Dokploy
   (`BASIC_AUTH_PASSWORD`).
2. Click **Add device**, then **Pair** on the device card and scan the QR
   code (or use the pairing code) with WhatsApp on your phone under
   **Linked devices**.
3. Once paired, the account stays connected; chats, groups and scheduled
   messages are available in the dashboard and through the REST API.

## Secrets & data

The Basic Auth password is generated automatically at deploy time (see
`template.toml`) — you never type or store it yourself. Paired-device
sessions live in the `storages` volume and static files in `statics`; both
survive redeploys, so you do not need to re-pair after a restart.

## Security note

A paired Gowa instance can send messages as the linked WhatsApp account.
Keep the Basic Auth password safe, and consider restricting the domain to
your own network or VPN.

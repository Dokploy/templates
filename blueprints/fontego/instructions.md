# Fontego setup

Fontego is one container (`ghcr.io/fontego-ai/fontego-server`) with its data in one volume, `/data`: every workspace
(a Git repository each) and an SQLite database with the accounts and logs. The web app, the API, and the MCP endpoint
(`/mcp`) are all on the domain this template creates, port `8740` inside.

## Before deploying

1. In the **Environment** tab, write your email in `FONTEGO_INIT_ADMIN`. That person becomes the server admin.
2. Optionally, name a first workspace: `FONTEGO_INIT_WORKSPACE=notes` and `FONTEGO_INIT_WORKSPACE_TEMPLATE=demo` (a
   sample workspace), or leave them empty and create workspaces later in the web app.
3. Optionally, set the `FONTEGO_SMTP_*` variables for mail (invitations, new passwords). You can also set mail later in
   the web app: **Admin › Settings › Mail**.

## First start

Deploy, then open the **Logs** tab: the server writes a link like `http://<your-domain>/#/link/…` to choose the
admin's password. Open the link in the container's log to choose the admin's password. It works once, for an hour;
restart the service (**Stop**, then **Start**) for a new one: the last link in the log is the one that works. Once the
password is chosen, the server does nothing more at start.

Deployed without `FONTEGO_INIT_ADMIN`, Fontego starts empty and its sign-in page says how to name the admin: set the
variable and deploy again.

Then, on each person's computer, install the CLI (`npm i -g fontego`, or
`curl -fsSL https://fontego.ai/install.sh | sh`) and sign in with `fontego login http://<your-domain>`.

## HTTPS and your own domain

`FONTEGO_PUBLIC_URL` must be the address people open in their browser, without a path: it goes in every link the
server sends and in the CLI's sign-in. When you enable HTTPS on the domain, or move it to your own domain, change
`FONTEGO_PUBLIC_URL` to match (for example `https://fontego.example.org`) and deploy again. claude.ai and Claude
Desktop can only connect to a public HTTPS address.

## Updating

Change the image tag in the compose file to a newer version and deploy. Back up the volume first: a newer server may
move the database forward, and an older one won't open it after that. What each version brings is in the
[releases](https://github.com/fontego-ai/fontego-app/releases).

Docs: [Install](https://docs.fontego.ai/self-hosting/install/) ·
[Production](https://docs.fontego.ai/self-hosting/production/)

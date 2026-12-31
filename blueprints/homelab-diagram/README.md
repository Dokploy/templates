# Homelab Diagram

[Homelab Diagram](https://github.com/Goblinmine/homelab-diagram) is a browser editor for homelab network diagrams that knows what a switch port, a VLAN and a Proxmox container are. Drag switches, routers, servers and VMs from the palette, connect real ports, set networks and VLANs, document Wi-Fi clients, WireGuard/Tailscale links, UPS power and backup jobs, and use the Inventory view to list every device and app with its IP, network and location. Exports can redact your real domain and Wi-Fi names before you share them.

This template deploys upstream's official `ghcr.io/goblinmine/homelab-diagram:0.6.1` image (linux/amd64 and linux/arm64). It is a single stateless service: no database, no volume.

## ⚠️ No login — read before deploying

There are **no accounts and no login**. Anyone who can reach the domain can open the editor.

That is safer here than it sounds, because the server stores nothing: it only hands out the editor, and every visitor's diagrams are autosaved in **their own browser** and in the `.homelab.json` files they save. A visitor cannot see your diagrams, and there is no shared data to read or delete. Still, treat the domain as a public tool: anyone can use your instance to draw their own diagrams, and the one server-side feature (MCP, below) is protected only by its token.

If you want the editor private, put it behind your own access control (for example a VPN, Tailscale/NetBird, or basic auth at the reverse proxy) — the app itself has no setting for it.

## Your diagrams and backups

- Autosave is per browser **and per address**: before switching from the generated domain to a custom domain (or from HTTP to HTTPS), save your diagram as a `.homelab.json` file and open it at the new address.
- Back up those files, not the container — redeploying or deleting the stack loses nothing on the server, because nothing is stored there.
- The editor needs a recent browser (Chrome/Edge 137, Firefox 131, Safari 18.4 or newer).
- Over plain HTTP the browser blocks clipboard reads and save dialogs; enabling HTTPS on the domain in Dokploy restores them. Nothing in the container needs reconfiguring for HTTPS at the root of a domain.

## AI assistant (MCP)

The template enables the MCP endpoint so an AI assistant (for example Claude Code) can build the diagram in your open editor tab. Upstream keeps MCP off on hosted/Docker installs unless a token of at least 16 characters is set, so the template generates one at deploy time:

- Find it in the `HOMELAB_MCP_TOKEN` environment variable in Dokploy.
- Connect with: `claude mcp add --transport http homelab-diagram https://<your-domain>/mcp --header "Authorization: Bearer <your token>"`
- Each browser enters the token once under **Connect an assistant**, and the tab asks **Allow an AI assistant?** before anything is read or changed. Reloading or closing the tab ends the session.
- The token is shared by everyone who has it — keep it private, and only share the instance with people you trust.
- To turn MCP off, remove `HOMELAB_MCP_TOKEN` from the environment and redeploy.

The script export API (`HOMELAB_EXPORT_API`) is left **off**: it has no login, so anyone reaching the domain could make the server render pictures. Only enable it on a private network.

## Updating

The image is pinned to `0.6.1`, the version this template was tested with. To update, change the image tag in the compose file to a newer release and redeploy; your diagrams are in your browser and files, so nothing migrates.

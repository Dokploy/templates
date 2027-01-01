# TubeHaus

[TubeHaus](https://github.com/biolend83/tubehaus) is a private, self-hosted YouTube client: no Google account, no ads, no tracking, with SponsorBlock and DeArrow built in. Subscriptions, playlists, watch history and saved videos live on your server and sync across the browsers and native apps that connect to it. TubeHaus is independent open-source software and is not affiliated with YouTube or Google.

This template deploys upstream's official home-server topology (`deploy/docker-compose.home.yml`): the `ghcr.io/biolend83/tubehaus-web:3.1.1` image serves the web app on port 8080 and routes to the `ghcr.io/biolend83/tubehaus:3.1.1` server image (both linux/amd64 and linux/arm64). Accounts, settings and the library persist in the `tubehaus-data` volume.

## ⚠️ First run: setup code, and open registration in family mode

A new server asks how it will be used — just you, a family with accounts, anyone (public), or no sign-in — before anything else. That first setup needs the **setup code printed in the `tubehaus` service logs on first start** (in Dokploy: open the stack, then the `tubehaus` service's logs). The code exists so a stranger who finds the address first cannot claim the server, but you should still complete the setup yourself **immediately after deploying** and keep the code private until you have.

> **Registration warning:** in **family mode, registration stays open until the household's accounts exist — up to 6 accounts**. Anyone who can reach the domain can create an account until that limit is reached. As soon as your people have their accounts, close sign-ups or switch to invite-only in **Settings → Server settings**. The same page controls guests, the server name, quality and load limits, and single sign-on. For a server only you use, pick the single-account mode instead; do not pick "no sign-in" for an address reachable from the internet, because everyone who opens it then shares one library with no login at all.

There is no generated password to look up: the account name and password are the ones you choose in the first-run setup, and the setup code from the logs is the only credential the template relies on.

## ⚠️ No WARP: YouTube sees this server's address

Upstream's main compose routes YouTube traffic through Cloudflare WARP, which needs the `NET_ADMIN` capability and a PO-token sidecar. This template deliberately uses upstream's home variant instead — `HT_WARP=0`, **no extra capabilities, no sidecar, no bind mounts** — the same shape upstream ships for app stores.

The trade-off: **YouTube requests go out directly from this server's IP address, and YouTube may block or rate-limit requests from datacenter addresses.** On a home connection this is normally fine; on a VPS, search, playback or live streams can start failing if the address gets flagged. If that happens, set `HT_PROXY` in the environment to a proxy of your own (`host:port`) and redeploy, so YouTube traffic leaves through that proxy instead. There is no WARP switch to flip in this template; enabling WARP means moving to upstream's main compose file with its capability and sidecar.

## HTTPS and the public URL

Dokploy's generated domain is HTTP, so the template sets `HT_PUBLIC_URL` to `http://<your-domain>`. Once you enable HTTPS on the domain in Dokploy, switch `HT_PUBLIC_URL` to `https://<your-domain>` and redeploy, so links TubeHaus generates match the address browsers actually use.

Behind Dokploy's proxy, visitors can appear to TubeHaus as coming from the proxy, so they share sign-in and rate limits. `TUBEHAUS_TRUSTED_PROXIES` (empty by default, trusting nobody) accepts the reverse-proxy ranges whose `X-Forwarded-For` should be trusted — only set it when nothing untrusted can reach the web service from those ranges, or a visitor could choose their own apparent address.

## Data, backups and resources

- Everything that matters — accounts, settings, library, kept videos — is in the `tubehaus-data` volume (`/data` in the server container). Back up that volume; the web service is stateless.
- Videos kept on the server can use serious disk (upstream's default room for them is 50 GB, adjustable in Settings → Server settings). Watch the volume's growth.
- Give the stack memory headroom: minting YouTube's token at startup can spike well above the server's steady-state usage.

## Updating

Both images are pinned to `3.1.1`, the version this template was tested with. To update, change both image tags (`tubehaus-web` and `tubehaus`) to the same newer release and redeploy; your data stays in the volume.

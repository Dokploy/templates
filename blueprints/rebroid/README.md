# Rebroid

Deploys [Rebroid](https://github.com/maeek/rebroid) — a self-hosted web dashboard for running Android in Docker: create a virtual device, upload an APK, open its live screen in the browser, and automate taps/typing with workflows. This template pins the official `ghcr.io/maeek/rebroid/*:v0.4.1` release images (linux/amd64).

The product surface is the **web console**. Dokploy Traefik terminates TLS and routes the assigned domain to `web:3101`, with extra same-origin path routes for live display and terminal WebSockets (replacing the upstream `edge` nginx service, which only speaks HTTPS and cannot be used as a Traefik HTTP backend).

> [!WARNING]
> **Host Kernel Modules (Handled Automatically — No SSH Needed)**
>
> Rebroid starts [Redroid](https://github.com/remote-android/redroid-doc) Android containers on the host Linux kernel, so two Android kernel modules must be loaded on the host before Android can boot:
>
> - **`binder_linux`** (with `binderfs` and the `binder,hwbinder,vndbinder` devices) — **required on every kernel version**. Binder is Android's IPC mechanism; without it, Android's `/init` dies within seconds.
> - **`ashmem_linux`** — only exists on **kernels older than 5.18**. It was removed in Linux 5.18 and replaced by `memfd`, so on newer kernels it is neither present nor needed.
>
> On Ubuntu/Debian these modules normally ship in the **`linux-modules-extra`** package for the running kernel — they are installed on the host but simply not loaded. That is the common case, and this template handles it for you (see the next section).
>
> **Fallback — stripped host images:** the loader described below can only load modules that are *already present* in the host's installed module tree; no container can create a kernel module that does not exist on the host. Some stripped cloud images do not ship the module at all. If that is your host, deployment stops at the `module-loader` service and its logs show:
>
> ```
> modprobe: FATAL: Module binder_linux not found in directory /lib/modules/<your-kernel-version>
> ```
>
> The one-time host fix is a single command (run once by whoever administers the host), then redeploy:
>
> ```bash
> sudo apt-get update && sudo apt-get install -y linux-modules-extra-$(uname -r)
> ```
>
> After that one-time install, the template needs no further host steps — the loader does the loading on every deploy.
>
> For other Linux distributions, custom kernels, or building the modules with `redroid-modules` (DKMS), see the [official Redroid deploy guide](https://github.com/remote-android/redroid-doc/blob/master/deploy/README.md) and [Rebroid host checks](https://github.com/maeek/rebroid/blob/main/docs/deployment.md#redroid-host-checks).

## How the Zero-SSH Module Loader Works

Most Redroid/Rebroid guides tell you to SSH into the Docker host and run `modprobe` by hand before deploying. **This template does not.** It adds a tiny one-shot init service, `module-loader`, so deployment is fully self-contained:

1. On deploy, `module-loader` (a minimal `alpine` container with `kmod`) starts first. The host's own kernel module tree is mounted into it **read-only** (`/lib/modules` and `/usr/lib/modules`), so `modprobe` sees exactly the modules installed for the host's running kernel.
2. It runs `modprobe binder_linux devices="binder,hwbinder,vndbinder"`, then `modprobe ashmem_linux`. A missing `ashmem_linux` is tolerated (expected on kernels 5.18+). If `binder_linux` was already loaded, that is fine too — the loader is idempotent and safe to re-run on every redeploy.
3. It verifies `binder_linux` appears in `/proc/modules` and exits `0`.
4. Only then does the `orchestrator` start (`depends_on` with `service_completed_successfully`). If the host cannot provide the module, deployment **fails cleanly at the loader** with the `FATAL` log line above, instead of leaving Android crash-looping forever.

**Why `privileged: true`?** Loading a kernel module means asking the *host* kernel to load code into itself, which requires full privilege — there is no narrower Docker capability that covers `modprobe` from a container whose module tree belongs to the host. Android devices that Rebroid starts later also run privileged: Android needs direct access to the binder devices and other kernel features that a restricted container cannot use. This is inherent to how Redroid works. Only deploy this template on hosts and networks you trust. Treat a Rebroid administrator account like root on that machine.

The loader runs once per deploy and exits (`restart: "no"`); it is not a long-running service and consumes no resources afterwards.

> [!CAUTION]
> **Security Warning**
>
> Rebroid mounts the Docker engine socket into the orchestrator and starts privileged Android containers. Anyone who can sign in as a Rebroid administrator effectively has root on the host. Change the initial admin password on first login, keep the console behind Dokploy HTTPS, and consider enabling MFA in the Rebroid UI. Do not expose this stack on an untrusted network without authentication.

## Accessing the Dashboard

1. Deploy the template and wait until `web` (and the other services) are healthy.
2. Open the Dokploy domain assigned to this compose service (HTTPS via Traefik → `web:3101`).
3. Sign in as **`admin`** with the generated **`INITIAL_ADMIN_PASSWORD`** (shown in the Dokploy template variables / environment for this deployment).
4. Change the password when prompted (or choose Skip), then go to **Devices → Add device → Create virtual device**, wait for Android to boot, and choose **Open live screen**.

Default username is always `admin`. The password is the value of `INITIAL_ADMIN_PASSWORD` (generated by Dokploy when you import the template). Internal service secrets (`NEXTAUTH_SECRET`, MFA keys, orchestrator shared secrets) are generated automatically into the named volumes on first start — you do not set them.

## Configuration

| Variable | Default | Description |
| --- | --- | --- |
| Domain → `web` | (Dokploy) | HTTPS console on container port `3101` |
| `INITIAL_ADMIN_PASSWORD` | generated | Password for the `admin` user on first database create |
| `REBROID_TLS_HOSTS` | your Dokploy domain | Host names covered by Rebroid's generated certificate material (kept for volume compatibility) |
| `DISPLAY_WEBRTC_UDP_PORT` | `40000` | Host UDP port for virtual-device WebRTC video |
| `EXTERNAL_DISPLAY_WEBRTC_UDP_PORT` | `40002` | Host UDP port for external-device WebRTC video |
| `DISPLAY_WEBRTC_ICE_HOST` | empty | Public IP/hostname browsers should use for WebRTC ICE; set when clients are not on the same LAN as the host |
| `EXTERNAL_ADB_DEVICE_INTERFACE` | empty | Network interface (as seen inside the external-adb broker) that faces a phone/VM LAN |

### Persistence

Named volumes keep state across redeploys:

- `web-data` — console database, session secrets, generated certificates
- `orchestrator-data` / `orchestrator-uploads` / `orchestrator-keys` — devices, APKs, workflow secrets
- `shared-secrets` — internal service auth material
- `external-adb-keys` — ADB keys for enrolled phones/VMs
- `firewall-agent-run` — firewall-agent runtime socket

### WebRTC UDP ports

Live video works over the HTTPS domain via WebSocket fallback. For smoother WebRTC, allow UDP `DISPLAY_WEBRTC_UDP_PORT` (and `EXTERNAL_DISPLAY_WEBRTC_UDP_PORT` if you use external devices) through the host firewall, and set `DISPLAY_WEBRTC_ICE_HOST` to an address browsers can reach.

## Host Requirements

- Native Linux **x86-64** with **rootful** Docker Engine (not Docker Desktop, not rootless, not macOS/Windows hosts).
- Kernel binder support (see module-loader warning above).
- Enough disk/RAM for Android images (Google Play image builds need roughly 10 GB free and 3–4 GB RAM available to Docker).
- A host firewall Rebroid can manage (`DOCKER-USER` / iptables, nftables, or Podman Netavark).

## Known Limitations

- **amd64 only** — upstream release images are `linux/amd64`.
- **Pre-release software** — Rebroid can require a clean database on some updates; back up volumes before upgrading image tags.
- **No upstream `edge` container** — Dokploy Traefik replaces it for the HTTP console and virtual-device display paths. The upstream nginx path rewrite for `/external-display/...` (external phone live view) is not reproduced; external device enrollment still works via the broker, but browser streaming for those devices may need WebRTC UDP / further Traefik rules.
- **Upstream networks kept** — the template keeps upstream's `platform` network (fixed name `rebroid-platform`, which the orchestrator looks up when attaching the display sidecar to device networks) and the separate `external-adb` network. The display sidecar also keeps its fixed container name `rebroid-display-sidecar`, which the orchestrator uses to discover it; renaming it breaks live display setup.
- **`firewall-agent` uses `network_mode: host`** and `NET_ADMIN` so it can install per-device outbound firewall rules on the host.
- Large APK uploads (up to ~513 MiB upstream) may hit Traefik/proxy body limits; raise them on the Dokploy/Traefik side if uploads fail.

## Troubleshooting

- **Deployment stops at `module-loader`** — read its logs. `modprobe: FATAL: Module binder_linux not found...` means install `linux-modules-extra-$(uname -r)` once on the host, then redeploy.
- **Virtual device exits immediately** — classic missing-binder signature; confirm `module-loader` completed successfully in the same deployment.
- **Login page loads but live screen is black** — confirm the `/viewer/display` and `/rebroid/display` domain path routes exist on the Dokploy service, and try opening UDP `40000` (or set `DISPLAY_WEBRTC_ICE_HOST`).
- **Cannot create devices / Docker errors** — the orchestrator needs a working rootful Docker socket at `/var/run/docker.sock` on the host.

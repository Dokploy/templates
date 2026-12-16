# Redroid

Runs [Redroid](https://github.com/remote-android/redroid-doc) (*Re*mote an*Droid*) — an open-source "Android in the cloud" project that runs a full Android system inside a Docker container, sharing the host Linux kernel instead of emulating a phone. This template deploys the pinned official image (`redroid/redroid:13.0.0_64only-240527` — Android 13, 64-bit-only build) with a persistent `/data` volume (`redroid-data`) and ADB exposed on a host port (default `5555`).

Typical use cases:

- **Automated app testing / CI** — disposable, scriptable Android devices you can reset and snapshot like any other container.
- **Virtual devices** — a personal Android instance that runs 24/7 on your server, reachable from anywhere.
- **Cloud gaming and app streaming** — stream the Android display to your machine with scrcpy (GPU rendering modes are available; see `REDROID_GPU_MODE`).
- **Development and debugging** — root ADB shell access out of the box, no emulator overhead.

Because this is the 64-bit-only build, it runs 64-bit apps only; old 32-bit-only APKs will not install. Redroid is multi-arch upstream (`amd64` / `arm64`) — the pinned tag follows the architecture of the image manifest.

> [!WARNING]
> **Host Kernel Modules (Handled Automatically — No SSH Needed)**
>
> Redroid is not an emulator: it runs Android directly on the host Linux kernel, so two Android kernel modules must be loaded on the host before Android can boot:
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
> For other Linux distributions, custom kernels, or building the modules with `redroid-modules` (DKMS), see the [official Redroid deploy guide](https://github.com/remote-android/redroid-doc/blob/master/deploy/README.md).

## How the Zero-SSH Module Loader Works

Most Redroid guides tell you to SSH into the Docker host and run `modprobe` by hand before deploying. **This template does not.** It adds a tiny one-shot init service, `module-loader`, so deployment is fully self-contained:

1. On deploy, `module-loader` (a minimal `alpine` container with `kmod`) starts first. The host's own kernel module tree is mounted into it **read-only** (`/lib/modules` and `/usr/lib/modules`), so `modprobe` sees exactly the modules installed for the host's running kernel.
2. It runs `modprobe binder_linux devices="binder,hwbinder,vndbinder"`, then `modprobe ashmem_linux`. A missing `ashmem_linux` is tolerated (expected on kernels 5.18+). If `binder_linux` was already loaded, that is fine too — the loader is idempotent and safe to re-run on every redeploy.
3. It verifies `binder_linux` appears in `/proc/modules` and exits `0`.
4. Only then does the `redroid` service start (`depends_on` with `service_completed_successfully`). If the host cannot provide the module, deployment **fails cleanly at the loader** with the `FATAL` log line above, instead of leaving Android crash-looping forever.

**Why `privileged: true`?** Loading a kernel module means asking the *host* kernel to load code into itself, which requires full privilege — there is no narrower Docker capability that covers `modprobe` from a container whose module tree belongs to the host. The `redroid` service itself also runs privileged: Android needs direct access to the binder devices and other kernel features that a restricted container cannot use. This is inherent to how Redroid works (it is also why the security warning below matters): only deploy this template on hosts and networks you trust.

The loader runs once per deploy and exits (`restart: "no"`); it is not a long-running service and consumes no resources afterwards.

> [!CAUTION]
> **Security Warning**
>
> This template sets `ro.secure=0`, which means **anyone who can reach the ADB port gets an unauthenticated root shell** on the Android instance — no password, no prompt. **Do not expose the ADB port (default `5555`) to the public internet.** Keep it on a private network, behind a firewall, or reachable only through a VPN (e.g., WireGuard/Tailscale/NetBird) or SSH port forwarding. Treat access to this port as equivalent to root access to the device.

## Connecting & Using

Redroid **has no web UI** — there is nothing for a browser to open, and no Traefik domain is configured in `template.toml`. ADB is a raw TCP protocol that Traefik cannot route, which is why the port is published directly on the host (see the `# dokploy: allow-host-ports` note in `docker-compose.yml`). You interact with the Android instance over ADB and view/control its screen with [scrcpy](https://github.com/Genymobile/scrcpy):

1. Connect over ADB (replace `<host>` with your Dokploy server's IP or private hostname, and `5555` with your `REDROID_ADB_PORT` if you changed it):
   ```bash
   adb connect <host>:5555
   ```
2. Verify Android has finished booting — this returns `1` once the system is fully up (the first boot can take a minute or two; retry until it returns `1`):
   ```bash
   adb -s <host>:5555 shell getprop sys.boot_completed
   ```
3. Stream and control the Android display on your own machine:
   ```bash
   scrcpy -s <host>:5555
   ```
4. Day-to-day use is plain ADB — install apps, open a shell, and so on:
   ```bash
   adb -s <host>:5555 install app.apk
   adb -s <host>:5555 shell
   ```

## Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `REDROID_WIDTH` | `1080` | Display width in pixels (`androidboot.redroid_width`) |
| `REDROID_HEIGHT` | `1920` | Display height in pixels (`androidboot.redroid_height`) |
| `REDROID_DPI` | `320` | Display pixel density / DPI (`androidboot.redroid_dpi`) |
| `REDROID_GPU_MODE` | `guest` | GPU rendering mode (`guest` for software rendering, `host` for GPU acceleration, or `auto`) |
| `REDROID_ADB_PORT` | `5555` | Host TCP port mapped to container ADB port `5555` |

### Persistence & Boot Arguments

- User apps, settings, and Android `/data` state are persisted in the `redroid-data` Docker volume mounted at `/data`, so the device survives restarts and redeploys.
- Display size, DPI, and GPU mode are passed as Android boot arguments (`androidboot.*`) generated from the variables above; changing them takes effect on the next deploy/restart.
- `ro.secure=0` is enabled in `command` so ADB provides shell/root access out of the box for debugging and automation (see the security warning above).

## Troubleshooting

- **Deployment stops at `module-loader`** — read its logs. `modprobe: FATAL: Module binder_linux not found in directory /lib/modules/...` means the host image does not ship the module at all; apply the one-time `linux-modules-extra` install from the warning at the top, then redeploy.
- **`adb connect` is refused or `sys.boot_completed` never returns `1`** — check that the `redroid` container is actually running and not restarting. A container that dies every few seconds with exit code `129` is the classic signature of Android booting without `binder_linux`; confirm the `module-loader` service completed successfully in the same deployment.
- **Everything is up but the port is unreachable** — the ADB port is a plain host port, not a Dokploy domain. Make sure your firewall/security group and your network path (LAN/VPN) allow TCP traffic to `REDROID_ADB_PORT` on the host — and never open it to the whole internet (see the security warning).

# Redroid

Runs [Redroid](https://github.com/remote-android/redroid-doc) (*Re*mote an*Droid*) — a multi-arch (`amd64` and `arm64`), GPU-accelerated Android-in-Cloud solution that runs Android inside a Docker container. This template deploys the pinned official image (`redroid/redroid:13.0.0_64only-240527`) with a persistent `/data` volume (`redroid-data`) and ADB exposed on port `5555`.

> [!WARNING]
> **Host Prerequisites (Required)**
>
> **This template cannot work on a host without the required Linux kernel modules and privileged container support.** Redroid shares the host Linux kernel directly and requires:
>
> 1. **`privileged: true`** (already set in `docker-compose.yml`).
> 2. **Host kernel modules**: `binder_linux` (with `binderfs` and `binder,hwbinder,vndbinder` devices) and `ashmem_linux` (for kernels older than 5.18; `ashmem` was removed in Linux 5.18+ where `memfd` is used instead).
>
> On Ubuntu/Debian hosts, install and load the modules on the Docker host before deploying:
>
> ```bash
> sudo apt install linux-modules-extra-$(uname -r)
> sudo modprobe binder_linux devices="binder,hwbinder,vndbinder"
> sudo modprobe ashmem_linux   # optional on Linux 5.18+
> lsmod | grep -E 'binder|ashmem'
> ```
>
> For other Linux distributions, custom kernels, or `redroid-modules`, see the [official Redroid deploy guide](https://github.com/remote-android/redroid-doc/blob/master/deploy/README.md).

> [!CAUTION]
> **Security Warning**
>
> This template sets `ro.secure=0`, which grants an unauthenticated root ADB shell by default. **Do not expose ADB port `5555` to the public internet** — restrict access via a firewall, private VPN (e.g., WireGuard/Tailscale), or SSH port forwarding.

## Connecting via ADB & Viewing the Screen

Redroid **has no web UI by default** (no Traefik HTTP domain is configured in `template.toml`). You interact with the Android instance over ADB and view the screen using [scrcpy](https://github.com/Genymobile/scrcpy):

1. Connect to the instance over ADB (replace `<host>` with your Dokploy server IP or private hostname):
   ```bash
   adb connect <host>:5555
   ```
2. Verify that Android has finished booting (returns `1` once ready):
   ```bash
   adb -s <host>:5555 shell getprop sys.boot_completed
   ```
3. Stream and control the Android display locally with `scrcpy`:
   ```bash
   scrcpy -s <host>:5555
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

- User apps, settings, and Android `/data` state are persisted in the `redroid-data` Docker volume mounted at `/data`.
- `ro.secure=0` is enabled in `command` so ADB provides shell/root access out of the box for debugging and automation.

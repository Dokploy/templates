# Gokapi

Runs [Gokapi](https://github.com/Forceu/Gokapi) — a lightweight self-hosted file sharing server. The template deploys the official image (`f0rc3/gokapi:v2.2.4`) with SQLite data and config on persistent volumes.

## First run

1. Open the domain. Gokapi redirects to `/setup` until the wizard is finished.
2. Keep SQLite. In Docker, bind-to-localhost is disabled automatically. Set the public URL to the assigned domain.
3. Choose username/password authentication and create the admin account. Those credentials are created by you; the template does not generate a default password.
4. After setup, sign in at `/admin` with that account.

## Secrets and data

Uploads live in `gokapi-data`. Configuration, including the admin account, lives in `gokapi-config`. Both volumes survive redeploys.

## Declared limitations

The pinned Gokapi v2.2.4 image is a single-architecture amd64 release build. It requires an amd64 CPU/processor and will not run on arm64 hardware; upgrading to another architecture requires an image with multi-architecture support.

Gokapi latest release download is referenced by the upstream native-install guide, but this template deploys the pinned container image f0rc3/gokapi:v2.2.4 and performs no startup downloads. The upstream native-install link can change over time. Upgrades to the native binary can change its version; the template uses the pinned image instead so upgrades are controlled by changing the image tag.

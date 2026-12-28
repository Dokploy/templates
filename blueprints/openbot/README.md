# OpenBot

Runs the [OpenBot](https://github.com/nightly-labs/openbot) self-hosted
server from the official container image
(`ghcr.io/nightly-labs/openbot:0.87.0`). OpenBot runs AI agents — Codex,
Claude, Gemini, Grok and other providers — as a persistent team on your
own hardware. Each agent keeps its own workspace, conversation and
memory, and keeps working while your computer is off. You use the server
from the OpenBot desktop app, the phone app or `openbot.run/app`, signed
in with the same OpenBot account.

This template is the **server** component of OpenBot (the same image the
project ships for Docker and Umbrel). The desktop app itself is not a
server application and is not part of the template — it is one of the
clients you connect with.

## First run

1. Deploy the template, then open the domain you assigned to it. The
   page it serves is OpenBot's own **setup page** (the container only
   exposes this page; there is no other web interface).
2. Enter your email and select **Send sign-in code**, then enter the
   code OpenBot emails you. The page signs the server in to your
   account and shows when the server is online. **Sign in right after
   deploying** — until then, anyone who can reach the page could claim
   the server for their own account.
3. Open OpenBot on your computer, phone or at `openbot.run/app`, sign
   in with the same email, select the server, and connect a provider
   (Claude Code, Codex, …) from the app.

## Notes

- The template ships upstream's `seccomp.json` (mounted at
  `files/seccomp.json`) and applies it with
  `security_opt: seccomp=../files/seccomp.json`. This is **required**:
  the Electron sandbox inside the image creates user namespaces, the
  default Docker seccomp profile refuses them, and the container stops
  without this profile. It is the Docker default profile plus an
  allowance for `clone`/`unshare`, exactly as upstream ships it.
- `shm_size: 1g` is set because the bundled Chromium needs more than
  Docker's 64 MB default shared memory, and `stop_grace_period: 60s`
  gives OpenBot time to stop its agents and close its database.
- All state lives in the `data` volume (`/data`): the OpenBot
  database, agent workspaces, provider sign-ins and the encryption
  keyring. Back it up as one unit, with the container stopped.
- The server only connects out (account service, your providers, and
  the OpenBot relay for remote access) — the setup page on port 8080
  is the only inbound surface this template publishes, through the
  domain you assign.
- License: PolyForm Noncommercial 1.0.0 (source-available, not OSI
  open source).

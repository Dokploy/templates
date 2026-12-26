# QwenPaw

QwenPaw is a self-hosted personal AI assistant with a browser Console, three-layer Markdown memory, skills and plugins, a built-in local model runtime, and chat-channel connectors.

## First run and authentication

This template enables QwenPaw's optional HTTP basic auth using upstream's documented environment variables (`QWENPAW_AUTH_ENABLED`, `QWENPAW_AUTH_USERNAME`, `QWENPAW_AUTH_PASSWORD`), which upstream's `docker-compose.yml` ships commented out with sample value `yourpassword`. On first visit to the assigned domain, sign in with:

- **User:** `admin`
- **Password:** the generated `QWENPAW_AUTH_PASSWORD` value from the Dokploy **Environment** tab.

There is no first-visit admin wizard and no default password in this template. Rotate `QWENPAW_AUTH_PASSWORD` in the Environment tab and recreate the service when needed.

> [!WARNING]
> This deployment exposes a personal AI assistant with a file workspace and shell/tool execution capabilities. Enable HTTPS/TLS on the domain, keep the generated password private, and configure QwenPaw's Tool Guard / Access Policy before exposing it to untrusted users.

## Using the app

Open **Settings → Models** in the Console to choose a model backend. QwenPaw supports a built-in local runtime (QwenPaw Local / llama.cpp), Ollama, LM Studio, and 14+ cloud providers. Chat with cloud LLMs requires a provider API key entered in the Console or supplied via environment variable (for example `DASHSCOPE_API_KEY` in the Environment tab); no external key is required to sign in, configure settings, or manage the file workspace, and local models need no API key.

All persistent data lives in the three named volumes from the official compose: `qwenpaw-data` (`/app/working`: config, memory, skills), `qwenpaw-secrets` (`/app/working.secret`: model provider settings and API keys), and `qwenpaw-backups` (`/app/working.backups`: backup archives).

## Declared rule violations and limitations (owner waiver)

- **Pinned release image**: upstream `docker-compose.yml` uses `agentscope/qwenpaw:latest`; this template pins the published stable release `agentscope/qwenpaw:v2.3.1.post1` to satisfy the pinned-tag rule.
- **Authentication enabled by default**: upstream's compose leaves the `QWENPAW_AUTH_*` variables commented out (open Console); this template enables them with a generated password so the deployment is not publicly open by default.
- **Optional external LLM API keys**: cloud model providers and some skills/tools need user-supplied keys; the built-in local runtime avoids that requirement but needs model download and CPU/RAM resources.
- **Optional channel and plugin services excluded**: upstream's `plugins/apps/qwenpaw-data/docker-compose.yml` (Neo4j + Postgres for the optional `qwenpaw-data` plugin) is not deployed; the main single-service QwenPaw Compose is the official Docker quick-start path. Chat channels (DingTalk, Lark, WeChat, Discord, Telegram, etc.) need their own provider credentials configured in the Console.
- Local verification uses HTTP on `*.localhost`; HTTPS and `X-Forwarded-Proto` behaviour on a real domain is not covered.

## Excluded services

The optional plugin stack `plugins/apps/qwenpaw-data/docker-compose.yml` is excluded:

- `neo4j` (`neo4j:5-community`) — graph database for the optional `qwenpaw-data` plugin; graph-backed plugin features are absent.
- `postgres` (`postgres:16`) — relational store for the optional `qwenpaw-data` plugin; that plugin's structured store is absent.

All services in the authoritative root `docker-compose.yml` (`qwenpaw`) are included.

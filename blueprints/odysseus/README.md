# Odysseus

Self-hosted AI workspace for chat, agents, research, documents, email, notes, calendar, and local model workflows.

## First run and credentials

`AUTH_ENABLED=true` is set by default. The template generates `ODYSSEUS_ADMIN_USER` (default `admin`) and a random `ODYSSEUS_ADMIN_PASSWORD` (32-character helper) in the Environment tab at deploy time. Log in at the root URL with that user and the generated password. No credentials are hardcoded in the blueprint.

The generated admin password and the generated `SEARXNG_SECRET` live in the Dokploy Environment tab for this service, not in the compose file. To change the admin password after first login, use the account settings in the Odysseus UI; changing the environment password later does not reset an existing admin account.

**Public exposure warning:** Odysseus can execute tools, shell commands, and network requests and holds private chats, email, and documents. Do not expose this instance publicly without strong credentials, TLS, and restricted access. Keep `LOCALHOST_BYPASS=false` on any shared or reverse-proxied deployment.

Optional third-party integration credentials; left unset for deploy-only first run and supplied via the Environment tab only when enabling those integrations. This applies to `OPENAI_API_KEY`, `DATA_BRAVE_API_KEY`, `EMBEDDING_API_KEY`, `GOOGLE_API_KEY`, `GOOGLE_OAUTH_CLIENT_SECRET`, `HF_TOKEN`, `HUGGING_FACE_HUB_TOKEN`, `SERPER_API_KEY`, `TAVILY_API_KEY`, and `YDC_API_KEY`. Without an external LLM provider, core chat/agent model responses require configuring a local or API model in Settings or Cookbook after deployment. For Ollama running on the Docker host, the upstream `extra_hosts: host.docker.internal:host-gateway` mapping is kept: set `OLLAMA_BASE_URL=http://host.docker.internal:11434/v1` (or `LLM_HOST=host.docker.internal`) in the Environment tab — `localhost` inside the container is the container itself, not the host. Ollama must listen on an interface reachable from the container, not only the host's loopback.

## Domain changes

`ALLOWED_ORIGINS=http://${main_domain}` is derived from the deployed domain. After changing the domain in Dokploy, update `ALLOWED_ORIGINS` in the Environment tab to the new origin, and set `OAUTH_REDIRECT_BASE_URL` to the new public origin if using remote MCP OAuth or Google OAuth.

## Included services

- `odysseus` — main web UI and backend (port 7000), with data, logs, SSH identity, Hugging Face cache, and installed CLI packages on named volumes.
- `chromadb` — vector store used by Brain/RAG features (port 8000, `chromadb-data:/data`).
- `searxng` — self-hosted web search backend (port 8080, `searxng-data:/etc/searxng`), with a generated `SEARXNG_SECRET` and healthcheck.
- `ntfy` — notification backend (port 80, `ntfy-cache:/var/cache/ntfy`), internal-only by default; see the ntfy limitation below.

## Excluded services

None. All four services from the official compose are included. Upstream optional overlays (GPU pass-through, host Docker socket, host workspace, host networking) are intentionally not enabled; GPU/remote-model features require enabling them manually in the compose file.

## Declared rule violations and limitations

- **Immutable main image tag:** this template pins the `odysseus` image to the immutable build tag `1.0.4-dev.s1.082ce7e` (`ghcr.io/odysseus-dev/odysseus:1.0.4-dev.s1.082ce7e`) instead of the mutable `:latest` or `:dev` tags. Sidecar images use the exact upstream version tags (`chromadb/chroma:1.5.9`, `searxng/searxng:2026.10.24-ef0ec03da`, `binwiederhier/ntfy:v2.32.0`) without the upstream SHA256 digest suffixes because the local Dokploy image-loading pipeline requires a tagged reference; pin digests manually for production if desired.
- **Heavy 4-service stack:** Odysseus, ChromaDB, SearXNG, and ntfy are all deployed, matching the official compose. Combined image size and RAM are higher than a typical single-container template.
- **Host bind mounts replaced:** the official compose bind-mounts three SearXNG helper files from the repo (`settings.yml` template, migration script, bootstrap script) and host directories for Odysseus data. This blueprint uses named volumes for all data and an inline SearXNG entrypoint that writes equivalent settings into the named volume, so no host files are required.
- **External model providers not bundled:** no LLM container is included; bring your own local model URL or API key in Settings/Environment for chat completions.
- **HTTPS on a real domain is unverified** in the local `*.localhost` trial.

- **ntfy is internal-only by default:** no public domain is assigned to `ntfy`, matching upstream guidance to keep ntfy internal-only (its default access is read-write for anyone who can reach it). Odysseus can publish to it inside the stack — in Settings → Integrations add an ntfy integration with server URL `http://ntfy:80` — but a phone app cannot subscribe to an internal-only server, so external push notifications do not work out of the box. To enable them, add a domain for the `ntfy` service (port 80) in Dokploy, set `NTFY_BASE_URL` in the Environment tab to that public origin (e.g. `https://ntfy.example.com`), redeploy, and point both the Odysseus ntfy integration and the phone app at that origin. Restrict access first (ntfy auth / reverse-proxy access control) before exposing it, and on Android enable Instant delivery for the topic, as upstream documents.

# Khoj

[Khoj](https://github.com/khoj-ai/khoj) is an open-source, self-hosted AI second brain for searching and chatting with your documents and the web, building custom agents, and scheduling automations. This template deploys Khoj `2.0.0` with PostgreSQL (`pgvector/pgvector:pg15`), SearXNG web search (`search`), and an nginx reverse proxy (`khoj-proxy`) that returns `404` for dotfiles and key-like paths.

## First run

1. Deploy the template and open the assigned domain. Khoj opens directly in anonymous single-user mode (`--anonymous-mode`) matching the upstream Docker Compose default.
2. Add a cloud LLM API key (OpenAI, Anthropic, or Gemini) in the Khoj web UI or environment, or point it at a local OpenAI-compatible model server (such as Ollama on the Docker host).
3. Access the Django admin panel at `/server/admin/` with email `admin@khoj.local` and the generated `KHOJ_ADMIN_PASSWORD` value from the Environment tab.

`POSTGRES_PASSWORD`, `KHOJ_DJANGO_SECRET_KEY`, and `KHOJ_ADMIN_PASSWORD` are generated automatically on deploy, along with the internal SearXNG secret written into `settings.yml`.

## Authentication

> [!WARNING]
> Khoj runs with `--anonymous-mode` enabled (the upstream Docker Compose default), so the main web UI has **no login screen**. Anyone who can reach the deployed URL can:
> - send chat requests using any LLM provider API keys you configure and consume your provider quota;
> - upload, read, modify, and delete documents, notes, custom agents, and scheduled automations stored in Khoj;
> - send outbound web search queries through the bundled SearXNG service using your server's IP address.
>
> Restrict access with a VPN, IP allowlist, firewall rule, or reverse-proxy authentication before exposing this instance to untrusted networks. The separate Django admin panel at `/server/admin/` uses email `admin@khoj.local` and the generated `KHOJ_ADMIN_PASSWORD`.

## Changing the domain

After changing the domain, update these environment variables in the Environment tab and redeploy:

- `KHOJ_DOMAIN`: set to the bare hostname of your new domain (for example `khoj.example.com`). Khoj derives `https://<your-domain>` and `http://<your-domain>` trusted CSRF origins automatically from `KHOJ_DOMAIN`.
- `KHOJ_ALLOWED_DOMAIN`: keep `khoj` for internal proxy traffic, or set to the bare hostname of your new domain.
- `KHOJ_NO_HTTPS`: defaults to `True` for HTTP trials. Change it to `False` in the Environment tab when serving over HTTPS behind a real domain so secure cookies and `X-Forwarded-Proto` headers work properly.
- `SEARXNG_BASE_URL`, `POSTGRES_HOST`, and `KHOJ_ADMIN_EMAIL`: stay on their in-stack service addresses and admin email unless you move SearXNG or PostgreSQL outside the stack or change the administrator address.

Untested on a real domain: local trials use HTTP on `*.localhost`.

## Connecting to services on the host

The `khoj` service includes `extra_hosts: ["host.docker.internal:host-gateway"]` so it can reach a local OpenAI-compatible model server (such as Ollama) running on the Docker host. Enter `http://host.docker.internal:11434/v1/` as the OpenAI-compatible base URL in the Khoj settings UI (or in the `environment` list of `khoj` in `docker-compose.yml`). Ensure the host service listens on an interface reachable from the container (for example `0.0.0.0` or the Docker bridge, not only `127.0.0.1`).

For upstream Django settings referenced in docs, ALLOWED_HOSTS is configured through `KHOJ_DOMAIN` and `KHOJ_ALLOWED_DOMAIN`, and DB_HOST defaults to the in-stack PostgreSQL service (`database` via `POSTGRES_HOST`). To point at a PostgreSQL instance on the Docker host instead, set `POSTGRES_HOST` to `host.docker.internal` and ensure PostgreSQL listens on a container-reachable interface.

## Excluded services

- `sandbox` (`ghcr.io/khoj-ai/terrarium`, upstream `latest` channel): optional upstream Python code-execution sandbox excluded because upstream only publishes a floating `latest` tag (no release tag), and digest-pinned refs are not supported cleanly by Docker save/load transfer during verification. Built-in self-hosted Terrarium Python code execution sandbox is unavailable unless you supply an E2B API key or add the sandbox service manually (pointing the Terrarium URL to it).
- `computer` (`ghcr.io/khoj-ai/khoj-computer`, upstream `latest` channel): optional upstream `profiles: [computer]` desktop-control container (1.08 GB) excluded by default; Khoj computer-use desktop automation is unavailable unless you add it and enable operator mode.

## Declared limitations

- **No LLM bundled:** no cloud LLM API key or local model server is preconfigured; chat responses require supplying your own provider key or connecting an OpenAI-compatible server such as Ollama.
- **Anonymous mode enabled:** the web UI follows the upstream compose default `--anonymous-mode` (no login); see the warning above before exposing publicly.
- **Database image:** pgvector/pgvector:pg15 is the upstream compose database image and tracks the latest PostgreSQL 15 major-version build (not a pinned patch release); major upgrades require a dump and restore.
- **First-boot model downloads:** on initial startup, Khoj downloads local HuggingFace search/rerank model weights (`thenlper/gte-small` and `mixedbread-ai/mxbai-rerank-xsmall-v1`) into the persisted `khoj_hf` named volume so semantic document search works offline without an external LLM API key.
- **Single-user cache volumes:** model caches (`khoj_models`, `khoj_hf`), configuration (`khoj_config`), PostgreSQL data (`khoj_db`), and SearXNG settings (`khoj_search`) are stored on named volumes that survive redeploys.
- **Reverse proxy:** `khoj-proxy` (`nginx:1.27-alpine`) is added in front of `khoj` to return `404` for dotfiles and key-like paths.
- **Large image stack:** total image download size is approximately 1.59 GB across the included services (`khoj`, `pgvector`, `searxng`, `nginx`).

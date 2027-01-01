# Vane

Vane is a privacy-focused AI answering engine that combines bundled SearxNG web search with local or cloud LLMs to deliver answers with cited sources.

## First run and authentication

> [!WARNING]
> This app has no login. Upstream lists "Adding more authentication" under upcoming features, so anyone who can reach the domain can use the search UI, history, and settings. Put the deploy behind access control or keep the domain private before exposing it.

When opened at `http://<domain>`, Vane shows a Connections configuration screen where you add a chat model provider (Ollama / OpenAI-compatible / OpenAI, Claude, Gemini, Groq, etc.) and optionally adjust the bundled SearxNG settings. Configuration and search history are stored in the named volume `vane_data` at `/home/vane/data`. There is no default password or account to guess.

## External keys and full functionality

The container bundles Vane and SearxNG, so no additional service or key is needed to reach the UI or search the web. To generate AI answers you must configure at least one chat model provider in the setup screen: either a local OpenAI-compatible/Ollama runtime (no key, requires a separately reachable model server) or a cloud provider needing an API key entered in the UI. No API keys are baked into this template.

## Declared deviations and limitations (owner waiver)

- **No authentication:** upstream has no built-in login (listed as an upcoming feature); public exposure warning above.
- **External model provider required for answers:** cloud providers need user-supplied API keys; local LLM support requires an external Ollama/LM Studio server.
- **Pinned release tag (non-pinned upstream channel):** upstream `docker-compose.yaml` uses `itzcrazykns1337/vane:latest`; this template pins the published release `itzcrazykns1337/vane:v1.12.2` to comply with the pinned-tag rule.
- **Command wrapper:** the compose `command` unsets Docker's injected hostname variable before `exec /home/vane/entrypoint.sh`, so Next.js binds `0.0.0.0:3000` instead of only one container IP and stays reachable through Dokploy's Traefik `dokploy-network`. The upstream entrypoint (SearXNG on 8080 plus Vane on 3000) is otherwise unchanged.
- **Named volume without fixed name:** upstream sets `volumes.data.name: vane-data`; Dokploy uses a stack-scoped named volume `vane_data` mounted at the same `/home/vane/data` path.
- **Bundled SearxNG:** the `itzcrazykns1337/vane` image includes SearxNG in the same container; SearxNG-specific configuration is not exposed as a separate service.
- Local verification runs over HTTP on `*.localhost`; HTTPS and `X-Forwarded-Proto` behaviour on a real domain are not covered.

## Excluded services

None. The authoritative root `docker-compose.yaml` has a single service (`vane`), which is included. Optional external SearxNG (`slim-v1.12.2` variant) and external Ollama/LM Studio model servers are not deployed.

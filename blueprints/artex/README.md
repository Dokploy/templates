# ARTEX

Runs [ARTEX](https://github.com/baarai/artex) (AGPL-3.0) - a self-hosted,
AI-driven autonomous penetration testing platform. A planner splits a goal
into intents, workers run real security tools against scoped targets, and
every finding is recorded with the captured HTTP evidence that proves it.
The template deploys the official GHCR images at version `0.7.1`: the panel
(`ghcr.io/baarai/artex`), the runner (`ghcr.io/baarai/artex-runner`) and
PostgreSQL 16. The worker and egress-proxy images
(`ghcr.io/baarai/artex-worker`, `ghcr.io/baarai/artex-egress-proxy`) are
included as `build-only` profile services so they can be pulled alongside;
the runner instantiates them per task.

## Security warning - Docker socket (read before deploying)

The runner service mounts the host Docker socket
(`/var/run/docker.sock`). This is how ARTEX works by design: agent execution
runs in disposable per-task worker containers, and the runner creates those
containers through the host Docker engine. **Access to the Docker socket is
effectively root-equivalent access to the host.** Only deploy this template
on a server where that level of trust is acceptable, and never expose the
runner service publicly - only the panel (port 8787) gets a domain.

## First run

1. Deploy, then read the one-time setup token from the panel logs:
   ```bash
   docker logs <artex-container> 2>&1 | grep "Setup token"
   ```
   (In Dokploy: open the `artex` service logs and search for `Setup token`.)
2. Open the domain - the first visit goes to `/setup` and asks for that
   token. Use it to create the first administrator account.
3. The setup token is one-time: once the admin account exists it cannot be
   reused.
4. Configure an LLM in **System -> LLM** (your own Anthropic / OpenAI /
   OpenAI-compatible endpoint, or a local Ollama) before starting a task.
   No LLM key is required by the template itself.

## Secrets & data

- `POSTGRES_PASSWORD` and `ARTEX_RUNNER_TOKEN` are generated automatically
  at deploy time (see `template.toml`) - you never type or store them.
- Application data lives in the `artex_data` volume, signing/secret keys in
  `artex_keys`, and the database in `pgdata`; all survive redeploys. Losing
  `artex_keys` loses the secrets stored encrypted in the database.

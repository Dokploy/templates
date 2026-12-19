# Promptfoo

Runs the self-hosted [Promptfoo](https://github.com/promptfoo/promptfoo)
`0.127.0` server: an Express app serving the web UI and API on port 3000 for
storing, sharing and comparing LLM eval and red-team results. Point the CLI at
it with `PROMPTFOO_REMOTE_API_BASE_URL` / `PROMPTFOO_REMOTE_APP_BASE_URL` set
to your domain, then `promptfoo share`.

To run evals from the web UI, add provider API keys (e.g. `OPENAI_API_KEY`,
`ANTHROPIC_API_KEY`) to the environment.

## No login — read before deploying

**The self-hosted Promptfoo server has no built-in authentication** (upstream
states self-hosting is not recommended for production). Anyone who can reach
the domain can see shared eval results. Keep it on a private network or
behind an authenticating reverse proxy.

## Data

Eval results live in a SQLite database in the `promptfoo-data` volume mounted
at `/home/promptfoo/.promptfoo` and survive redeploys.

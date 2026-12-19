# SillyTavern

Web interface for interacting with large language models (LLMs), with character cards, chat history, and support for many model APIs and backends.

## Login

Basic authentication is enabled. Log in with the user `admin` and the password generated at deploy time. It is stored in the `SILLYTAVERN_BASICAUTHUSER_PASSWORD` environment variable in the template environment in Dokploy.

To change the password, edit `SILLYTAVERN_BASICAUTHUSER_PASSWORD` in the environment and redeploy.

## Add a model API

SillyTavern ships without a model. After logging in, open **API Connections** (the plug icon) and connect your provider: choose an API type (for example Chat Completion or Text Completion), select a provider such as OpenAI, OpenRouter, or a local backend like KoboldCpp or Ollama, paste your API key if the provider needs one, pick a model, and click **Connect**.

## Notes

- IP whitelisting is disabled (`SILLYTAVERN_WHITELISTMODE=false`) because the app runs behind Dokploy's reverse proxy; access is protected by basic authentication instead. Keep basic auth on if the domain is public.
- Configuration, user data, plugins, and third-party extensions are stored in named volumes (`config`, `data`, `plugins`, `extensions`), so they survive redeploys.

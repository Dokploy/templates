## Connect the AI

Splee runs on your own Claude or ChatGPT plan, or on an API key. Do one of these after the first deploy:

- **Claude plan:** open a terminal in the `api` container, run `claude`, sign in and type `/exit`. If `claude` isn't found yet, wait a minute, because Splee installs it on the first start.
- **Anthropic API key:** add `ANTHROPIC_API_KEY=<your key>` under **Environment** and deploy again.
- **ChatGPT plan:** add `AGENT_MODEL=gpt-6.2-sol` under **Environment** and deploy again. Turn on device code login in ChatGPT's security settings, then run `codex login --device-auth` in the `api` container.

## Create your account

Open the domain and sign up. The first account becomes the owner, and everyone after it needs an invite.

## Turn on HTTPS

Once the domain has HTTPS, change `PUBLIC_URL` under **Environment** to its `https://` address and deploy again. Links in your emails, like the unsubscribe link, use it.

Keep a copy of `APP_SECRET` with your database backups. Saved mailbox passwords can't be read without it.

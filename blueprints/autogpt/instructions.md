## Instructions

### Before the first deploy

- Set `AUTH_SIGNUP_ALLOWLIST` in the **Environment** tab to the email address you will sign up with. Only that address can create an account, and the deploy stops until it is set.
- `AUTOGPT_PUBLIC_URL` must be exactly the URL you open AutoGPT at. If others can reach the server, switch the domain to HTTPS and set `AUTOGPT_PUBLIC_URL` to the `https://` URL before you sign up.

### First setup

1. Deploy. The first boot runs the database migrations and can take several minutes. Wait until the container is healthy, and don't stop it in the meantime.
2. Open your domain and sign up with that address straight away. AutoGPT doesn't verify email addresses, so anyone who knows it could sign up first.
3. In the container's terminal, run `autogpt-admin promote <your email>`, then sign out and back in to get the administrator role.
4. Optional: set `AUTH_ALLOW_NEW_ACCOUNTS=false` and redeploy to close signup.

### Notes

- Model-backed features need provider keys: `OPEN_ROUTER_API_KEY` for chat and `OPENAI_API_KEY` for memory embeddings.
- AutoGPT uses about 8.6 GiB of memory once running, so the server needs more than that free.
- See the [single-container guide](https://agpt.co/docs/platform/self-hosting/single-container) for other model providers, backups and upgrades.

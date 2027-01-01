# obstack

## Two domains

- The **main domain** is the app. Open it and create your account.
- The **second domain** takes your OpenTelemetry data over HTTP. Quickstart in the app shows this address and makes a key for it.

## After you turn on HTTPS

Turn it on for both domains. Then change `OBSTACK_URL` and `OBSTACK_OTLP_URL` to `https://` and redeploy. Sign-in works only at the address in `OBSTACK_URL`.

## Who can sign up

Anyone who can open the app can create an account. They get a workspace of their own and don't see yours, but they use your disk, and your AI key if you set one. To keep strangers out, limit who can reach the main domain.

## Memory

obstack needs at least 3 GB.

## AI features

They are off until you set `ANTHROPIC_API_KEY` to your own key. `OBSTACK_AI_WORKSPACES` limits which workspaces may use it.

# Deno KV

This template runs `denokv`, the self-hosted Deno KV backend, with its SQLite database persisted in the `denokv-data` volume.

Dokploy generates the access token at deploy time — find it as `ACCESS_TOKEN` in the template's environment variables (Environment tab of the deployed compose). Clients connect with that token:

```ts
const kv = await Deno.openKv("https://<your-domain>");
```

with the environment variable `DENO_KV_ACCESS_TOKEN` set to the token on the client side.

There is no web UI: plain browser requests to the domain are rejected by design (the service speaks the KV Connect protocol), which is the expected healthy response.

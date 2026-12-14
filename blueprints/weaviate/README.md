# Weaviate

Runs [Weaviate](https://weaviate.io) — an open-source vector database that
stores both data objects and their vector embeddings, so you can build
semantic search, retrieval-augmented generation (RAG) and recommendation
features on top of it. The template deploys the official
`semitechnologies/weaviate` image and exposes the API on your Dokploy
domain (REST on port 8080 internally; the gRPC port 50051 is exposed for
client SDKs on the internal network).

Tested on Dokploy: deployed live and verified — the API answered over
HTTPS on the Dokploy domain and `/v1/meta` returned the running server's
metadata.

## First run

1. Check the instance is up: open `https://<your-domain>/v1/meta` — it
   returns the server version and module list as JSON.
2. Create a collection and start inserting objects, e.g. with the
   official Python or TypeScript client pointed at your domain, or with
   plain REST calls against `/v1/schema` and `/v1/objects`.
3. This template starts with **no vectorizer module**
   (`DEFAULT_VECTORIZER_MODULE=none`): you bring your own embeddings, or
   enable a module (e.g. an OpenAI or Cohere vectorizer) in the compose
   environment and redeploy.

## Secrets & data

The template needs no generated secrets. All data persists in the
`weaviate-data` volume and survives redeploys.

## Security note

Anonymous access is **enabled**, matching Weaviate's own quick-start
configuration: anyone who can reach the domain can read and write data.
Before using it for real data, turn authentication on (API keys or OIDC —
see the Weaviate docs) or restrict the domain to your own network or VPN.

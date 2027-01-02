# RAGFlow

RAGFlow v1.1.0 is an agent-native Retrieval-Augmented Generation (RAG) engine with document ingestion, knowledge bases, and a browser workspace. This blueprint deploys the upstream Go server with the Infinity document engine, MySQL metadata database, MinIO-compatible object storage (`pgsty/silo`), Kvrocks cache, and NATS JetStream queue.

## Platform requirement (x86_64-v3 / AVX2 only)

This template requires an **x86_64-v3 CPU (AVX2)** and does **not** run on ARM64. The Infinity document engine is pinned to `infiniflow/infinity:v0.7.5-x64-v3` — the exact image upstream RAGFlow v1.1.0 pins in `docker/docker-compose-base.yml` — which is published for `linux/amd64` only, so on ARM64 hosts the `infinity` container fails to start (no matching manifest / exec format error) and RAGFlow never becomes healthy. Older x86_64 CPUs without AVX2 (pre-x86_64-v3) will likewise crash Infinity with an illegal-instruction error. Upstream publishes a separate `v0.7.5-arm64` Infinity image, but this template does not use it and an ARM64 deployment is untested; do not deploy this template on ARM64.

## First run and authentication

On first start the server initializes the MySQL schema and creates the default superuser `admin@ragflow.io` using the generated `ADMIN_DEFAULT_PASSWORD`. Open the domain assigned to the `ragflow` service and sign in with:

- **User:** `admin@ragflow.io`
- **Password:** the generated `ADMIN_DEFAULT_PASSWORD` value from the Dokploy **Environment** tab (never a hardcoded default).

There is no first-visit admin wizard; the login form is shown immediately and browser registration is disabled (`REGISTER_ENABLED=0`, `ENABLE_REGISTER=0`). Change the superuser password in **Settings → Password** after the first login.

Generated secrets (all from Dokploy helpers, visible in the **Environment** tab):

| Variable | Helper | Purpose |
| --- | --- | --- |
| `ADMIN_DEFAULT_PASSWORD` | `${password:32}` | Initial superuser password (used only when the account is created) |
| `MYSQL_PASSWORD` | `${password:32}` | MySQL root password shared by `mysql` and `ragflow` |
| `MINIO_PASSWORD` | `${password:32}` | Object-storage root password shared by `minio` and `ragflow` |
| `REDIS_PASSWORD` | `${password:32}` | Kvrocks `requirepass` shared by `kvrocks` and `ragflow` |
| `RAGFLOW_CONNECTOR_KEY` | `${base64:32}` | Encrypts data-source connector credentials in MySQL; keep it safe or re-enter connector credentials |

`MINIO_USER` defaults to `rag_flow`. The blueprint never uses the upstream sample password `infini_rag_flow`.

**Public exposure warning:** this stack exposes an administrative web UI with document storage and connectors. Enable HTTPS/TLS on your domain, keep the generated credentials private, and rotate the initial admin password before exposing the instance to untrusted users.

## Using the app

Create a knowledge base, upload a document, and configure a chat/embedding model in **Settings → Model Providers**. The upstream v1.1.0 image does not bundle embedding models, so real document parsing and chat require an external LLM/embedding provider API key entered in the UI (no key is baked into this template). API keys for programmatic access are created per user in the UI and passed as `Authorization: Bearer <API_KEY>`.

## Storage and persistence

All mutable state lives in named Docker volumes: `ragflow_logs`, `infinity_data`, `mysql_data`, `mysql_init`, `minio_data`, `kvrocks_data`, and `nats_data`. Two host bind mounts from upstream were replaced with equivalent content generated inside named volumes at startup:

- `infinity_conf.toml` (upstream `docker/infinity_conf.toml`) is written to `/var/infinity/infinity_conf.toml` on the `infinity_data` volume so no hand-mounted config file is needed.
- `init.sql` (upstream `docker/init.sql`, `CREATE DATABASE IF NOT EXISTS rag_flow`) is written to `/data/application/init.sql` on the `mysql_init` volume for MySQL's `--init-file`.
- `kvrocks-entrypoint.sh` (upstream `docker/kvrocks-entrypoint.sh`) is inlined in the compose `entrypoint` so Kvrocks renders `requirepass` from `REDIS_PASSWORD` without a host mount.
- `service_conf.yaml.template` and `entrypoint.sh` are used from the official image; the entrypoint renders service configuration from the environment.

## Declared rule violations and limitations (owner waiver)

This template is built despite the following screening/quality rule deviations, so maintainers can decide with full information:

- **x86_64-v3 / AVX2 only, no ARM64:** the pinned Infinity image `infiniflow/infinity:v0.7.5-x64-v3` (upstream RAGFlow v1.1.0's own pin) is `linux/amd64`-only and needs an AVX2-capable (x86_64-v3) CPU; ARM64 hosts and pre-AVX2 x86_64 CPUs cannot run this stack (see Platform requirement above).
- **Heavy multi-service stack:** six containers (`ragflow`, `infinity`, `mysql`, `minio`, `kvrocks`, `nats`). Upstream recommends a host with at least 12 GB RAM for the full Go stack; the small 4 GB laptop trial environment was satisfied by selecting the lighter Infinity engine instead of upstream's default Elasticsearch (also avoiding Elasticsearch's host `vm.max_map_count=262144` sysctl requirement). For production, size the host generously.
- **Alternate document engine:** `DOC_ENGINE=infinity` (an officially documented upstream option and the repository's identified primary image) rather than default `elasticsearch`; switching engines later requires reindexing.
- **External API keys for full functionality:** document parsing, embeddings, and chat need model provider credentials supplied in the UI; deploy-only login and core knowledge-base creation work without them, but document indexing does not produce embeddings until a model is configured.
- **No host mounts or build-from-source:** upstream host bind mounts for configuration and init scripts were replaced with generated content in named volumes (see above).
- **Not all upstream profiles are deployed:** see Excluded services.

## Excluded services

Official `docker/docker-compose-base.yml` defines optional profile-gated services; only the default-path dependencies for the Infinity + MySQL deployment are included. Each excluded service and its feature loss:

- `es01` — Elasticsearch doc engine; replaced by `infinity`, so Elasticsearch full-text/vector indexing is not available.
- `opensearch39` — alternate OpenSearch doc engine; OpenSearch backend is absent.
- `serenedb` — alternate SereneDB doc engine; SereneDB backend is absent.
- `oceanbase` — alternate OceanBase doc engine; OceanBase backend is absent.
- `seekdb` — alternate SeekDB doc engine; SeekDB backend is absent.
- `opengauss` — alternate openGauss DataVec doc engine; openGauss backend is absent.
- `vastbase` — alternate Vastbase doc engine; Vastbase backend is absent.
- `kibana` — Elasticsearch Kibana UI; absent.
- `clickhouse` — optional ClickHouse analytics backend; ClickHouse storage/queries are absent.
- `jaeger` — optional Jaeger tracing; distributed tracing UI is absent.
- `tei-cpu` — optional local CPU text-embeddings-inference service (21–25 GB RAM model); local embedding inference is absent, use an external embedding provider.
- `tei-gpu` — optional GPU text-embeddings-inference service; GPU local inference is absent.
- `sandbox-executor-manager` — optional sandboxed code executor requiring privileged mode and `/var/run/docker.sock`; sandboxed tool code execution is unavailable.

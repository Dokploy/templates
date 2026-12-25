# Utilvo PDF-to-Markdown Server (Dokploy Template)

Self-hosted, CPU-only, RAM-only PDF-to-Markdown and heading-aware RAG chunking microservice with built-in Web UI, REST API (`/api/v1/convert`, `/api/v1/chunk`), and OpenAPI 3.1 spec (`/openapi.json`).

## Features

- Reconstructs H1/H2/H3 heading hierarchy, GFM tables, and fenced monospace code blocks from text-layer PDFs.
- Strips repeated running headers and footers across multi-page documents.
- Generates token-bounded overlapping RAG chunks with `headingPath` and `pageRange` metadata for Ollama, Open WebUI, and n8n.
- Processes PDFs strictly in memory with zero temporary disk writes.

## Configuration

- `MAX_FILE_SIZE_MB`: Maximum upload payload size in MB (default `50`).
- `API_KEY`: Optional Bearer token enforced on `/api/v1/*` endpoints when non-empty.
- `CORS_ORIGIN`: Allowed CORS origin header (default `*`).

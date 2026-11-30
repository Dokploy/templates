# Unstructured

Runs the [Unstructured](https://unstructured.io) API server — the
open-source ETL tool from
[Unstructured-IO/unstructured](https://github.com/Unstructured-IO/unstructured)
(Apache-2.0) that converts complex documents (PDF, HTML, Word, Excel,
PowerPoint, email, images and 50+ other file types) into clean, structured
JSON elements for language-model pipelines. The template deploys the
official `quay.io/unstructured-io/unstructured-api` image as a single
service; the API listens on port 8000 internally and is exposed on your
Dokploy domain.

This is an **API-only service — there is no web UI and no login**. You use
it by sending HTTP requests:

- **Health check:** `GET /healthcheck` returns
  `HEALTHCHECK STATUS: EVERYTHING OK!` when the server is up.
- **Parse a document:** `POST /general/v0/general` as
  `multipart/form-data` with one or more files in the `files` field:

  ```bash
  curl -X POST https://your-domain/general/v0/general \
    -F "files=@document.pdf" \
    -F "strategy=auto"
  ```

  The response is a JSON array of document elements (titles, narrative
  text, tables, lists, …) ready for chunking, embedding and RAG pipelines.

Tested on Dokploy: deployed live and verified — the container started
cleanly and `GET /healthcheck` answered `EVERYTHING OK` over HTTPS on the
Dokploy domain.

## First run

Nothing to configure. Deploy, wait for the (large, multi-GB) image to pull
and the container to start, then call `/healthcheck` and start posting
documents. The service is stateless — parsed results are returned in the
response, nothing is stored, so the template needs no volumes.

## Security note

**The API has no authentication by default — anyone who can reach your
domain can submit documents for parsing.** Keep the instance on a private
network or behind your own access controls (VPN, IP allow-list, reverse
proxy auth) unless you deliberately want a public parsing endpoint.

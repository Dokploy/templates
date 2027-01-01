# Whisper ASR Webservice

Self-hosted speech recognition, translation, and language identification based on OpenAI Whisper, with an interactive Swagger UI at `/docs` and an OpenAI-compatible API at `/v1`.

## First Run

The `faster_whisper` engine with the `base` model runs on CPU and downloads the model from Hugging Face on first use into the `whisper-asr-webservice-cache` volume mounted at `/root/.cache`. Allow a few minutes for the model download and first transcription. Subsequent boots reuse the cached model.

Change `ASR_ENGINE`, `ASR_MODEL`, or `ASR_DEVICE` in `docker-compose.yml` to select another engine, model size, or device (see the [configuration reference](https://ahmetoner.github.io/whisper-asr-webservice/environmental-variables/)). The GPU image tag `v2.0.1-gpu` requires the NVIDIA Container Toolkit on the host.

## Auth

API endpoints require a generated `API_KEY`. Dokploy writes that value at deploy time; copy it from the Environment tab. Clients send it in the `X-API-Key` header (or as `Authorization: Bearer <key>`). The Swagger UI at `/docs` and `/health` stay reachable without the key. Access is gated by the API key, not by a browser account.

## Credentials

The generated `API_KEY` is in the Environment tab. Send it as the `X-API-Key` header on API requests.

`HF_TOKEN` is unset. It is a Hugging Face download token for WhisperX diarization, not client API authentication. Set it in the Environment tab only if you switch `ASR_ENGINE` to `whisperx` and need diarization.

## Excluded services

None. The upstream compose file has a single service, `whisper-asr-webservice`. The upstream development bind mount `./app:/app/app` is omitted because the published image already contains the application.

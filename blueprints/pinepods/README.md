# PinePods

Runs [PinePods](https://github.com/madeofpendletonwool/PinePods) in the official **one-container SQLite** layout (`madeofpendletonwool/pinepods:0.9.3`). SQLite and in-process cache suit a household instance; PostgreSQL and Valkey are documented upstream for heavier multi-user installs.

## First run

1. Open the assigned domain on port 8040 (Traefik routes HTTP to the container).
2. On a fresh volume, PinePods prompts you to **create the first admin account** (username and password you choose). The template does not ship a default password.
3. After setup, sign in with that account. RSS and share links use `HOSTNAME`, which is set to `http://<your-domain>` from the Environment tab.

## Secrets and data

- `pinepods-data` holds the SQLite database (`pinepods.db`).
- `pinepods-downloads` stores downloaded episodes.
- `pinepods-backups` stores backup exports.

All three volumes survive redeploys.

## Domain changes

This template sets `HOSTNAME` to `http://<your-domain>` from the Environment tab (`template.toml` → `HOSTNAME`). When changing the domain in Dokploy, update `HOSTNAME` to match the new public URL (including `http://` or `https://`), then redeploy so RSS links and callbacks stay correct.

## Excluded services

This template uses the upstream **docker-compose-sqlite** stack only (single `pinepods` service). The production **PostgreSQL + Valkey** compose files (`db`, `valkey`, optional `pinepods-ai`) are not included; add them manually if you outgrow SQLite.
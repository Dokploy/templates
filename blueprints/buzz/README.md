# Buzz

Runs the [Buzz](https://buzz.xyz) relay from Block - Buzz is a
self-hostable team communication platform built on the Nostr
protocol: channels, threads and media for a private team, accessed
from the Buzz desktop and mobile clients, with all data on your own
infrastructure. The template deploys the official
`ghcr.io/block/buzz:0.3.0` relay image with Postgres 17, Redis 7 and
an S3-compatible object store sidecars.

A note on the object store: the upstream `minio/minio` images are no
longer published, so - exactly as in the verified trial - the
template uses the maintained MinIO builds from pgsty
(`pgsty/silo` server and `pgsty/mc` client, both pinned by digest)
to provide the S3 endpoint Buzz needs for media.

Tested on Dokploy: deployed live and verified - the root of the
Dokploy domain answered the relay's NIP-11 information document
(name "Buzz Relay") and the relay passed its readiness checks with
all sidecars healthy.

## First run - set your owner key

The relay has no web UI; the workspace lives in the Buzz desktop /
mobile apps, which connect to `wss://<your-domain>`.

Ownership is controlled by a Nostr keypair that **you** generate
(keep the private key in your Buzz client - never paste it into the
template):

1. In Dokploy, set the `RELAY_OWNER_PUBKEY` template variable to
   your Nostr **public** key (hex format).
2. Redeploy, then connect your client to the relay - your key is
   the relay owner. The relay requires membership, so it stays
   private to your team.

## Secrets & data

The relay's own private key, the git-hook HMAC secret and the
Postgres / Redis / S3 credentials are generated automatically at
deploy time (see `template.toml`) - you never type or store them
yourself. Data lives in the `buzz-git-data`, `buzz-postgres-data`,
`buzz-redis-data` and `buzz-minio-data` volumes and survives
redeploys.

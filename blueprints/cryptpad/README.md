# CryptPad

Runs [CryptPad](https://github.com/cryptpad/cryptpad) `version-2026.10.2` —
an end-to-end encrypted collaborative office suite — on port 3000, data in
named volumes (blob/block/customize/data/datastore/config).

## Two domains (required)

CryptPad's security model needs a second, separate origin for sandboxed
document content. The template creates the main domain plus a
`sandbox-<domain>` domain, both pointing at the same service; both need
valid HTTPS. Do not collapse them into one origin.

## Authentication

**Open registration**: anyone reaching the main domain can register an
account. Register your own account first, then restrict registration /
set admin keys in the CryptPad config (see upstream admin docs) before
sharing the URL.

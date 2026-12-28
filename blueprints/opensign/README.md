# OpenSign

Runs [OpenSign](https://github.com/OpenSignLabs/OpenSign) — open-source
e-signatures — as upstream's client + Parse server + MongoDB 6, fronted
by a small Caddy ingress on port 3001 that routes `/api/*` to the server
and everything else to the client (upstream's own topology). Upstream
publishes only the rolling `main` image tag, so that is what is pinned
here; generated `MASTER_KEY` and MongoDB password are in the stack
environment.

## Authentication / setup required

**Open signup**: anyone reaching the domain can register — create your
account first. Email is NOT configured (placeholder Mailgun values so
the server starts): set real Mailgun or SMTP values in the stack
environment before inviting signers, or signature-request emails will
not be sent.

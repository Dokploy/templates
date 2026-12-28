# Hatchet

Runs [Hatchet](https://hatchet.run) — an open-source orchestration engine
for background tasks, AI agents and durable workflows. It runs your
background jobs at scale on a high-throughput, fault-tolerant queue, with
retries, cron schedules, event-driven triggers and durable execution. The
template deploys the official `hatchet-lite` image (engine + API +
dashboard in one container) with its own PostgreSQL database, and exposes
the dashboard on your Dokploy domain (the app listens on port 8888
internally).

Tested on Dokploy: deployed live and verified — signed in with the seeded
admin account, the overview dashboard loaded over HTTPS on the Dokploy
domain, and the "Run your first task" onboarding opened.

## First run

1. Open your domain and sign in with the hatchet-lite seeded administrator
   account: `admin@example.com` / `Admin123!!`.
2. **Change the admin password immediately** — the seed credentials are
   public defaults.
3. Follow the in-app onboarding to connect a worker (Python, TypeScript
   or Go SDK) and run your first task.

## Notes

- **Cookie domain is wired automatically.** hatchet-lite refuses to boot
  without `SERVER_AUTH_COOKIE_DOMAIN` (it exits with "cookie domain is
  required"), so the template sets it from your Dokploy domain — no manual
  step is needed.
- **gRPC is not exposed publicly.** Workers talk to Hatchet over gRPC
  (port 7077). This template exposes only the dashboard/API on your
  domain; run workers on the same private network as the server, or
  arrange a separate gRPC endpoint if your workers live elsewhere.

## Secrets & data

The PostgreSQL password is generated automatically at deploy time (see
`template.toml`) — you never type or store it yourself. All Hatchet state
lives in PostgreSQL, stored in the `hatchet-data` volume, which survives
redeploys.

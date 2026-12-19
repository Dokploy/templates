# Paisa

Runs [Paisa](https://github.com/ananthakumaran/paisa) `v0.8.1` — a personal
finance manager built on the plain-text [ledger](https://ledger-cli.org/)
accounting format. Your transactions live in plain-text journal files
(`main.ledger` and friends) configured by `paisa.yaml`; Paisa reads them and
builds dashboards, budgets, account balances and investment reports in the
web UI on port 7500. The default image bundles the `ledger` CLI (hledger and
beancount variants exist upstream as separate image tags).

## ⚠️ No login — read before deploying

**Paisa has no built-in authentication.** Anyone who can reach the domain can
see and edit your complete financial history. Do not expose this template on
the public internet without putting an authenticating reverse proxy, VPN or
equivalent access control in front of it. The template is intended for a
private network or a protected domain.

## First run

1. Deploy and open the domain. On first start Paisa initialises its data
   directory (`paisa.yaml` + journal files) inside the `paisa-data` volume.
2. Follow the in-app tutorial / configuration editor to set your currency,
   accounts and journal, then import transactions (CSV/Excel/PDF bank
   statement import is supported) or edit the ledger files directly.

## Data

Everything — `paisa.yaml`, `*.ledger` journal files and the derived
`paisa.db` cache — lives in the `paisa-data` volume mounted at
`/root/Documents/paisa` and survives redeploys. Back up that volume (the
plain-text ledger files are the source of truth; the database is a cache
rebuilt from them).

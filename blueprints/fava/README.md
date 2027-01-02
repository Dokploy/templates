# Fava

Web interface for Beancount double-entry accounting with charts and reports.

No login - anyone who can open the domain can see the ledger, so only expose it where that is acceptable.

On first start a small sample ledger is seeded into the data volume (only if `main.beancount` does not exist yet, so your own file is never overwritten). Replace `main.beancount` in the data volume with your own Beancount file to use your real ledger.

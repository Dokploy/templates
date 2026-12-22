# Endurain

Endurain fitness tracker with PostgreSQL 18. `ENDURAIN_HOST` is set to your Dokploy domain exactly (login fails if the browsed URL differs). Database password, `SECRET_KEY` and `FERNET_KEY` are generated per deployment — keep them with your backups.

## First sign-in — setup token in the container log

A new installation has no account and no default password. On first start Endurain prints a one-time setup token to its container log (log entry "First-run onboarding required", field `setup_token`; in Dokploy, open the endurain service logs and search for `setup_token`). Open the site, enter that token, and create the first administrator (password at least 15 characters). The token is valid for 24 hours; restarting the container prints a new one.

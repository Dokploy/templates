# Wealthfolio

Runs [Wealthfolio](https://github.com/wealthfolio/wealthfolio) `3.13.1` — a
private investment / net-worth / spending tracker — web UI on port 8088,
data in the `wealthfolio-data` volume.

## Authentication — action required

Wealthfolio only accepts an **Argon2id password hash**, never a plain
password, so the template cannot generate a login for you. It therefore
ships with `WF_AUTH_REQUIRED=false`: **anyone who can reach the domain has
full access — no login.** Before putting real data in it, generate a hash
(`printf 'your-password' | argon2 yoursalt16chars! -id -e`), set
`WF_AUTH_PASSWORD_HASH` to it and `WF_AUTH_REQUIRED=true` in the stack
environment, then redeploy. `WF_SECRET_KEY` is generated for you; keep it
stable, it encrypts saved secrets.

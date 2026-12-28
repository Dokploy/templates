# Password Pusher

Runs [Password Pusher](https://pwpush.com/) - securely share
passwords and other sensitive data through links that expire after a
number of views or days. The template deploys the official image
(`pglombardo/pwpush:2.20.0`) with SQLite storage. The database path
must be `/opt/PasswordPusher/db` (capital P) and the app listens on
port 5100 - both are set correctly in this template.

Tested on Dokploy: deployed live and verified - the First Run Setup
page loaded over HTTPS on its Dokploy domain, the boot code from the
container logs unlocked it, the admin account was created and the
main push interface opened normally.

## First run

1. Open the domain - you are redirected to the First Run Setup page.
2. The page asks for a **Boot Code**: open this service's container
   logs in Dokploy and copy the `Boot Code: ...` value printed at
   startup.
3. Enter the code, create the admin account, and start pushing
   secrets.

## Secrets & data

The Rails `SECRET_KEY_BASE` is generated automatically at deploy
time (see `template.toml`). The SQLite database lives in the
`pwpush-db` volume (mounted at `/opt/PasswordPusher/db`) and
survives redeploys.

# WriteFreely

A minimalist, Markdown-first blogging platform. Deploy, open the assigned domain, and register the first account — an init service writes `config.ini`, initializes the SQLite database and generates the encryption keys automatically, so no SSH setup is needed.

## First account

Registration is open by default (`open_registration = true`) so you can create your account from the landing page ("Sign up" / register) right after deploying. The first registered account should be yours.

**Close registration afterwards** if this is a personal instance: sign in, open the admin dashboard, and turn off open registration (or set `open_registration = false` in `/data/config.ini` on the `writefreely-data` volume and redeploy). Until you do, anyone who can reach the domain can create an account.

## Notes

- Data (SQLite database, `config.ini`, and the `keys/` directory) lives in the `writefreely-data` volume at `/data`. Back it up as a whole — losing the keys makes sessions and stored subscriber addresses unreadable.
- Federation (ActivityPub) is disabled by default (`federation = false` in the generated config). Enable it in `/data/config.ini` if you want your blogs to federate.
- The generated config pins `host` to the domain assigned at first deploy. If you later change the domain, update `host` in `/data/config.ini` to match.

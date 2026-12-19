# Livebook

Runs [Livebook](https://github.com/livebook-dev/livebook) `0.19.10` — interactive and collaborative Elixir notebooks for code and data workflows, built on Phoenix LiveView by Dashbit.

## First run

1. Deploy and open the domain.
2. Log in with the generated `admin_password` shown in the template environment (minimum 12 characters; there is no username).
3. Create a notebook and save it under `/data` so it persists.

## Security

Anyone who can log in to Livebook can execute arbitrary code inside the container and read its files. Keep the generated password private and do not expose this template without authentication in front of it beyond the built-in password.

## Data

Notebooks, settings and secrets live in the `livebook-data` volume mounted at `/data`. Back up that volume; the generated `secret_key_base` signs sessions, so keep it stable across redeploys to stay logged in.

# ejabberd

Runs [ejabberd](https://github.com/processone/ejabberd) `26.09` — a robust, scalable realtime platform built on Erlang/OTP: an XMPP instant messaging server that also includes an MQTT broker and SIP service, with a web admin console.

## First run

1. Deploy and open the domain — it serves the web admin console.
2. Log in as `admin@<your-domain>` with the generated `admin_password` shown in the template environment. That account is registered automatically on first start and granted admin privileges; your XMPP domain is the same host name.
3. XMPP clients connect on port `5222` and the classic admin/API endpoints live on `5280` inside the stack; publish those ports on the host if you need client or federation access from outside.

## Data

The Mnesia database lives in the `ejabberd-database` volume (`/opt/ejabberd/database`), logs in `ejabberd-logs` and uploaded files in `ejabberd-upload`. Back up the database and upload volumes.

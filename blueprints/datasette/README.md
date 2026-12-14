# Datasette

Publish SQLite databases as an explorable web app with a JSON API.

No login or setup: open the assigned domain and the Datasette interface loads with an in-memory demo database (`--memory`). The demo data is not persisted. For real use, add a volume with your SQLite files to the compose service and change the command to serve those files instead of `--memory`. Note that Datasette has no built-in login in this setup, so anyone who can open the domain can explore the data you publish.

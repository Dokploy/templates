# Parca

Runs [Parca](https://github.com/parca-dev/parca) `v0.30.1` — continuous
profiling server with web UI and API on port 7070. Profile data is stored
in the `parca-data` volume.

## No login — read before deploying

Parca has no built-in authentication: anyone who can reach the domain can
view profiles and write to its API. Keep the domain private (VPN /
authenticating proxy). Send profiles with the Parca Agent or any pprof
client pointed at this server.

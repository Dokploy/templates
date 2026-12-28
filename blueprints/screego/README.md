# Screego

Runs [Screego](https://github.com/screego/server) `1.12.6` — browser
screen sharing over WebRTC — on port 5050.

## No login by default — read before deploying

This template runs with `SCREEGO_AUTH_MODE=none`: **anyone who can reach
the domain can create a room and share their screen.** Screego accounts
live in a users file of bcrypt hashes (generated with `screego hash`),
which cannot be created from a generated template password, so to require
login mount a users file, set `SCREEGO_USERS_FILE` to its path and
`SCREEGO_AUTH_MODE=all` in the stack environment, then redeploy. Until
then, keep the domain private (VPN / authenticating proxy).

## TURN / UDP — read before deploying

Screego includes a TURN relay for NAT traversal, which needs UDP/TCP
3478 and a UDP relay port range reachable from browsers, plus
`SCREEGO_EXTERNAL_IP` set to an address browsers can reach (this template
uses `dns:<your domain>`). Dokploy domains only proxy HTTP, so for
reliable sharing across NATs publish the TURN ports on the host (or use
host networking) per the upstream Docker guide; direct WebRTC may work
without it on the same network.

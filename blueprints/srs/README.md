# SRS

Runs [SRS](https://github.com/ossrs/srs) `v6.0-r4` (Simple Realtime Server)
with its default Docker configuration: RTMP ingest on 1935, HTTP API/console
on 1985, and the HTTP server (HLS, HTTP-FLV, built-in console and test
players) on 8080, which is the port this template's domain points at.

Publish with OBS to `rtmp://<host>/live` with a stream key, then play
`https://<your-domain>/live/<key>.m3u8` (HLS) or `.flv` (HTTP-FLV), or open
the console/players from the domain root.

## No login — read before deploying

**SRS has no built-in authentication.** Anyone who can reach the domain can
watch streams and use the console/API, and anyone who can reach the RTMP port
can publish. Keep it private or put access control in front, and restrict
publishing per the upstream documentation before production use.

## Ports note

Only the web console (8080) is routed through the Dokploy domain. RTMP
(1935), the API (1985), WebRTC (UDP 8000) and SRT (UDP 10080) need their own
published ports / firewall rules if you use those protocols from outside.

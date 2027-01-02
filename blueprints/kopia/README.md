# Kopia

Runs [Kopia](https://github.com/kopia/kopia) `0.23.1` in server mode with
the web UI on port 51515. Log in as `admin` with the generated server
password from the stack environment. On first start, create a repository
in the UI (for example a local directory at `/repository`) using the
generated repository password (`KOPIA_PASSWORD`) — keep a copy of that
password somewhere safe, without it the repository cannot be read.

Back up data mounted under `/data`. The server runs with `--insecure`
(plain HTTP) because Dokploy's domain terminates TLS in front of it; do
not expose port 51515 directly.

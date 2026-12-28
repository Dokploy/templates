# Atlantis

Runs [Atlantis](https://github.com/runatlantis/atlantis) `v0.50.0` —
Terraform PR automation — with the web UI (locks/logs) on port 4141,
protected by basic auth: user `admin`, generated `web_password` from the
stack environment. Data (clones, locks, downloaded Terraform) persists in
the `atlantis-data` volume; the image bundles no Terraform, so
`ATLANTIS_DEFAULT_TF_VERSION` is downloaded on first start.

## VCS setup required — read before deploying

The generated GitHub user/token and the `github.com/example/*` allowlist
are placeholders that only let the server start. Before use, set
`ATLANTIS_GH_USER`, `ATLANTIS_GH_TOKEN` and `ATLANTIS_REPO_ALLOWLIST` in
the stack environment to a real bot account/token and your repositories,
add a webhook on those repos pointing at `https://<your domain>/events`
with the generated webhook secret, then redeploy. Atlantis executes
Terraform from pull requests — never widen the allowlist beyond repos
you trust.

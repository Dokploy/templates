# RStudio

RStudio Server from the Rocker project's `rocker/rstudio` image (tag = R version, here R 4.6.2; community-maintained image, not a Posit-official one). The `rstudio` user's home directory persists in a named volume. A small Caddy sidecar forwards `X-Forwarded-Proto: https` (and rewrites absolute http redirect locations) so sign-in redirects stay https behind Dokploy's proxy.

## Authentication — generated password; logged-in user can run code

Log in as **`rstudio`** with the generated password (stack environment `admin_password`). **Anyone who logs in gets R code execution and a shell inside the container** — that is what RStudio Server is. Treat the password like a server login, keep the instance private where possible, and do not share it. `ROOT=false` keeps sudo disabled for the login user.

## Caveats

- R packages installed into the home volume persist; system packages installed as root do not (no root/sudo by design here).
- The image is large (~1-2 GB) and R sessions can use substantial RAM.

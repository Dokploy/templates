# Rclone

Runs [Rclone](https://github.com/rclone/rclone) `1.76.0` with its embedded
web GUI (`rclone gui`, since v1.74). Open the domain, log in as `admin` with
the generated password from the stack environment, then add your cloud
storage remotes in the GUI. Config persists in the `rclone-config` volume
(`/config`), files in `rclone-data` (`/data`).

The GUI and the rclone remote-control (rc) API listen on separate ports
(5572 and 5573) and the browser calls the API directly, so a small Caddy
proxy service fronts both on the single template domain: `/api/*` goes to
the rc API, everything else to the GUI, and `/login` redirects to
`/login?url=/api` so the GUI knows where its API is. Without this the GUI
shows "URL is not configured" and cannot connect.

Remotes that use OAuth need a token
generated with `rclone authorize` on a machine with a browser.

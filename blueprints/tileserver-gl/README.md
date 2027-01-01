# TileServer GL

TileServer GL serves vector and raster map tiles with GL styles and includes a browser-based viewer on port 8080.

## First Run

On first boot with an empty `/data` volume and with `TILESERVER_GL_FILE` unset, the upstream image downloads the official `zurich_switzerland.mbtiles` demo dataset from the project's GitHub release and automatically generates a preview style. The Mbtiles file is stored on the `tileserver-gl-data` named volume, so subsequent boots serve the same data without re-downloading.

## Using your own data

Leave `TILESERVER_GL_FILE` empty to keep the Zurich demo dataset. To serve your own map, set `TILESERVER_GL_FILE` in the Environment tab to a local path under `/data`, or to an `http(s)://` or `s3://` URL of a `.mbtiles` or `.pmtiles` file. Upstream accepts that value as `--file` ([docs](https://github.com/maptiler/tileserver-gl/blob/master/src/main.js)). Redeploy after changing it.

You can also place a `.mbtiles` or `.pmtiles` file and optional `config.json` in the `tileserver-gl-data` volume. See the [usage docs](https://tileserver.readthedocs.io/en/latest/usage.html).

## Auth

TileServer GL has no login or authentication; the viewer and tile endpoints are open to anyone who can reach the domain. `TILESERVER_GL_ALLOWED_HOSTS` is set to the deployment's domain to restrict generated absolute URLs and mitigate host header poisoning as recommended in the upstream README.

If you change the domain after deploy, update `TILESERVER_GL_ALLOWED_HOSTS` to the new host. Leaving the old value makes the server emit path-only URLs.

## Credentials

None. No credentials are generated or required.

## Excluded services

None. The upstream repository does not ship a compose stack; this template uses the single official `maptiler/tileserver-gl` image documented in the README.

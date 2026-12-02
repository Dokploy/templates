# Martin

Runs [Martin](https://maplibre.org/martin/), the tile server from the
MapLibre project: it generates and serves vector tiles (MVT) from
PostGIS databases in real time and ships a web dashboard with a
catalog of tile sources, styles, fonts and sprites. The template
deploys the official `ghcr.io/maplibre/martin:1.16.1` image with a
PostGIS 16 sidecar (`postgis/postgis:16-3.4-alpine`).

Tested on Dokploy: deployed live and verified - the dashboard and
`/catalog` answered on the Dokploy domain with the PostGIS sources
auto-discovered, and `/health` reported OK.

## First run

There is no login - open the domain and the Martin dashboard shows
the tile sources catalog. Martin auto-discovers the tables of the
bundled PostGIS database and serves each one as a tile source. To
serve your own database instead, point the `DATABASE_URL` environment
variable of the `martin` service at your PostGIS instance and
redeploy.

## Secrets & data

The PostGIS password is generated automatically at deploy time (see
`template.toml`) and shared by PostGIS and Martin's connection URL -
you never type or store it yourself. Database files live in the
`martin-pgdata` volume and survive redeploys.

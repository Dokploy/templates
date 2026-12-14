# Redis Insight

Runs [Redis Insight](https://redis.io/insight/) - the official visual
GUI for Redis, by Redis. Browse and edit keys, run commands in the
built-in CLI, profile queries and monitor your Redis databases from
the browser. The template deploys the official `redis/redisinsight`
image, pinned to the trialled version.

Tested on Dokploy: deployed live and verified - the web UI (v3.10.2)
loaded over HTTPS on the Dokploy domain and the Add Database flow was
opened and exercised.

## First run

There is no account and no login - the UI opens directly. Click
**Add Redis database** (or "Connect existing database") and point it
at any Redis instance it can reach, e.g. `redis://default@host:6379`.

Note: because there is no authentication on the UI itself, only expose
this template on domains you control access to.

## Data

Connections and preferences are stored in the `redisinsight-data`
volume and survive redeploys.

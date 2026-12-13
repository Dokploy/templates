## First login

1. Enable HTTPS for the domain assigned by Dokploy before signing in.
2. Open the service's **Environment** tab in Dokploy and copy `N9E_INITIAL_PASSWORD`.
3. Open Nightingale and sign in as `root`. Change the password in your profile.

The initial password is used only when creating a new database. Changing it in Dokploy later will not reset your password.

## Create your first alert

Connect a data source such as Prometheus, then [create your first alert rule](https://n9e.io/docs/alerting/first-rule). For example, use `up == 0` to detect a failed Prometheus scrape.

## Storage and upgrades

This template runs a single instance with SQLite and an [embedded time-series database](https://n9e.io/docs/install/embedded-tsdb). Both use the volume mounted at `/app/data`. Keep one replica and back up the volume before upgrading.

# Reactive Resume

This blueprint deploys Reactive Resume v6 with PostgreSQL 19 and private RustFS S3 storage. It generates the database password, authentication secret, and RustFS credentials through Dokploy. The `rustfs_create_bucket` service creates the `default` bucket if needed and exits successfully; the application waits for that service and the database before starting. No separate Chrome service or public storage route is required.

## New deployments

Deploy the blueprint in Dokploy and open its generated HTTPS domain. RustFS is reachable only within the Compose network. The app serves uploaded files through its own URL. Keep `AUTH_SECRET` and the database and storage credentials unchanged across redeployments.

Email delivery is optional. To enable it, add `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS`, and, if needed, `SMTP_PORT` and `SMTP_SECURE` to both the Dokploy environment and the app's Compose environment. `SMTP_FROM` is already configured; use a sender allowed by your SMTP provider.

## Upgrading an existing deployment

This blueprint is intended for fresh installations, not automatic in-place migration from the old v4 template.

- Back up the database and MinIO objects before updating. The new `postgres19_data` and `rustfs_data` volumes are separate from the old `postgres_data` and `minio_data` volumes. Do not remove the old volumes or use `docker compose down -v` during migration.
- PostgreSQL 19 uses `/var/lib/postgresql` as its volume mount. Do not start PostgreSQL 19 against PostgreSQL 16 data files. Use a supported database migration method (such as a logical dump/restore or `pg_upgrade`) where appropriate for the source and target app versions.
- For a v4 installation, follow the [v4 to v5 migration guide](https://docs.rxresu.me/self-hosting/migration) and then the [v5 to v6 upgrade guide](https://docs.rxresu.me/self-hosting/upgrading-to-v6). A database engine upgrade alone does not convert the v4 application schema.
- Switching from MinIO to RustFS does not migrate uploaded objects. Use an S3-compatible client to copy the needed objects to the private `default` bucket, following the application migration guide for any storage or URL changes. Verify that uploads and resumes still work before decommissioning MinIO.
- When updating an existing Dokploy service, set `AUTH_SECRET` and the RustFS credentials explicitly in its environment. Update its domain mapping from `app` to `reactive-resume` on port 3000 and remove the old `/default` route to MinIO. Preserve an existing v5/v6 `AUTH_SECRET` rather than generating a new one for that instance.

See the [Reactive Resume environment reference](https://docs.rxresu.me/self-hosting/environment-variables) for additional configuration.

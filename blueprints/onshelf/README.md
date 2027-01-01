# OnShelf

Runs [OnShelf](https://github.com/jduncan-rva/onshelf) `v2026.12.28-d0d7404`, a
home library and reading tracker. It is one container on port 8089 that keeps
its SQLite databases and book covers in the `onshelf-data` volume.

## First run

Open the domain right after deploying and create the admin account. OnShelf has
no default login, so the first visitor to the page becomes the admin.

## HTTPS

Phone browsers only allow the barcode camera and the offline check over HTTPS.
Turn on HTTPS for the domain in Dokploy, set `ONSHELF_COOKIE_SECURE=1` in the
environment and redeploy. Leave it at `0` while the domain is on plain HTTP,
otherwise the browser drops the session cookie and you cannot stay logged in.

## More settings

Compose only passes on the variables listed in `docker-compose.yml`. To use
single sign-on, a Google Books key or another setting from the
[configuration reference](https://onshelf.cc/docs/reference/), add the variable
to `environment` there as well.

## Automatic backups

Dokploy's volume backups do the whole job, so you need no script and no
`onshelf backup`. Dokploy stops OnShelf, archives the volume, starts OnShelf
again, uploads the archive to S3, deletes the local copy and removes old
backups from S3. The volume holds all databases and the book covers.

1. Add an S3 destination in the Dokploy settings if you have none yet.
2. Open the **Volume Backups** tab of this service and create a backup:
   - Service: `onshelf`
   - Volume: the one ending in `onshelf-data`, usually `<app name>_onshelf-data`
   - Schedule: for example `0 4 * * *`, every night at 4
   - Keep: for example `14`. If you leave it empty, Dokploy keeps all backups.
   - **Stop service during backup**: on. SQLite writes to several files, and a
     copy taken while OnShelf runs can be corrupt. OnShelf is down for a few
     seconds, longer with many covers.
3. Click **Run now** once and check that the file is in your bucket.
4. Store `ONSHELF_MASTER_KEY_BASE64` in a password manager. It is not in the
   volume. Without it a restored library works, but you have to enter saved
   credentials such as Audiobookshelf tokens and AI provider keys again.

### Restore

Dokploy only restores into a volume that no container uses, not even a stopped
one. On the server, remove the container and the volume. This deletes the
current library, so run a backup first if it still works.

```bash
VOLUME=<app name>_onshelf-data
docker rm -f $(docker ps -aq --filter volume=$VOLUME)
docker volume rm $VOLUME
```

Then restore the backup file in the **Volume Backups** tab with the same volume
name, and deploy the service again.

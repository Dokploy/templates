# LinkAce

A self-hosted bookmark archive with link monitoring and archiving.

On first visit the setup wizard creates the admin account - do this immediately after deploying. The database password and app key are generated at deploy time; you do not need to set them.

`APP_URL` (and `TRUSTED_HOSTS`) must match the public URL/domain exactly, otherwise LinkAce returns 400 Bad Request. If you change the domain later, update the `app_url` and `trusted_hosts` environment variables to match.

# Ech0

[Ech0](https://github.com/lin-snow/Ech0) (AGPL-3.0) is a lightweight microblog/timeline. Data and uploads live in the `ech0-data` volume (`/app/data`).

## Warning: claim the owner account immediately

There is no default account: **the first visitor to a fresh instance creates the Owner/admin account**. Open the domain and initialize it right after deploying, before sharing the link. Registration is seeded closed (`ECH0_SETTING_ALLOW_REGISTER=false`); you can change it later in the admin panel. The public timeline and RSS feed are readable without login.

## Updating

Image pinned to `sn0wl1n/ech0:v6.1.0`, the version tested. Change the tag and redeploy to update.

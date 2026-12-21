# PiGallery2

A fast self-hosted photo gallery that serves images and videos from a folder.

## First login

- Default login: **admin / admin**
- **Change the password immediately after your first login** (Settings > Users).
- Add your photos and videos to the `pigallery2-images` volume (mounted read-only at `/app/data/images`); PiGallery2 indexes them from there.
- Configuration, the database and thumbnails/cache live in the `pigallery2-config`, `pigallery2-db` and `pigallery2-tmp` volumes.

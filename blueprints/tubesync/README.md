# TubeSync

Runs [TubeSync](https://github.com/meeb/tubesync) `v0.19.4` — a PVR for YouTube, like Sonarr but for channels and playlists, with a built-in download client. Add a source and TubeSync indexes it on a schedule and downloads new media into a media-server-friendly folder layout.

## First run

1. Deploy and open the domain. Basic auth is enabled: log in as `admin` with the generated `admin_password` shown in the template environment.
2. Add a source (channel or playlist URL), choose the indexing interval and quality, and save.

## Data

Configuration, thumbnails, cache and the SQLite database live in the `tubesync-config` volume at `/config`; downloaded media lands in the `tubesync-downloads` volume at `/downloads` (with `video` and `audio` subdirectories). Downloads can grow quickly — watch the volume size and set quality caps per source.

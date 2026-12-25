# RomM

RomM 5.5.2 (`rommapp/romm:5.5.2`) with MariaDB 11.8. The image bundles the web UI, API, workers, nginx and an embedded Valkey. `ROMM_BASE_URL` is set from the deployment domain and secure session cookies are on, so links stay https behind Dokploy's proxy. Hasheous metadata is enabled (no API key needed); IGDB/ScreenScraper keys are optional and not set. Game files live in the `romm-library` volume (`/romm/library`, with `roms/` per platform), saves in `romm-assets`, `config.yml` in `romm-config`.

## Authentication — first visitor creates the admin

On first start RomM shows a setup wizard: **the first visitor creates the administrator account**. Complete it immediately after deploying, before sharing the URL. There is no default credential. `ROMM_AUTH_SECRET_KEY` is generated per deployment; keep it stable or sessions/invite links break.

## Caveats

- No ROMs are included; upload or mount your own library into `/romm/library`.
- Changing the domain later requires updating `ROMM_BASE_URL` and restarting.

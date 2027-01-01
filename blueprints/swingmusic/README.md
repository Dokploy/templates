# SwingMusic

[SwingMusic](https://github.com/swingmx/swingmusic) (AGPL-3.0) streams your own music library through a web player. Settings and the library database live in the `swingmusic-config` volume (`/config`); put your audio files in the `swingmusic-music` volume (`/music`) and set the root directory to `/music` in the setup wizard.

## Warning: create your account immediately

There is no pre-created account in this template: **the first visitor creates the admin account** in the setup wizard. Open the domain and finish setup right after deploying, before sharing the link - whoever completes the wizard first owns the instance.

## Updating

Image pinned to `ghcr.io/swingmx/swingmusic:v3.1.0`, the version tested. Change the tag and redeploy to update.

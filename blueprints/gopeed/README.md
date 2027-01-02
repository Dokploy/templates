# Gopeed

High-speed download manager for HTTP, BitTorrent and magnet links with a web UI.

Log in with the username (`admin` by default) and the generated password from the template environment variables (`GOPEED_USERNAME` / `GOPEED_PASSWORD` - check the environment tab of the deployed service). Downloaded files go to the `gopeed-downloads` volume and app data to `gopeed-storage`, so both survive redeploys.

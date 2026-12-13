# Organizr

Deploy, then open the generated domain. On the first visit the Organizr setup wizard starts: choose the install type (Personal unlocks everything), then create your admin account and finish the Security and Database steps.

All settings and the Organizr database live in the persistent `/config` volume, so they survive redeploys and upgrades. Back up that volume before major changes.

After setup, add your self-hosted services as tabs from the Tab Editor in Organizr's settings.

## After you deploy

1. Open the domain and enter the install code: it is `SUDOPAY_SETUP_CODE` in the Environment tab. The wizard then asks for a login, the networks and your wallet addresses.
2. For real payments use your own domain with HTTPS: add it in Domains with HTTPS on, set `SUDOPAY_PUBLIC_URL` to `https://` and that domain, and redeploy. Checkout links and webhooks are built from it.

Everything is kept in the `sudopay-data` volume: the database and the key to the receiving addresses. Download the backup file in Settings → Backup and keep it somewhere else.

To update, change the image tag to the new [release](https://github.com/foundervoskres/sudopay/releases) and redeploy. The data stays.

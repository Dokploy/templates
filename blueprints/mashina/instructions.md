# MASHINA

Deploy the template and open `/api/v1/health` on the generated domain to check that the server is ready. The generated HTTP URL is for testing with fictional data.

## First sign-in

1. Before entering personal data, configure a domain with HTTPS in Dokploy. Set `MASHINA_ORIGIN` to the exact public URL including the scheme and any non-default port, e.g. `https://garage.example.org`. Set `MASHINA_SECURE_COOKIES=1` and redeploy.
2. Open a terminal in the **mashina** container. Run `/app/.venv/bin/python -m backend.cli create-admin` once and follow the prompts. The password needs at least 12 characters.
3. Sign in at that URL. Keep the same URL for devices with pending offline entries.

## Data

The `mashina-data` volume holds the SQLite database, receipts and other files in `/app/data`. Use a single replica with local storage. Keep the volume across deployments. Follow the [backup and recovery guide](https://github.com/kosavan/mashina/blob/v1.22.1/docs/updating.md) before upgrading. Roll back using the matching pre-upgrade data and image together.

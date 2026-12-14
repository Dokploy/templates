# WhatsUpDocker

Monitor Docker containers and get notified when image updates are available, with a web UI.

Log in with the `admin` user and the generated password from the template environment variables (`WUD_AUTH_ADMIN_PASSWORD` - check the environment tab of the deployed service). WhatsUpDocker watches the host Docker daemon through the mounted `/var/run/docker.sock` socket, which is required for it to see your containers; access to the Docker socket is effectively host-level access, so only deploy this on a host you control. Its data is kept in the `whatsupdocker-data` volume.

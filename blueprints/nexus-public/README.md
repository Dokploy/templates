# Sonatype Nexus Repository

Sonatype Nexus Repository is a universal artifact repository manager supporting Maven, npm, Docker, PyPI, NuGet, and more.

## Default Credentials

Because `-Dnexus.security.randompassword=false` is enabled for zero-touch container deployment, the initial administrator account uses Sonatype's documented default credentials:

- **Username**: `admin`
- **Password**: `admin123`

On first sign-in, Nexus launches its setup wizard prompting you to set a new password and configure anonymous access. Change the default password immediately.

## Persistence

All repository data, blob stores, configuration, and the embedded database are stored in the `nexus-data` named volume mounted at `/nexus-data`.

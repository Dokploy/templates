# GitBucket

Self-hosted Git platform powered by Scala with easy installation, high extensibility and GitHub API compatibility.

## First login

- Default login: **root / root**
- **Change the password immediately after your first login.**
- All data (repositories, database, plugins, configuration) lives in the `gitbucket-data` volume mounted at `/gitbucket` (`GITBUCKET_HOME`).
- Git over SSH (port 29418) is not published by this template; Git over HTTPS works through the web domain. Enable SSH in GitBucket system settings and publish the port manually if you need it.

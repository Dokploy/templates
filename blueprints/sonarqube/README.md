# SonarQube

Runs [SonarQube](https://github.com/SonarSource/sonarqube) (Community
Build) - the self-hosted platform for continuous inspection of code
quality and security. It statically analyzes code across many languages
for bugs, vulnerabilities and code smells, and enforces quality gates
on projects and pull requests. The template deploys the official image
(`sonarqube:26.12.0.136340-community`) with a PostgreSQL 15 database,
both on persistent volumes.

Tested on Dokploy: deployed live and verified - SonarQube came up
operational on its Dokploy domain over HTTPS, and the administrator
sign-in, the project creation flow and the Administration area all
opened normally.

## Host requirement (important)

SonarQube embeds Elasticsearch, which refuses to start unless the
**host kernel** allows enough memory-mapped files. On the Dokploy
server itself (not in this template - a container cannot change it),
make sure:

```bash
sysctl vm.max_map_count   # must be >= 262144
```

If it is lower, raise it on the host before deploying:

```bash
sudo sysctl -w vm.max_map_count=262144
```

and persist it in `/etc/sysctl.conf`. If Elasticsearch fails with
"max virtual memory areas vm.max_map_count [...] is too low", this
host setting is the cause. The template also raises the container's
file-descriptor limit (`nofile` ulimit 131072), as upstream recommends.

## First run

1. Open the domain and sign in with the built-in administrator account:
   - Username: `admin`
   - Password: `admin`
2. SonarQube forces an admin password change on this first sign-in -
   pick a strong one and store it safely; there is no other admin
   account.
3. Create your first project and generate a scanner token for your CI.

## Secrets & data

The PostgreSQL password is generated automatically at deploy time (see
`template.toml`) and shared by the `sonarqube` and `db` services - you
never type or store it yourself. Analysis data lives in the
`sonarqube_data` volume, installed plugins in `sonarqube_extensions`,
logs in `sonarqube_logs`, and the database in the `postgresql` volume;
all survive redeploys.

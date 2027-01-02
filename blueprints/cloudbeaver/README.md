# CloudBeaver

Runs [CloudBeaver Community](https://cloudbeaver.io) — the free, open-source
web database manager from the DBeaver team (Apache-2.0). Connect to
PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, ClickHouse and many other
databases from the browser: browse schemas, view and edit data, and run SQL
queries. The template deploys the official `dbeaver/cloudbeaver` image and
exposes the web UI on your Dokploy domain (the app listens on port 8978
internally).

Tested on Dokploy: deployed live and verified — the first-run server
configuration wizard was completed, the administrator account was created,
and the administration panel and connection UI loaded over HTTPS on the
Dokploy domain.

## First run — complete the wizard promptly

1. Open your domain as soon as the deployment finishes — the initial
   server configuration wizard starts automatically.
2. **Do not leave the wizard sitting open.** The first-run configuration
   session has a time limit: if it expires before you finish, CloudBeaver
   rejects further setup calls with “Server configuration time has
   expired. A server restart is required to continue.” If that happens,
   restart the stack in Dokploy and complete the wizard right away.
3. In the wizard, set the server name and create the administrator account
   (this account is created by you in the wizard — there is no pre-set
   username or password), then finish the remaining steps.
4. Sign in with the administrator account and add your database connections
   from the **Connections** menu.

## Secrets & data

The template needs no generated secrets and no environment configuration:
the administrator account is created in the first-run wizard (above), and
CloudBeaver keeps its workspace — connections, users and settings — in
the `cloudbeaver-data` volume, which survives redeploys.

## Security note

CloudBeaver is a powerful administration tool that can reach every database
you connect to it. Create the administrator account immediately after the
first deploy, and consider restricting access to the domain (for example to
your VPN or office network) in production.

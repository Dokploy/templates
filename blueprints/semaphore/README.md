# Semaphore

Runs [Semaphore UI](https://github.com/ansible-semaphore/semaphore) `v2.20.23` — a modern web UI for Ansible, Terraform, OpenTofu, PowerShell, Python and Bash tasks, with projects, inventories, key store, schedules and run logs. This template uses the embedded SQLite database, so it is a single container with no external database to provision.

## First run

1. Deploy and open the domain.
2. Log in as `admin` with the generated `admin_password` shown in the template environment.
3. Create a project, add a repository and inventory, then define task templates.

## Data

The SQLite database lives in the `semaphore-data` volume mounted at `/var/lib/semaphore`. Back up that volume together with the generated `access_key_encryption` value — without that key, secrets stored in the Key Store cannot be decrypted. For larger teams, upstream also supports MySQL and PostgreSQL.

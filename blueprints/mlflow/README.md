# MLflow

MLflow tracking server and model registry with SQLite storage and local artifacts on a persistent volume.

## Authentication

Basic authentication is enabled (`--app-name basic-auth`). Log in as `admin` with the generated `admin_password` value from the stack environment. There is no default password: the admin account is created on first start with that generated password. Change it after first login via the MLflow users API/UI if desired; note the generated value stays in the stack environment.

`--allowed-hosts` is restricted to your Dokploy domain (plus localhost), as MLflow's DNS-rebinding protection requires.

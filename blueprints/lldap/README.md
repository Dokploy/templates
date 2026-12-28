# LLDAP

Runs [LLDAP](https://github.com/lldap/lldap) - a light LDAP
implementation for authentication, a much simpler alternative to
OpenLDAP and Active Directory, with a web administration UI. The
template deploys the official image (`lldap/lldap:v0.6.4-debian`) with
SQLite storage on a persistent volume.

Tested on Dokploy: deployed live and verified - the LLDAP
Administration UI loaded over HTTPS on its Dokploy domain, and the
admin sign-in, the groups page and the user schema pages all opened
normally.

## First run

1. Open the domain and sign in with the admin account:
   - Username: `admin`
   - Password: the generated `LLDAP_LDAP_USER_PASS` value (see the
     compose environment in Dokploy, generated at deploy time).
2. Create your groups and users, and point your applications at the
   LDAP server.

Note: only the web UI (port 17170) is wired to the domain. The LDAP
port (3890) is not published by this template - Dokploy domains route
HTTP only, so LDAP clients must reach the server inside your own
network.

## Secrets & data

The JWT secret, the key seed and the admin password are generated
automatically at deploy time (see `template.toml`) - you never type
or store them yourself. The directory database lives in the
`lldap-data` volume and survives redeploys. The base DN defaults to
`dc=example,dc=com`; change `LLDAP_LDAP_BASE_DN` in the environment
if you need your own.

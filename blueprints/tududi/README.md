# Tududi

A self-hosted task manager with boards, lists and team collaboration.

## First login

- Login: **admin@example.com** with the generated `user_password` from the template environment (shown in Dokploy after deployment).
- Change the password after your first login.
- Tududi 2.x requires PostgreSQL, so this template includes a `postgres:16-alpine` companion; the database password and session secret are generated at deploy time.
- Uploads and backups live in the `tududi-uploads` and `tududi-backups` volumes.

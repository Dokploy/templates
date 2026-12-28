# Donetick

A chore and task manager for households with recurring tasks and points.

## First login

- Sign up on first visit to create the first account; that account becomes the household admin.
- The JWT secret is generated at deploy time (`jwt_secret` in the template environment).
- Data (SQLite database) and configuration live in the `donetick-data` and `donetick-config` volumes.

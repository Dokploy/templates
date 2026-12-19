# Teedy

Runs [Teedy](https://github.com/sismics/docs) `v1.12` (formerly Sismics Docs) — a lightweight document management system for individuals and businesses, with OCR, full-text search, workflow routing and AES-256 file encryption. This template pairs it with PostgreSQL, as upstream recommends for production (the embedded H2 database is for testing only).

## First run

1. Deploy and open the domain.
2. Log in as `admin` / `admin`.
3. **Change that password immediately** under Settings → User account — it is a public upstream default.

## Data

Document files and search indexes live in the `teedy-data` volume mounted at `/data`; metadata lives in PostgreSQL in the `teedy-db-data` volume. Back up both volumes together with the generated `db_password` value.

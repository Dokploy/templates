# Orchard Core

Runs [Orchard Core](https://github.com/OrchardCMS/OrchardCore) `3.0.1` — a modular, multi-tenant application framework and CMS built on ASP.NET Core, with a full web admin for building websites and headless content APIs.

## First run

1. Deploy and open the domain. The setup wizard appears on first visit.
2. **Complete the setup immediately** — whoever finishes the wizard first creates the admin account. Choose a recipe, keep the built-in SQLite database for a single-container install (or point it at MySQL/PostgreSQL/SQL Server), and set your admin username and password.
3. Log in at `/Admin` afterwards.

## Data

Tenant settings, the SQLite database, media and data-protection keys live in the `orchard-core-data` volume mounted at `/app/App_Data`. Back up that volume.

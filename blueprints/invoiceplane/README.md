# InvoicePlane

Self-hosted invoicing app for quotes, invoices, clients and payments.

## First login

- Open the app and complete the setup wizard on first visit to create the admin account; the database connection is pre-wired.
- InvoicePlane does not publish an official prebuilt Docker image (its upstream compose builds from source), so this template uses the maintained community image `mhzawadi/invoiceplane:latest` together with MariaDB 11.4.
- The database password is generated at deploy time (`db_password` in the template environment); the MariaDB root password is random.
- Uploads live in the `invoiceplane-uploads` volume and the database in `invoiceplane-db`.

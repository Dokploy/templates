# WeKan

Runs [WeKan](https://github.com/wekan/wekan) `v13.64` — collaborative
kanban boards — web UI on port 8080, with MongoDB 7 in-stack
(`METEOR_REACTIVITY_ORDER=polling`, the supported standalone-Mongo mode;
no replica set needed).

## Authentication / first run

**Open signup**: the first account to register becomes the
administrator. Register immediately after deploy, before sharing the
URL, then disable self-registration in Admin Panel → People → Login.
SMTP (`MAIL_URL`/`MAIL_FROM`) is not configured, so invitations and
password resets by email will not work until you add it.

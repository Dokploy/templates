# Odea

1. Turn on HTTPS for the domain before you open Odea. Sign-in needs it.
2. Create the first account right after the deployment. The address is public, and the first person to open it becomes the administrator.
3. Set `ODEA_TIMEZONE` to your time zone, for example `America/Montreal`. Scheduled wake-ups use it.
4. To back up, stop Odea, then back up its four volumes with Dokploy. Keep all four together: the secrets volume holds the key that reads the attached files, so without it encrypted attachments cannot be read. To restore, put them back into a new installation before its first start. Odea's own backup script does not work here, because Dokploy gives the volumes other names.

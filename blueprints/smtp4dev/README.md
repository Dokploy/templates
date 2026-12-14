# smtp4dev

Fake SMTP email server for development and testing, with a web UI to inspect received mail.

The web UI is served on the assigned domain and has no login, so only expose it where that is acceptable. The SMTP port (25) is exposed inside the stack only - it is not published on the host or the internet. Point an app running in the same stack at `smtp4dev` port 25, then inspect the received mail in the web UI.

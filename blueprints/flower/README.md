# Flower

Real-time monitor and web admin for Celery task queues.

Login with the user `admin` and the password generated at deploy time. It is stored in the `FLOWER_BASIC_AUTH` environment variable in the form `admin:<password>` - check the template environment in Dokploy if you need to read or change it.

A Redis broker companion is included and Flower connects to it at `redis://redis:6379/0` inside the stack. Point your Celery workers at that broker, or edit the `--broker` URL in the compose file to use your own broker.

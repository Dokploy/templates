# MotionEye

Runs [MotionEye](https://github.com/motioneye-project/motioneye) `0.44.0`,
a web frontend for the `motion` daemon, on port 8765. Add network (RTSP)
cameras in the UI; config persists in `motioneye-config`
(`/etc/motioneye`) and recordings in `motioneye-media`
(`/var/lib/motioneye`).

## Default login — change it immediately

Log in as `admin` with an **empty password**, then set an admin password
in the UI right away (user icon, top-left). Until you do, anyone who can
reach the domain has full admin access. USB cameras need host device
access, which this template does not grant; use network cameras.

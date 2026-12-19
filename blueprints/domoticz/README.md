# Domoticz

Runs [Domoticz](https://github.com/domoticz/domoticz) `2025.2` — a lightweight home automation system that monitors and controls lights, switches, sensors and other devices (Z-Wave, Zigbee, MQTT, RF and many more) from a web dashboard.

## First run

1. Deploy and open the domain, then log in with the upstream default credentials: username `admin`, password `domoticz`.
2. Immediately change the admin password under **Setup → Settings → Security** (and review users under **Setup → Users**), otherwise anyone who can reach the domain can log in with the well-known default and control your devices.
3. Add hardware under **Setup → Hardware** (for example an MQTT broker or a network gateway). USB dongles attached to the host are not passed through by this template.

`TZ` defaults to `Etc/UTC` and can be changed in the stack environment.

## Data

All state (SQLite database, scripts and plugins) lives in the `domoticz-userdata` volume mounted at `/opt/domoticz/userdata`. Back up that volume; Domoticz also has a built-in backup under **Setup → Backup/Restore**.

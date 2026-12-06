<p align="center">
  <img src="https://raw.githubusercontent.com/louislam/uptime-kuma/master/public/icon.svg" width="160" alt="Uptime Kuma logo">
</p>
<p align="center">
  Uptime Kuma is a self-hosted monitoring tool.<br>
  <a href="https://uptime.kuma.pet/">https://uptime.kuma.pet/</a>
</p>

# Uptime Kuma Installation and Configuration on a QNAP NAS

This tutorial outlines the installation of [Uptime Kuma](https://uptime.kuma.pet/) **2** on a QNAP TS-433, running in [Container Station](https://www.qnap.com/en-us/software/container-station) as a Docker Compose application. The dashboard watches both Pi-holes, Jellyfin, the NAS itself, and the weekly Pi backup, and [ntfy](https://ntfy.sh/) sends a push notification to a phone when something goes down.

Commands and settings below follow the official Uptime Kuma and QNAP Container Station documentation. Replace placeholders such as `<NAS_IP>`, `<PI_IP>`, `<Your/Timezone>`, and `<PUSH_URL>` with values from your own network. The ready-to-paste Compose file is [docker-compose.yml](docker-compose.yml).

This sits alongside [Backup Pi-hole on a QNAP NAS](https://github.com/Aaron-Myers011/pihole-backup-qnap) and [Automatic Raspberry Pi backups to a NAS](https://github.com/Aaron-Myers011/pi-backup-to-nas).

## Overview

To set up Uptime Kuma on the NAS, you will need to do the following:

1. Create a persistent data folder on the Container share.
2. Create a Container Station **Application** from the Docker Compose YAML, publishing port 3001.
3. Open `http://<NAS_IP>:3001`, choose the built-in SQLite database, and create the admin account.
4. Add monitors for DNS, admin pages, Jellyfin, the NAS, Pi SSH, and the internet, plus a Push monitor for the weekly Pi backup.
5. Install the ntfy app, subscribe to a random topic, and add a default notification in Kuma.
6. Confirm a Test notification arrives, then (optional) run a short Pi-hole failover test and confirm the down and up notices.

## Hardware and network

- **Hardware:** QNAP TS-433, a four-bay NAS with a 64-bit ARM Cortex-A55 quad-core 2.0 GHz CPU and 4 GB of RAM, running QTS with Container Station already installed. Official `louislam/uptime-kuma:2` is a multi-arch image and includes **linux/arm64**.
- **Network:** This guide uses `<NAS_IP>` for the NAS and `<PI_IP>` for the Raspberry Pi. Give both a reserved or static IPv4 address if your router allows it.
- **Port:** 3001 was free on this NAS. Uptime Kuma uses a published port on Docker's default bridge, not host networking. That is enough here, because Kuma only needs to *reach* the services it checks; it does not need to bind DNS or occupy QTS ports.

Use the image tag `:2`, not `latest`. Uptime Kuma's docs still treat `latest` as the 1.x line.

## What you need

- A QNAP TS-433 (or another QNAP NAS that can run Container Station), already on a current QTS release
- The services you want to watch, reachable from the NAS on the LAN
- A computer on the same LAN, used to create the application and finish setup
- A phone for ntfy notifications
- A strong, unique admin password from a password manager

## Create the data folder

Container Station's usual share is `/share/Container`. Create the data directory in File Station or over SSH:

```bash
mkdir -p /share/Container/uptime-kuma/data
```

Uptime Kuma stores its SQLite database and settings in that folder. If you remove and recreate the application later, this path is reused and the monitors stay put. Keep it on the NAS disk itself, not on a network share mounted from somewhere else; SQLite needs ordinary file locking.

## Create the application from YAML

This is the same path used for Jellyfin and the backup Pi-hole: an **Application** from YAML, not the single-container click-through form.

1. Open **Container Station** on the NAS.
2. Open **Applications** and click **Create**.
3. Set the application name to `uptime-kuma`. Names may be 1–32 characters and can include lowercase letters, numbers, hyphens, and underscores.
4. Paste the YAML from the next section (or from [docker-compose.yml](docker-compose.yml)).
5. In the Container Station editor only, replace `<Your/Timezone>` with an [IANA time zone name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) in `Area/Location` form.
6. Click **Validate** so Container Station can highlight formatting errors.
7. Click **Create** and wait for the image to pull.
8. Confirm the application shows as **running**, with container `uptime-kuma`.

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    restart: unless-stopped
    environment:
      TZ: '<Your/Timezone>'
    ports:
      - '3001:3001'
    volumes:
      - /share/Container/uptime-kuma/data:/app/data
```

<!-- screenshot: Container Station YAML editor -->

If Validate complains about a missing Compose version, add `version: "3.8"` as the first line and Validate again. The other working applications on this NAS do not use a version key, so try without it first.

What each line is doing:

- **`image: louislam/uptime-kuma:2`** tracks the current 2.x stable line. Pin a patch tag later if you want slower, more predictable upgrades.
- **`container_name: uptime-kuma`** gives the container a fixed name in Container Station and in Docker.
- **`TZ: '<Your/Timezone>'`** keeps notification timestamps and maintenance windows aligned with the rest of the household.
- **`'3001:3001'`** publishes the web UI on the NAS at port 3001. Unlike Jellyfin and the backup Pi-hole, this stack does not use host networking.
- **`/share/Container/uptime-kuma/data:/app/data`** persists the database, monitors, and notification settings on the NAS share.
- **`restart: unless-stopped`** starts the container again after a reboot or a crash, unless you have stopped it yourself.

To change the YAML later, open the application in Container Station and use the menu next to **Edit**, then **Recreate**. Update the YAML, then click **Update**. The data volume survives a recreate.

Once the application shows as running, the web UI should be reachable at:

```text
http://<NAS_IP>:3001
```

## First-run setup

Uptime Kuma 2 may ask which database to use on the first visit. Choose the built-in **SQLite** option. That is the right fit for a modest set of LAN monitors. Then create the administrator account and give it a strong, unique password.

<!-- screenshot: first-run database choice, SQLite selected -->

<!-- screenshot: create administrator account, with the password cropped -->

<!-- screenshot: empty Uptime Kuma dashboard -->

There is no email-based password recovery in this setup, so keep the login in a password manager.

## Add monitors

Use the **Add New Monitor** button. Leave the default 60-second interval unless a check needs something else. The DNS checks are the important ones: they test whether each Pi-hole is actually answering, not just whether the box is powered on.

| Name | Type | Settings |
| --- | --- | --- |
| Pi-hole (Pi) DNS | DNS | Hostname `example.com`, resolver server `<PI_IP>`, port `53` |
| Pi-hole (NAS) DNS | DNS | Hostname `example.com`, resolver server `<NAS_IP>`, port `53` |
| Pi-hole (Pi) admin | HTTP(s) | URL `http://<PI_IP>/admin/` |
| Pi-hole (NAS) admin | HTTP(s) | URL `http://<NAS_IP>:8081/admin/` |
| Jellyfin | HTTP(s) | URL `http://<NAS_IP>:8096` |
| NAS | HTTP(s) | URL `http://<NAS_IP>:8080` |
| Pi SSH | TCP Port | Host `<PI_IP>`, port `22` |
| Internet | Ping | Host `9.9.9.9` |
| Pi backup | Push | Heartbeat interval `691200` seconds (8 days) |

<!-- screenshot: Add New Monitor, DNS check against a Pi-hole, with addresses cropped -->

<!-- screenshot: dashboard with the monitors listed and green -->

`9.9.9.9` is one of Quad9's public addresses, which is also the upstream used by the [backup Pi-hole](https://github.com/Aaron-Myers011/pihole-backup-qnap). A failed ping there is a hint that the internet path is down, not that a local service died.

The Push monitor is for the weekly image and Teleporter backup on the Pi. Kuma gives you a Push URL when you create it. The backup script calls that URL only after a successful run, so if a Sunday backup fails or the Pi is off, the monitor goes down and your phone buzzes. Copy the URL into the script as described in the [Pi backup guide](https://github.com/Aaron-Myers011/pi-backup-to-nas). The 8-day heartbeat is one day of slack past a weekly Sunday job.

<!-- screenshot: Push monitor settings, heartbeat 691200, with the token cropped -->

Do not commit the Push URL, and do not put it in a screenshot.

## Phone alerts with ntfy

[ntfy](https://ntfy.sh/) is a simple way to get a push notification without standing up your own mail server.

1. Install the ntfy app on your phone.
2. Subscribe to a random, hard-to-guess topic name. Anyone who knows the topic can read it, so do not use a short or obvious word, and do not publish the name in this repo or in a screenshot.
3. In Kuma, go to **Settings > Notifications**.
4. Add an ntfy notification:
   - Server: `https://ntfy.sh`
   - Topic: the same name you subscribed to
5. Turn on **Default enabled** and **Apply on all existing monitors**.
6. Click **Test** and confirm the phone buzzes.

<!-- screenshot: Uptime Kuma notification settings for ntfy, with the topic cropped -->

You can add the notification to new monitors as you create them, but applying it to the monitors already on the dashboard is the step that is easy to miss.

## Failover test

This is the same short test used to prove the [backup Pi-hole](https://github.com/Aaron-Myers011/pihole-backup-qnap). On the Raspberry Pi:

```bash
sudo systemctl stop pihole-FTL
```

The **Pi-hole (Pi) DNS** monitor (and likely the admin check) should go down, and ntfy should notify the phone. A client that has `<PI_IP>` as preferred DNS and `<NAS_IP>` as the alternate should keep browsing through the NAS. Then bring the primary back:

```bash
sudo systemctl start pihole-FTL
```

The monitors should turn green again, and you should get an "up" notice within a minute or so. On this setup, both the down notice and the up notice arrived as expected.

Do not leave `pihole-FTL` stopped.

```bash
sudo systemctl status pihole-FTL --no-pager
```

<!-- screenshot: dashboard showing a down Pi-hole DNS monitor, addresses cropped -->

## Security notes

- Keep the Uptime Kuma admin password and the ntfy topic out of this repository and out of screenshots.
- The UI is published on the LAN at port 3001. Do not forward that port from the WAN. If you need the dashboard away from home, reach it through an existing tailnet or subnet route rather than opening the NAS to the internet.
- The ntfy topic is the capability. Treat it like a password, or use a self-hosted ntfy server with authentication if you outgrow the public `ntfy.sh` default.

## Troubleshooting

### The web UI does not load

- Confirm the application is running in Container Station and that you are using `http://<NAS_IP>:3001`.
- Check that nothing else on the NAS already bound 3001 before you created the app. On this NAS, 3001 was free.
- After a major QTS update, applications can be left stopped even with `restart: unless-stopped`. Start `uptime-kuma` once in Container Station.

### First visit asks for a database, or never finishes setup

- That is normal on Uptime Kuma 2. Choose **SQLite** and continue to the admin account screen.
- If you already completed setup but the data folder was deleted, Kuma will ask again. Do not delete `/share/Container/uptime-kuma/data` unless you intend to start over.

### A DNS monitor is down but the Pi or NAS is on

- DNS monitors ask that Pi-hole to resolve `example.com`. A box can be powered on and still not be answering on port 53. Check the Pi-hole service or the backup container logs.
- Confirm the resolver IP and port in the monitor match `<PI_IP>` or `<NAS_IP>` and port 53.
- After a planned failover test, remember to start `pihole-FTL` again.

### ntfy Test does not arrive

- Confirm the topic in Kuma is exactly the same as the one you subscribed to in the app, including capitalization.
- Confirm **Default enabled** is on, and that you applied the notification to existing monitors.
- If you used a guessable topic, someone else may have subscribed too; change it.

### The Push backup monitor never turns green, or flaps

- The backup script must call the Push URL only after a successful run, and the URL must be quoted because it contains `&` characters. See the [Pi backup guide](https://github.com/Aaron-Myers011/pi-backup-to-nas).
- Run the backup script once by hand and watch the monitor. On this setup, the first successful curl turned it green.
- An 8-day heartbeat means a missed Sunday is what should alert you, not a delay of a few hours.

## What I learned

- A dashboard that only pings hosts can look fine while DNS is broken. The useful Pi-hole checks are DNS queries for `example.com` against each resolver.
- ntfy, with a long random topic, **Default enabled**, and **Apply on all existing monitors**, was enough to get a phone alert without standing up email.
- Stopping `pihole-FTL` on the Pi produced a down notice; starting it again produced an up notice; and LAN browsing continued through the backup Pi-hole for the duration.
- A Push monitor with a 691200-second heartbeat is a good match for a weekly backup: Kuma only hears from the script on success, so a failed or skipped Sunday run is what raises the alarm.

## Future ideas

- **Pin an image tag.** Switching from `2` to a patch tag such as `2.5` would make upgrades a deliberate YAML change.
- **A copy of `/share/Container/uptime-kuma/data`.** That folder is the whole dashboard. A periodic copy next to the [Pi backups](https://github.com/Aaron-Myers011/pi-backup-to-nas) would make a NAS rebuild less painful.
- **More checks.** A Gravity or Unbound failure on the primary, or a Container Station application that has stopped, would be useful additions.
- **Self-hosted ntfy, or another notification path**, if you outgrow a public topic or want authentication on the notification channel.

## References

- [Uptime Kuma](https://uptime.kuma.pet/)
- [Uptime Kuma GitHub repository](https://github.com/louislam/uptime-kuma)
- [Uptime Kuma environment variables](https://github.com/louislam/uptime-kuma/wiki/Environment-Variables)
- [ntfy](https://ntfy.sh/)
- [How to use Container Station 3](https://www.qnap.com/en-us/how-to/tutorial/article/how-to-use-container-station-3)
- [QNAP TS-433](https://www.qnap.com/en-us/product/ts-433)
- [Backup Pi-hole on a QNAP NAS](https://github.com/Aaron-Myers011/pihole-backup-qnap)
- [Automatic Raspberry Pi backups to a NAS](https://github.com/Aaron-Myers011/pi-backup-to-nas)
- [Jellyfin on a QNAP NAS](https://github.com/Aaron-Myers011/jellyfin-qnap)
- [Pi-hole on a Raspberry Pi](https://github.com/Aaron-Myers011/Pi-Hole)

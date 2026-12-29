# Observium — Operations Runbook

Day-to-day commands for running and maintaining the lab. For *concepts*, read
`LEARNING.md`.

> All `docker compose` commands are run from this folder
> (`C:\Users\Herve\repos\observium`). On Windows, run them in a terminal where
> Docker is available (Docker Desktop, or `wsl docker compose ...` if you use
> Docker inside WSL).

---

## 0. One-time setup

```bash
# 1. Create your real env file from the template and edit the passwords.
cp .env.example .env            # PowerShell: Copy-Item .env.example .env
#   -> open .env and change every change_me_* value

# 2. Pull images and start the stack.
docker compose pull
docker compose up -d

# 3. Watch first boot (DB init + admin user creation). Ctrl-C to stop watching.
docker compose logs -f observium
```

Then open **http://localhost:8668** and log in with `OBSERVIUM_ADMIN_USER` /
`OBSERVIUM_ADMIN_PASS` from `.env`.

---

## 1. Everyday lifecycle

| Action | Command |
|---|---|
| Start | `docker compose up -d` |
| Stop (keep data) | `docker compose stop` |
| Restart one service | `docker compose restart observium` |
| Status | `docker compose ps` |
| Tail app logs | `docker compose logs -f observium` |
| Tail DB logs | `docker compose logs -f db` |
| Shell into app | `docker compose exec observium bash` |
| Tear down (keep volumes) | `docker compose down` |
| Tear down + **DELETE ALL DATA** | `docker compose down -v`  ⚠️ |

---

## 2. Add a device

### Option A — Web UI
*Devices → Add Device* → enter the device IP/hostname → choose **SNMP v2c** →
community string = the value of `SNMP_COMMUNITY` in `.env` (e.g. `homelab-ro`).

### Option B — CLI (useful for learning the internals)
```bash
# v2c (community string):
docker compose exec observium /opt/observium/add_device.php <device-ip> <community> v2c

# example:
docker compose exec observium /opt/observium/add_device.php 192.168.1.1 homelab-ro v2c

# v3 (username + SHA auth + AES privacy):
docker compose exec observium /opt/observium/add_device.php <device-ip> \
  v3 <user> <authlevel> <authalgo> <authpass> <cryptoalgo> <cryptopass>
#   authlevel: authPriv | authNoPriv | noAuthNoPriv
#   authalgo:  SHA       cryptoalgo: AES
```

### Force a first discovery + poll (don't wait for cron)
```bash
docker compose exec observium /opt/observium/discovery.php -h all
docker compose exec observium /opt/observium/poller.php    -h all
```
After this, the built-in cron keeps polling every 5 min and discovering ~every 6h.
Graphs need **15–30 min** of polling before they show a line.

---

## 3. Enable SNMP on a device (prerequisite)

Observium sees nothing until the device speaks SNMP. Use a **read-only** community.

**Linux host / NAS / Raspberry Pi** (`snmpd`):
```bash
sudo apt install snmpd                      # Debian/Ubuntu
# in /etc/snmp/snmpd.conf, allow your LAN read-only:
#   rocommunity homelab-ro 192.168.0.0/16
# listen on all interfaces (not just localhost):
#   agentAddress udp:161
sudo systemctl restart snmpd
```

**Router / managed switch / AP** (OpenWrt, MikroTik, UniFi, pfSense, …): enable
SNMP in the admin UI, set the community to match `.env`, and restrict the source
to your LAN subnet. Make sure **UDP 161** is reachable from the Docker host.

---

## 4. Verify connectivity / troubleshoot "no data"

Almost every "device shows nothing" problem is reachability or credentials.
Test SNMP *from inside the container* (this is exactly what Observium sees):

```bash
docker compose exec observium snmpwalk -v2c -c homelab-ro <device-ip> system
```

- **Timeout** → the container can't reach UDP 161. Check: device SNMP enabled?
  firewall on device? correct IP? On Windows/WSL2, confirm the Docker host can
  reach the LAN device at all (`ping` from the host).
- **"Unknown community" / no response** → wrong community string.
- **Walk returns data but Observium is empty** → you haven't run discovery yet,
  or fewer than ~2–3 poll cycles have passed. Run the discovery/poll commands
  in section 2 and wait.

Check the poller/discovery actually run:
```bash
docker compose exec observium /opt/observium/poller.php -h all -d   # -d = debug
```

---

## 5. Backups

What to back up: the **DB** (inventory/config) and the **RRD** (graph history).

```bash
# MariaDB dump
docker compose exec db sh -c \
  'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" observium' > backup-observium-db.sql

# RRD graph data (copy the volume contents out of the app container)
docker compose cp observium:/opt/observium/rrd ./backup-rrd
```

Restore is the reverse: `mysql ... < backup-observium-db.sql` and copy the RRD
folder back into the volume before starting the app.

---

## 6. Upgrade

```bash
docker compose pull          # fetch newer image tags
docker compose up -d         # recreate containers with new images
docker compose logs -f observium   # watch it come back; schema migrations run on boot
```
Volumes persist across upgrades, so history is kept. Take a backup (section 5)
before a major upgrade.

---

## 7. Reset everything (start clean)

```bash
docker compose down -v       # ⚠️ deletes db_data and app_rrd volumes = all history
docker compose up -d
```

---

## 8. Quick reference — key paths inside the app container

| Path | What |
|---|---|
| `/opt/observium/config.php` | Effective config (built from env vars) |
| `/opt/observium/rrd/` | Graph data (mapped to `app_rrd` volume) |
| `/opt/observium/logs/` | Logs (mapped to `./data/logs`) |
| `/opt/observium/add_device.php` | Add a device |
| `/opt/observium/discovery.php` | Run discovery |
| `/opt/observium/poller.php` | Run polling |

---

## 9. Notes / gotchas

- **Env var names can vary by image tag.** If the app logs a DB-connection or
  config complaint on first boot, the `OBSERVIUM_*` variable names in
  `docker-compose.yml` may need to match your pulled tag — check the image's
  Docker Hub page and adjust, then `docker compose up -d` again.
- **SNMP traps** (device-pushed alerts) are *not* handled by this bridge-network
  setup. Add them later with host networking or a published UDP 162 — a
  deliberate "phase 2".
- **`.env` holds secrets** — it is git-ignored by `.gitignore`. Never commit it.

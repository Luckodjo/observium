# Observium — Learning Guide

A beginner-oriented explanation of what you're running, why, and what to explore.
Pair this with `RUNBOOK.md` for the actual commands.

---

## 1. What Observium is

Observium is an **auto-discovering network monitoring platform**. You give it a
device (an IP), it interrogates the device over **SNMP**, figures out what the
device is and what it exposes (interfaces, CPU, memory, sensors, disks…), and
then collects those metrics on a schedule and draws graphs.

Key idea: **Observium is agentless and poll-based.** It does not install
software on your devices. Instead, each device must *already* speak SNMP, and
Observium reaches out to read values. This is the opposite of agent-based tools
(like Prometheus node_exporter or Datadog agents) where the device pushes data.

| Concept | What it means here |
|---|---|
| **SNMP** | Simple Network Management Protocol. A standard way to read device metrics over UDP port 161. |
| **Community string** | A shared password for SNMPv2c. "Read-only" = can read metrics, can't change config. |
| **Discovery** | Observium asks a device "what are you, and what do you have?" Builds the device's inventory. Runs ~every 6h. |
| **Polling** | Observium reads the current metric values and stores them. Runs every 5 minutes. |
| **RRD** | Round-Robin Database — fixed-size files that store time-series graph data. This is what your `app_rrd` volume holds. |

---

## 2. What the Docker stack contains

Two containers defined in `docker-compose.yml`:

```
  ┌─────────────────────┐        ┌──────────────────────┐
  │  observium-app      │  SQL   │  observium-db        │
  │  Apache + PHP       │ ─────> │  MariaDB 11          │
  │  discovery + poller │        │  (inventory, users,  │
  │  cron (built in)    │        │   alerts, settings)  │
  │  RRD graph files    │        └──────────────────────┘
  └─────────┬───────────┘
            │ SNMP (UDP 161)
            ▼
     your LAN devices (router, switch, AP, NAS, servers…)
```

- **`db` (MariaDB)** stores *configuration and inventory*: which devices exist,
  their interfaces, users, alert rules. **Not** the time-series graph data.
- **`observium` (app)** serves the web UI *and* runs the cron jobs that do
  discovery and polling. The actual graph history lives in **RRD files** in the
  `app_rrd` volume — that's why both the `db_data` and `app_rrd` volumes must
  persist or you lose history.

---

## 3. Why these choices

- **MariaDB over MySQL**: Observium documents MariaDB; the image expects it.
- **Named volumes for data**: `db_data` and `app_rrd` survive `docker compose
  down` and image upgrades. Deleting them wipes your history — treat them as
  precious.
- **Bridge networking + published port 8668**: simplest, and it works on
  Windows/WSL2. The trade-off: Observium can *poll* devices fine, but it can't
  easily *receive SNMP traps* (device-initiated alerts) this way. For a learning
  lab, polling is the main event, so this is the right starting point.
- **Read-only community string**: a monitoring tool never needs write access.
  Read-only means a leaked string can't reconfigure your gear.

---

## 4. The data flow, step by step

1. You add a device (IP + SNMP credentials).
2. **Discovery** connects, reads the device's system info and walks its tables
   (interfaces, sensors, storage…), and records the inventory in MariaDB.
3. **Polling** (every 5 min) reads the current value of each discovered metric
   and appends it to that metric's RRD file.
4. The **web UI** reads inventory from MariaDB and renders graphs from the RRD
   files on demand.
5. **Alerting** (optional) evaluates rules against the latest polled values and
   flags devices/entities that breach a threshold.

First graphs look empty — you need **several poll cycles (15–30 min)** before a
line appears.

---

## 5. SNMP versions — what to learn

| Version | Security | Use when |
|---|---|---|
| **v1** | Community string, no counters >32-bit | Avoid; legacy only. |
| **v2c** | Community string, plaintext | Fine to *start learning* on a trusted LAN. |
| **v3** | Username + auth (SHA) + privacy (AES) encryption | The real-world/secure choice. Learn this once v2c works. |

A good learning exercise: add a device with **v2c** first, confirm it works,
then re-add it (or convert it) to **v3** and compare the setup.

---

## 6. What to explore once it's running

Work through these in order — each teaches a core monitoring concept:

1. **Add your router/gateway.** It usually has the richest SNMP data
   (interfaces, traffic, maybe CPU/temp). Watch the per-interface traffic graphs.
2. **Generate traffic** (download something, run a speed test) and watch the
   5-minute poller reflect the spike. This makes "polling interval" concrete.
3. **Add a Linux host** (or Raspberry Pi/NAS) running `snmpd`. Compare the
   metric set — hosts expose CPU/memory/disk/processes that a switch doesn't.
4. **Read the Ports view**: understand interface status, speed, errors,
   in/out octets. Interface monitoring is the bread-and-butter of NMS tools.
5. **Create an alert check** (*Alerts → Alert Checks*): e.g. "device down" or
   "interface utilization > 80%". Learn the difference between an *alert check*
   (the rule) and an *alert* (a firing instance).
6. **Convert one device to SNMPv3** and confirm encryption works.
7. **Inspect the RRD/graph internals**: notice how old data is downsampled —
   that's the round-robin design keeping files a fixed size.

---

## 7. Mental model to keep

> Observium = **ask devices over SNMP on a schedule, store the answers, draw
> them, and alert on them.** Everything else (discovery, RRD, the web UI) is in
> service of that loop.

If a device shows no data, the question is almost always: *"Can the Observium
container actually reach this device's UDP port 161 with valid SNMP
credentials?"* — see the troubleshooting section of `RUNBOOK.md`.

---

## 8. Where to go next

- **SNMP traps** (push alerts) — needs host networking or a published UDP 162;
  a natural "phase 2" once polling is comfortable.
- **Observium Professional** adds more features/alerting/thresholds; the
  community edition is enough to learn on.
- **Compare tools**: once you understand poll-based SNMP monitoring, contrast it
  with LibreNMS (a fork, more active), Zabbix (agent + SNMP), and Prometheus
  (pull from exporters) to understand the landscape.

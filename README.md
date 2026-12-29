# Observium Home Lab

A Docker Compose setup to run **Observium Community** and learn SNMP-based
network monitoring on your local network.

## Contents

| File | Purpose |
|---|---|
| `docker-compose.yml` | The stack: Observium app + MariaDB |
| `.env.example` | Template for secrets/config — copy to `.env` and edit |
| `LEARNING.md` | How Observium works and what to explore (start here) |
| `RUNBOOK.md` | Operational commands: setup, add devices, backup, troubleshoot |

## Quick start

```bash
cp .env.example .env      # then edit the change_me_* values
docker compose pull
docker compose up -d
docker compose logs -f observium
```

Open **http://localhost:8668** and log in with the admin credentials from `.env`.

Next: follow `RUNBOOK.md` §3 to enable SNMP on a device, then §2 to add it.

## Requirements

- Docker + Docker Compose (Docker Desktop on Windows, or Docker via WSL2).
- At least one LAN device with **SNMP enabled** (router, switch, AP, NAS, or a
  Linux host running `snmpd`).

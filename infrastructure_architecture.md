# Infrastructure Architecture (Shared)

**Owner:** [user]
**Location:** Plano, TX
**Purpose:** Shared infrastructure-level architecture spanning all personal projects. This is the foundation each project assumes and plugs into — network, power, naming, security, baseline software. Project-specific architectures (like trading rig, future projects) inherit from this document.
**Last updated:** 2026-05-25
**Version:** v1.0

---

## How to use this document

For any new project:
1. **Read Sections 1–4** to understand what's already there (network, machines, power, naming).
2. **Follow conventions in Section 5** for new IPs, hostnames, ports, secrets.
3. **Use the security baseline in Section 6** rather than reinventing.
4. **Create a project-specific architecture doc** that references this one; don't repeat shared facts.

Cross-references:
- `available_hardware_infrastructure.md` — companion doc focused on hardware capacity, what's spare, who's using what
- `architecture_map.md` — trading rig's project-specific architecture (lives separately, references this doc for shared infra)

---

## Section 1: Network topology

### WAN
| Component | Detail | Notes |
|---|---|---|
| Primary WAN | Frontier 300/300 Mbps symmetric fiber | Residential, public IP can change |
| Backup WAN | Starlink | Automatic failover via UDM. **Public IP changes on failover** — any project with persistent outbound connections (broker APIs, webhooks, etc.) must handle reconnect |

### LAN equipment
| Component | Detail |
|---|---|
| Router/firewall | UniFi Dream Machine (UDM) — DHCP, firewall, VPN, failover |
| Switch | Ubiquiti 24-port PoE — most ports available |
| VLAN strategy | Single flat /24 currently. VLANs not in use; can be added if isolation needs grow |
| Wireless | UDM-provided WiFi (if applicable) |

### Subnet
- **Range:** `192.168.0.0/24`
- **Gateway:** `192.168.0.1`
- **DNS:** UDM (`192.168.0.1`) primary, Cloudflare (`1.1.1.1`) fallback

### Remote access
| Method | Detail |
|---|---|
| VPN | UDM-based VPN (WireGuard or OpenVPN, whichever UDM is configured for) |
| External SSH | Disabled at the firewall — VPN is the only inbound path |
| Public services | None currently. Any future public-facing service requires Let's Encrypt + UDM port-forward + threat-model review |

### Network reliability characteristics
- Single ISP fiber + Starlink backup = ~99% uptime
- LAN switch is a single point of failure (no redundant switch)
- No 10GbE; Gigabit limits bandwidth-heavy workloads
- Public IP volatility: residential Frontier IP can change at renewal; Starlink IP changes on failover. Projects depending on stable inbound public IP need DDNS or a tunnel service

---

## Section 2: Machines (foundation layer)

This section is the high-level machine inventory. For role-specific details, see project-specific architecture docs.

| Hostname | Machine | IP | Always-on? | OS | Primary purpose |
|---|---|---|---|---|---|
| `trading-server` | AsRock H370M-HDV | 192.168.0.91 | Yes (when trading live) | Ubuntu Server 26.04 LTS | Trading rig DB + live execution |
| `research-cluster` | Biostar TB360-BTC PRO 2.0 | 192.168.0.90 | On-demand only | Ubuntu Server 26.04 LTS | GPU compute (6x RTX 3060 Ti) |
| `research-desktop` | HP Z820 | 192.168.0.5 | Daily use | Linux | Personal desktop + research workstation |
| `synology-nas` | Synology DS1221+ | 192.168.0.10 | Yes | DSM 7.3.2-86009 Update 3 | File storage + backup target |
| (router) | UDM | 192.168.0.1 | Yes | UDM firmware | Router/firewall/VPN |

For machine specs and resource availability for cross-project use, see `available_hardware_infrastructure.md`.

---

## Section 3: Power infrastructure

| Component | Capacity | Powers | Runtime characteristic |
|---|---|---|---|
| APC 3kVA enterprise UPS | ~2700W max | AsRock (trading server) | Hours of runtime at AsRock's ~50W idle |
| HP PDU (surge-protected, no UPS) | High | Biostar (both PSUs) | No outage protection — research workload accepts power loss |
| 600VA UPS | ~360W max | Z820 | Minutes — clean shutdown only |
| Synology — house power | Direct | Synology | No UPS — protected by RAID + snapshots instead |

### Residential circuit considerations
- Standard 15A circuit = ~1800W sustained
- Biostar at full GPU load draws ~1225W
- Avoid sharing a Biostar circuit with high-draw appliances (AC, microwave, space heaters)
- 240V is wired separately and feeds the Biostar PSUs

### Power resilience tiers
- **Tier 1 (high resilience):** AsRock on 3kVA UPS — survives short outages
- **Tier 2 (clean shutdown):** Z820 on 600VA UPS — has time to save state before powering down
- **Tier 3 (best effort):** Biostar, Synology — lost on power event, recover on power restoration

Projects with availability requirements need to plug into Tier 1 or 2.

---

## Section 4: Resource allocation table

What's reserved, what's free, where to find capacity.

### IP allocation
| IP range | Status | Notes |
|---|---|---|
| 192.168.0.1 | Gateway (UDM) | |
| 192.168.0.5 | Z820 | |
| 192.168.0.10 | Synology | |
| 192.168.0.90 | Biostar | |
| 192.168.0.91 | AsRock | |
| 192.168.0.2–4, 6–9, 11–89, 92–254 | Available | Reserve in UDM DHCP for new statics |

### Port allocation (LAN-internal)
Reserved ports on existing machines — don't conflict.

| Port | Service | Machine | Notes |
|---|---|---|---|
| 22 | SSH | All Linux machines | Standard |
| 443 | DSM | Synology | HTTPS to DSM admin |
| 445 | SMB | Synology | File sharing |
| 4002 | IB Gateway (paper) | AsRock | Trading rig only |
| 4001 | IB Gateway (live) | AsRock | Trading rig only, Phase 5+ |
| 5432 | PostgreSQL | AsRock | Trading rig DB |
| 6379 | Redis | AsRock | Trading rig cache |
| 9090 | Prometheus | AsRock | Monitoring |
| 3000 | Grafana | AsRock | Dashboards |
| 3100 | Loki | AsRock | Logs |
| 9093 | Alertmanager | AsRock | Alerts |
| 3000 (avoid) | Gitea | AsRock | Conflicts with Grafana port — Gitea uses a different one, typically 3001 or behind proxy |

For new project services, pick ports outside common defaults to avoid clashes (e.g., 7xxx, 8xxx, 9xxx ranges where not reserved).

### Storage capacity
| Where | Total | Currently free | Suitable for |
|---|---|---|---|
| AsRock SN770 NVMe | 1TB | (varies as DB grows) | Trading rig DB only |
| AsRock Samsung 840 EVO | 250GB | OS only | OS only |
| Biostar Kingston | 240GB | ~200GB | Biostar OS + Docker images |
| Biostar M.2 slot | N/A | Empty | Add NVMe if needed |
| Z820 internal | (varies) | (varies) | Daily-driver workstation |
| Z820 Seagate 8TB | 8TB | ~7.5TB | Slow archive/dataset storage |
| Synology SHR | 10.5TB | 2.2TB | Shared file storage, backups |

---

## Section 5: Naming and convention standards

To keep things consistent across projects:

### Hostnames
- Use kebab-case: `trading-server`, `research-cluster`
- Describe role, not hardware: `trading-server` is better than `asrock`
- Match the hostname set in the OS (`hostnamectl`)

### Service/container names
- Use kebab-case: `trading-db`, `ib-gateway`, `prometheus`
- Prefix with project name if multiple projects share a machine: `homelab-grafana` vs `trading-grafana`
- Avoid generic names like `db` or `cache` that won't tell you the project

### Docker network names
- One bridge per project: `trading-net`, `homelab-net`
- External networks (shared across compose files within a project) declared at top of each compose file

### Static IPs (when assigned)
- Trading rig machines: 192.168.0.90–99 range
- Future project machines: pick a contiguous range, document here
- Reserve in UDM DHCP, never overlap with the DHCP pool

### Secrets and credentials
- Store on disk at `/root/.smbcredentials/`, `~/trading/configs/secrets/`, or similar per-project paths
- Files always `chmod 600` and owned by root
- Never commit to Git, even private Gitea repos
- Use Docker secrets for compose-managed services (not env vars in plain compose files)

### Time / timezone
- All servers: `America/Chicago` (Central Time, matches your location)
- All logs in UTC for portability where reasonable
- Database timestamps: `TIMESTAMPTZ` always, never naive timestamps

---

## Section 6: Security baseline

Every machine on this network follows this baseline. Don't deploy a project that breaks these.

### OS hardening (Linux servers)
- SSH key-only authentication; password auth disabled
- Root login disabled
- UFW default-deny inbound, explicit allowlist for needed ports
- Fail2ban with systemd backend (Ubuntu 24.04+ doesn't write `/var/log/auth.log` by default)
- Unattended security updates enabled, automatic reboots disabled (manual reboot scheduling)
- `sudo` access requires password
- Per-machine `trader` user (or project-appropriate name) — no shared admin account

### Network security
- VPN-only remote access (no port-forwarding for SSH or services)
- UDM firewall default-deny inbound from WAN
- Internal services bind to `127.0.0.1` or LAN IPs only — never `0.0.0.0` without intentional firewall consideration
- Synology and other browser-accessible services use HTTPS

### Backup security
- Backups encrypted at rest (Synology SHR data, USB cold backup full-volume encrypted)
- Backup user `asrock-backup` on Synology has access only to `trading-backups` shared folder
- USB backup drive stored offsite, rotated quarterly
- Restore tested at least annually

### Container security
- Containers run as non-root where possible
- Containers expose ports only as needed (use bridge networks for internal-only services)
- Container images pulled from official registries or self-built; pinned to specific versions in production
- Secrets via Docker secrets mechanism, not environment variables in compose files
- Per-container resource limits where relevant (CPU, memory, file descriptors)

### Update cadence
- Security patches: automatic via unattended-upgrades (daily check)
- Major OS upgrades: deliberate, scheduled, after backup verification
- Docker images: project-by-project; pin versions; review upgrades for breaking changes
- Firmware (UDM, Synology): apply within a month of release unless breaking changes flagged

---

## Section 7: Shared services available across projects

Services running on this infrastructure that other projects can use.

### Currently running
| Service | Where | Purpose | How to use |
|---|---|---|---|
| (none yet) | | | Trading rig services come online during Phase 2 |

### Coming online in Phase 2 (trading rig context, but reusable)
| Service | Where | Purpose | Notes |
|---|---|---|---|
| Gitea | AsRock | Self-hosted Git | Available for any project's repos, not just trading |
| Prometheus + Grafana | AsRock | Metrics + dashboards | Available for monitoring any service across the network |
| Loki | AsRock | Log aggregation | Available for any project's logs |
| Synology File Station | Synology | File shares | Already in active use |

### Adding a project to existing services
- **Use Gitea for code:** create a new org/user on Gitea, push repos
- **Use Prometheus for metrics:** expose a `/metrics` endpoint, add a scrape config to Prometheus
- **Use Loki for logs:** point your service's log driver at Loki (or use a sidecar like Promtail)
- **Use Synology for files:** create a new shared folder if you need isolation from `trading-backups`

---

## Section 8: Maintenance windows

When can things go offline without breaking other projects?

- **AsRock:** during trading rig paper trading (Phases 2–4), reboots are low-impact. During live trading (Phase 5+), schedule reboots outside market hours (forex market closes Friday 5pm Eastern, reopens Sunday 5pm Eastern). Weekend reboots preferred.
- **Biostar:** powered off most of the time anyway; reboot freely when not actively training
- **Z820:** daily-driver, but reboots fine
- **Synology:** schedule DSM updates for low-impact times (e.g., overnight); typically 5–10 minutes downtime
- **UDM:** firmware updates trigger ~2 minute network outage; schedule when you're awake

### Coordination rule
If your project's maintenance window overlaps with a trading-rig-critical period (forex market open during live trading), check the trading rig project's status first.

---

## Section 9: Disaster recovery posture

Honest assessment of what would survive what.

| Failure | Impact | Recovery time |
|---|---|---|
| Single drive failure on Synology | None — SHR survives | Replace drive at convenience |
| AsRock NVMe failure | DB lost, recover from Synology backup | 1–2 hours: replace drive, restore latest pg_dump |
| AsRock motherboard failure | Trading rig offline | Days — RMA or replace board |
| Biostar failure | Research offline; trading continues | Days |
| Z820 failure | Daily-driver offline; trading continues | Days |
| Synology failure (catastrophic, both drives) | Backups lost, but live data still on AsRock | Days — buy replacement, restore from USB cold backup |
| UDM failure | Network down, all services unreachable | Hours — keep a spare router for fallback (currently no spare) |
| House fire / theft | Everything except offsite USB backup gone | Weeks — rebuild from offsite |
| Frontier outage | Starlink failover (automatic) | Seconds; public IP changes |
| Power outage > 4 hours | UPS depletes; everything off | Hours to recover after power restored |

### Known weak points
- **No spare UDM** — single network failure brings everything down. Worth keeping a basic backup router unconfigured but on the shelf.
- **No offsite real-time backup** — cold USB rotation has 3-month gaps. Acceptable for personal projects, would not be for business use.
- **No HA at the machine level** — trading rig has no automatic failover. Acceptable for hobby trading; not for institutional.

---

## Section 10: Project registry

Active and planned projects sharing this infrastructure.

| Project | Status | Primary machine(s) | Resource footprint |
|---|---|---|---|
| Trading rig | Phase 2 in progress | AsRock + Biostar + Z820 + Synology | Substantial |
| (other projects) | — | — | Add new rows as projects start |

When adding a project: list which machines it touches, what services it adds, and what resources (CPU/RAM/storage/network) it expects.

---

## Change log

- **v1.0 (2026-05-25):** Initial document. Captures shared infrastructure state as of trading rig Phase 1 complete and Phase 2 in progress. Network on Frontier 300/300 with Starlink failover via UDM, four-machine setup (AsRock, Biostar, Z820, Synology DS1221+), 192.168.0.0/24 subnet. Trading rig is the only active project; document is structured to onboard future projects cleanly.

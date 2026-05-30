# Available Hardware Infrastructure

**Owner:** [user]
**Location:** Plano, TX
**Purpose:** Shared resource inventory across personal projects. The trading rig is the primary occupant; this doc helps other projects discover what's available without breaking what's running.
**Last updated:** 2026-05-25

---

## How to use this document

Before starting a new project, scan four sections in order:

1. **Active machines** — what's running and what role each plays. Don't repurpose these without a deliberate migration.
2. **Available capacity within active machines** — can your project ride along on existing hardware (Docker container, additional service, shared storage)?
3. **Spare hardware** — components on hand that aren't in active use. Free to take, but check the "constraints" column.
4. **Network + power infrastructure** — shared resources every project will need to plug into.

Each section has a "before borrowing" checklist when relevant.

---

## Section 1: Active machines (in use, don't repurpose)

### AsRock H370M-HDV — "trading-server"
**Status:** active (24/7 when trading goes live)
**Primary use:** Trading rig database + live execution server
**IP:** 192.168.0.91
**OS:** Ubuntu Server 26.04 LTS

| Component | Spec | Headroom available? |
|---|---|---|
| CPU | Intel i5-9400, 6c/6t, 2.9/4.1 GHz, 65W | Yes — light CPU load; capacity for additional containerized services |
| RAM | 32GB DDR4-2666 (in transit; currently 8GB) | After upgrade: yes; before: tight |
| OS drive | Samsung 840 EVO 250GB SATA SSD | Limited — keep OS-only |
| DB drive | WD Black SN770 1TB NVMe (in PCIe-to-M.2 adapter) | Dedicated to TimescaleDB |
| GPU | None (PCIe x16 used by NVMe adapter) | None |
| Power | APC 3kVA enterprise UPS | Significant headroom |
| Network | Wired Gigabit | Yes |

**Can other projects use this machine?** Yes, for low-resource always-on services that don't compete with trading workload:
- Home automation backend (Home Assistant Container, Node-RED)
- Personal Git/wiki for non-trading projects (would share the existing Gitea)
- Network monitoring / observability for the LAN
- Light personal databases

**Before deploying anything here:**
- Confirm it runs as a separate Docker container under `trading-net` or its own bridge network
- Memory budget: don't exceed 4GB additional resident memory after 32GB upgrade lands
- Disk: write to a project-specific dir like `/srv/<project-name>/`, NEVER `/var/lib/postgresql`
- The 24/7 uptime SLA the trading bot needs applies — assume any reboot you trigger will get noticed

---

### Biostar TB360-BTC PRO 2.0 — "research-cluster"
**Status:** active (on-demand; powered off when not training)
**Primary use:** GPU training, ML research, parallel backtesting for trading rig
**IP:** 192.168.0.90
**OS:** Ubuntu Server 26.04 LTS

| Component | Spec | Headroom available? |
|---|---|---|
| CPU | Intel i5-9400, 6c/6t, 2.9/4.1 GHz, 65W | Yes — usually CPU-idle during GPU work |
| RAM | 32GB DDR4-3000 CL15 (running at 2666) | Yes — typically 50%+ free |
| OS drive | Kingston 240GB SATA SSD | Limited — keep OS + Docker images |
| M.2 slot | Empty | **Available** — can host additional NVMe for local data caching |
| GPUs | 6x RTX 3060 Ti (8GB GDDR6 each, 180W power limit) | Yes when not training |
| Power | HP 1200W server PSU (GPUs 1–5) + ARESGAME AGV650 650W 80+ Bronze (GPU 6 + board) | HP at 75%, ATX at 52% under full GPU load |
| Network | Wired Gigabit | Yes |
| Cooling | 3 intake + 3 exhaust fans in Rosewill 8-GPU 6U frame | Validated for 6 GPUs @ 180W; 8 not feasible |

**Can other projects use this machine?** Yes, with caveats:
- **GPU compute for non-trading workloads** — image generation (Stable Diffusion), LLM inference (smaller models, 7B–13B fit in 8GB), scientific computing, video transcoding (NVENC). Each GPU is independent, so projects can grab specific GPUs via `CUDA_VISIBLE_DEVICES`
- **Always-on services** — NO. This machine is meant to be powered off when not training to save electricity (~$120/year saved by not running idle)
- **Sustained 24/7 workloads** — only if you accept the power cost (~1.2 kWh per active hour at full load), and only if they coexist cleanly with training jobs

**Before deploying anything here:**
- Confirm GPU memory needs fit in 8GB per card (3060 Ti has no NVLink, GPUs are independent)
- For LLMs: 7B models fit comfortably; 13B is tight; anything 30B+ needs aggregation across GPUs which the x1 PCIe lanes won't support well
- For sustained workloads, talk to me about isolation strategy — ML training on the trading-data side is the priority occupant

---

### HP Z820 Workstation — "research-desktop"
**Status:** active (daily-driver workstation)
**Primary use:** Personal PC + research desktop for trading project (DB queries, ad-hoc analysis)
**IP:** 192.168.0.5
**OS:** Linux (Phase 1 in progress)

| Component | Spec | Headroom available? |
|---|---|---|
| CPU | 2x Intel Xeon E5-2640 (12 cores / 24 threads total, ~2.5GHz) | Yes — most workloads barely use it |
| RAM | 64GB ECC DDR3 | Yes — significant |
| Display GPU | Currently 3060 Ti (planned swap to RX 5700 XT) | For display only |
| Storage | Existing internal drives + Seagate Barracuda 8TB HDD | Yes — 8TB is mostly unused, currently designated as "research archive" |
| Power | 600VA UPS | Limited; covers clean shutdown only |
| Network | Wired Gigabit | Yes |
| Monitors | 2x 4K | Multi-tasking-friendly |

**Can other projects use this machine?** Yes, abundantly:
- It's a daily-driver workstation — anything you can do on a Linux desktop runs here
- The 8TB Seagate is mostly empty; use it for project storage (photos, video, datasets, archives)
- 64GB RAM means heavy local work (large datasets in pandas, local notebooks, big container stacks) all work without contention
- Two Xeons + 24 threads means parallel workloads (data processing, compilation, etc.) have room

**Before deploying anything here:**
- This is your PC — anything you install here affects your day-to-day. Treat it accordingly (snapshot before risky changes, etc.)
- The 600VA UPS is sized for clean shutdown, NOT sustained operation during an outage. Don't run anything mission-critical here that needs power resilience

---

### Synology DS1221+ NAS — "synology-nas"
**Status:** active (24/7)
**Primary use:** Backup target for trading rig + general home NAS
**IP:** 192.168.0.10
**Capacity:** 10.5TB SHR, 2.2TB free as of project start

| Component | Spec | Headroom available? |
|---|---|---|
| CPU | AMD Ryzen V1500B (4c/8t, embedded) | Modest — for file serving and light Docker |
| RAM | (Whatever your model ships with — usually 4GB DDR4 ECC) | Modest |
| Storage | 2-bay SHR, 10.5TB total | 2.2TB free; depends heavily on what else lives here |
| Protocol | SMB3 enabled, NFS available, plus DSM-native | Yes |

**Can other projects use this machine?** Yes, this is its job:
- **General file storage** — photos, videos, documents, project files across SMB/NFS
- **Time Machine target** for any Macs you have
- **Synology Photos** for photo backup from phones
- **Surveillance Station** for camera footage (DSM-native)
- **Docker containers** via Container Manager — lightweight services (Plex, Pi-hole, Vaultwarden, Nextcloud-on-DSM, etc.)
- **VPN endpoint** if you want a second VPN beyond the UDM
- **Hyper Backup destination** from other Synologies or remote systems

**Before deploying anything here:**
- The trading rig's `trading-backups` shared folder is hands-off — that has its own user (`asrock-backup`) and shouldn't be touched
- Capacity is the real limit. With 2.2TB free, big media archives or backup chains can fill quickly
- The DS1221+ Container Manager can run containers but the embedded Ryzen V1500B is modest — don't run heavy services here (do that on the Biostar or AsRock)
- DSM updates can require reboots; schedule for low-impact times

---

## Section 2: Available capacity within active machines

Summary of what's available without changing the existing setup:

| Resource | Where | Available capacity | Suitable for |
|---|---|---|---|
| Always-on compute (CPU + RAM) | AsRock | ~50% idle, ~16GB RAM after upgrade | Light Docker services |
| GPU compute (on-demand) | Biostar | 6x RTX 3060 Ti, 8GB each | ML inference, image gen, transcoding |
| Daily-driver compute | Z820 | Massive (24 threads, 64GB) | Anything desktop-class |
| Large slow storage | Z820 8TB Seagate | ~7.5TB free | Archives, media, datasets |
| Reliable shared storage | Synology 10.5TB SHR | 2.2TB free | Backups, files, media |
| Network bandwidth | Gigabit LAN | Plenty | Data transfer between machines |

---

## Section 3: Spare hardware (in storage, available)

These are components currently NOT in any active machine. Free to repurpose into other projects — just update this doc to reflect what's been taken.

### CPUs / Boards
| Item | Spec | Notes / constraints |
|---|---|---|
| (none currently) | | Both i5-9400s are in active use |

### Memory
| Item | Spec | Notes / constraints |
|---|---|---|
| 2x 4GB DDR4 | From AsRock pre-upgrade | Removed when 32GB kit arrives |

### Storage drives
| Item | Spec | Notes / constraints |
|---|---|---|
| Crucial P510 1TB NVMe | Gen5 with built-in heatsink | High-end drive; reserved for a future Gen5-capable system where it can stretch its legs |
| Seagate ST95005620AS 500GB | 2.5" SATA HDD | Old laptop drive, spinning rust — fine for offline backups, not for active workloads |

### GPUs
| Item | Spec | Notes / constraints |
|---|---|---|
| 2x RTX 3060 Ti | 8GB GDDR6, ~200W TDP (PNY/EVGA mix) | **Held as failure-replacement insurance for the active 6.** Strong recommendation to leave these in inventory rather than borrow; if one of the trading rig's active 6 dies during live trading, the spare is the difference between an afternoon swap and a multi-week procurement |
| RX 5700 XT (1) | AMD, 8GB GDDR6 | Earmarked for Z820 display swap (replacing the 3060 Ti currently in there). Free until that swap happens |
| RX 5700 XT (other quantity) | AMD, 8GB GDDR6 | Truly spare — could be used in another machine. Don't mix in the Biostar (avoid AMD/NVIDIA driver mixing) |

### Risers / cables
| Item | Spec | Notes / constraints |
|---|---|---|
| 2x PCIe risers | From original Rosewill 8-GPU kit | Spare from the 6-GPU configuration. Could be used for any project needing PCIe extension |

### Other components
| Item | Spec | Notes / constraints |
|---|---|---|
| LGA1151 CPU cooler | If extras on hand | Compatible with 8th/9th gen Intel |
| Network cables | Cat6/Cat6a | Plenty on hand |

---

## Section 4: Shared network + power infrastructure

These are foundation services every project plugs into. Don't reconfigure these without thinking through the impact.

### Network
| Component | Detail | Notes |
|---|---|---|
| Primary WAN | Frontier 300/300 Mbps symmetric fiber | Sufficient for most projects; bandwidth-hungry workloads (video conferencing, large model downloads) may compete |
| Backup WAN | Starlink, automatic failover via UDM | Failover IP changes — any project using outbound persistent connections (broker API, etc.) must handle reconnect |
| Router/firewall | UniFi Dream Machine (UDM) | Manages DHCP, firewall, VPN; reserve any new static IPs here |
| Switch | Ubiquiti 24-port PoE | Plenty of free ports |
| VPN | UDM-based VPN | All machines accessible from outside via VPN; new project endpoints should be added here if they need remote access |
| Subnet | 192.168.0.0/24 | LAN range |

### IP allocation (reserved)
| IP | Device |
|---|---|
| 192.168.0.1 | UDM (gateway) |
| 192.168.0.5 | Z820 |
| 192.168.0.10 | Synology |
| 192.168.0.90 | Biostar |
| 192.168.0.91 | AsRock |
| 192.168.0.0–4, 6–9, 11–89, 92–254 | Available for other projects (reserve in UDM if static) |

### Power infrastructure
| Component | Capacity | Use |
|---|---|---|
| APC 3kVA enterprise UPS | ~2700W max, hours of runtime at low loads | Dedicated to AsRock (trading server) |
| HP PDU surge-protected | High capacity | Biostar power (both PSUs); not UPS-protected |
| 600VA UPS | ~360W max, minutes of runtime | Z820 only, clean-shutdown only |
| Available outlets | (depends on your room) | Typical residential 15A circuits = 1800W max each |

**A note on power circuits:** sustained loads above ~1500W on a 15A residential circuit risk tripping the breaker. If you start a high-power project (mining, dedicated training rig, etc.) verify which physical circuit it'll share with existing equipment.

---

## Section 5: Constraints and project compatibility

### What this infrastructure is good at

- Always-on lightweight services (homelab apps, monitoring, DNS, VPN, file sharing)
- On-demand GPU compute (training, image gen, LLM inference at 7B–13B scale, video transcoding)
- Multi-machine projects with a primary/secondary pattern
- Anything that fits in 1-Gigabit LAN bandwidth
- Local-only or VPN-accessible services
- Storage-heavy projects up to a few TB

### What this infrastructure is NOT suited for

- Public-facing production services (you'd need real DNS + Let's Encrypt setup + UDM port forwarding + threat-model considerations)
- LLMs above ~13B parameters (GPU memory is the constraint)
- 10Gigabit-bandwidth workloads (LAN is Gigabit; would need switch + NIC upgrades)
- Extreme high-availability services (single failure domain — house power goes, everything goes except UPS-protected boxes briefly)
- Sustained 100% CPU/GPU loads that conflict with the trading rig's needs

### Constraints when sharing with the trading rig

| Trading rig phase | What other projects should avoid |
|---|---|
| Pre-deployment (now through Phase 4) | Few constraints — paper trading is forgiving |
| Live deployment (Phase 5+, planned 8+ weeks from Phase 4 end) | Don't reboot AsRock without coordination; don't run GPU jobs that competitively starve a backtest; don't saturate LAN during market hours |

---

## Section 6: Cross-project resource borrowing pattern

If you're starting a new project and want to borrow from this inventory:

1. **Check this doc first.** Skim active machines and spare hardware.
2. **For active-machine resource sharing:** add your service as a separate Docker container under its own bridge network or a shared one as appropriate; document it here under "what other projects are running on this machine" (add a section if you take meaningful resources)
3. **For taking spare hardware:** update Section 3 to remove the item (or mark "in use by [project]"); list any constraints your project introduces
4. **For static IPs:** reserve in UDM's DHCP page; update Section 4's IP allocation table here
5. **For sustained power loads:** check which circuit and plan accordingly

When in doubt: ask. Better to have a five-minute conversation than discover during a market open that your overnight project broke the trading bot.

---

## Section 7: Out-of-scope future hardware

Things that might exist later but don't currently:

- Dedicated machine learning workstation with newer GPUs (RTX 5090 or similar)
- 10 Gigabit LAN upgrade if any project needs it
- Additional Synology drives to expand the SHR pool past current ~10.5TB
- A real second machine for redundancy/disaster recovery off-site

When these get added, they go in Section 1 (Active machines). Tracking them as concepts now is just to remember they were considered.

---

## Change log

- **v1.0 (2026-05-25):** Initial document. Captures state after trading rig Phase 1 complete, AsRock Phase 2 in progress, Biostar GPU hardware validation complete (6x RTX 3060 Ti @ 180W locked), Z820 Phase 1 in progress, Synology DS1221+ active as backup target. Spare inventory reflects post-build state.

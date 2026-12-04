# Master application and service catalog

Sanitized extract of the December 2 handoff; historical snapshot, not a fresh audit.

Added December 2, 2026. This consolidates the recovered pre-deployment plan (May 22), the expanded November 24–25 roadmap, and later recorded additions through December 2. It restores the broader intended scope, including smart home, surveillance, maker, development and AI—not just the containers already deployed.

**How to read this list**
- Origin **Original** = present in the recovered pre-deployment assistant plan; it does not independently prove that the owner explicitly selected every alternative.
- Origin **Expanded** = recorded in the November 24–25 expanded catalog/reconciled roadmap; some are selected, others explicitly optional.
- Origin **Later** = subsequent request, selection or project recorded in this handoff/history.
- **Running** refers to the December 2 snapshot in section 4. **Planned** is intended scope without deployment evidence. **Historical** needs a fresh check. **Candidate** is discussion/evaluation, not an instruction to deploy.
- Priority is a consolidated continuation order based on dependencies and recorded decisions, not a verbatim historical ranking of every application. Within each category, rows run broadly from higher to lower priority.
- **P0:** keep the foundation reliable, protect data and repair access. **P1:** finish selected core apps and the next practical services. **P2:** subsequent planned workloads after stability/backup/resource gates. **P3:** optional experiments, conditional tools or long-term expansion. **Hold:** replaced, unresolved choice or not committed.
- Retain all entries when handing work over. An alternative is not an extra parallel installation, and a client application does not require a server container.

### Infrastructure, networking and remote access
| Priority | App/service | Purpose | Origin | Status / decision |
| --- | --- | --- | --- | --- |
| P0 | Proxmox VE | VM host and guest management | Original foundation | Existing; Commander host access needs recovery; audit current topology |
| P0 | TrueNAS, NFS and snapshots | Shared assets, media, datasets and storage recovery | Original foundation / Expanded recovery | Five NFS shares mounted; verify snapshot policy and NAS recovery coverage |
| P0 | Ubuntu core VM, Docker and Compose | Primary application runtime | Original foundation | Running; preserve stack separation and local database storage |
| P0 | Permanent router/firewall and resilient uplink | Remove KRASH ICS dependency | Expanded | Pending; no specific replacement firewall product is established here |
| P0 | Windows ICS detection/recovery | Maintain current temporary gateway | Existing / Expanded | Still required until permanent uplink; verify persistence and recovery |
| P0 | Tailscale Serve/Funnel | Private management and selected public access | Later / Existing | Configured; preserve private route inventory |
| P0 | Remote Desktop Commander | Direct administration with startup/reconnect supervision | Later | Core/KRASH online at snapshot; krashMox reconnection/persistence pending |
| P0 | AdGuard Home | LAN/container DNS and filtering | Original alternative, selected | Running; selected instead of Pi-hole |
| P0 | Nginx Proxy Manager | Reverse proxy and HTTPS routing | Original alternative, selected | Running; selected instead of Traefik |
| P1 | Guacamole | Browser remote-access gateway | Original | Planned; no deployment evidence |
| Hold | Pi-hole | DNS alternative | Original | Retained as original option; AdGuard Home is current implementation |
| Hold | Traefik | Reverse-proxy alternative | Original | Retained as original option; NPM is current implementation |

### Backup, restore and backup management
| Priority | App/service | Purpose | Origin | Status / decision |
| --- | --- | --- | --- | --- |
| P0 | Restic | Encrypted application/data backups | Expanded, selected | Operational jobs and documented restore tests; audit coverage of new stacks |
| P0 | Drive A off-pool replication | Independent copy of Restic snapshots | Expanded / Later | Scheduled job succeeded December 2; verify physical independence/capacity |
| P0 | Drive B / offsite recovery copy | Additional independent recovery destination | Expanded | Pending in roadmap; no completion evidence |
| P0 | Proxmox guest backups | HAOS/core VM recovery | Expanded | Production schedule documented for 604/606; freshly inspect host configuration |
| P0 | Application/database dumps and host/config backups | Consistent app state and rebuild information | Expanded | Timers successful; check all new services and preserve keys independently |
| P1 | Zerobyte | Restic-based backup management UI | Expanded, requested high-priority pilot | Planned isolated disposable-repository evaluation; do not take over production pruning |
| Hold | Proxmox Backup Server | Dedicated VM backup platform | Expanded / Legacy | Unreachable legacy setup; not dependable protection; revisit only after mapping dependencies |
| Hold | Duplicacy / Duplicati | Alternative backup engines | Expanded alternatives | Deferred as redundant with working Restic; not extra deployment requirements |

### Monitoring, dashboards, inventory and alerts
| Priority | App/service | Purpose | Origin | Status / decision |
| --- | --- | --- | --- | --- |
| P0 | Uptime Kuma | Availability and backup-freshness monitoring | Original / Expanded, selected | Running; verify current targets and notification delivery |
| P0 | Beszel and agent | Host metrics/history | Expanded, selected | Running; telemetry previously documented; validate alerts |
| P0 | ntfy + external heartbeat/outage check | Free push notifications, including core/uplink failure | Later | Discussed/deferred; external check must survive core being offline |
| P1 | Homepage | Main service launcher/dashboard | Later, selected | Running; chosen replacement for Homarr as primary dashboard |
| P1 | Portainer | Container/stack management | Expanded / Existing | Running; audit ownership/visibility of newer stacks |
| P1 | Scrutiny | Physical-disk health monitoring | Original / Expanded | Planned on disk-owning host/NAS; not merely core's virtual disk |
| P1 | WatchYourLAN | LAN device discovery/inventory | Original / Expanded | Planned; deploy on appropriate LAN segment |
| P1 | Homelable | Visual network topology/inventory | Expanded | Planned; complements Homepage rather than competing with launcher |
| P3 | Prometheus | Metrics collection | Original | Deferred until concrete need beyond Kuma/Beszel |
| P3 | Grafana | Metrics dashboards | Original | Deferred with Prometheus |
| P3 | Loki | Centralized logs | Original | Original planned scope; not deployed or newly approved |
| P3 | Netdata | Additional observability | Original / Expanded | Deferred; avoid overlapping monitoring without a concrete need |
| P3 | Glances | Interactive resource inspection | Expanded | Optional CLI; no dedicated stack required by this plan |
| Hold | Homarr | Earlier dashboard | Original / Existing | Still running; Homepage is preferred; retire only after review |
| Hold | TheOnePage | Previously discussed dashboard candidate | Expanded | Upstream identity unconfirmed; do not deploy a guessed image |

### Personal cloud, photos, passwords and productivity
| Priority | App/service | Purpose | Origin | Status / decision |
| --- | --- | --- | --- | --- |
| P0 | Nextcloud / Krashcloud | Files, audio projects, sharing and personal cloud | Original alternative, selected | Running; public access working; finish family/studio acceptance checks |
| P1 | Immich, including machine-learning component | Photo/video library and search | Original ML scope / Expanded full app | Four containers running; five-photo pilot complete; bulk import paused |
| P1 | Vaultwarden | Central password sync using Bitwarden clients | Original / Expanded | Planned after independent backups and emergency recovery plan |
| P1 | KeePassXC | Offline/portable password database option | Expanded | Separate option; not a Vaultwarden client or shared backend |
| P1 | LocalSend | Device-to-device transfers | Expanded | Planned client installations where useful; no core server needed |
| P1 | PairDrop | Browser-based file drops | Original / Expanded | Optional utility; no running deployment observed |
| P1 | MicroBin | Private temporary paste/file sharing | Expanded | Optional utility; expiry/quotas and private access required |
| P2 | Obsidian + Nextcloud note sync | Markdown knowledge vault | Original / Expanded | Client workflow planned; avoid simultaneous-edit conflicts |
| P2 | ClipCascade | Shared clipboard workflow | Original | Planned; no deployment evidence |
| P3 | Paperless-ngx | Document archive/workflow candidate | Expanded discussion | Candidate only; not a committed install |
| P3 | Syncthing | File-sync candidate | Expanded discussion | Candidate only; not a mandate to duplicate Nextcloud sync |
| Hold | OpenCloud | Original personal-cloud alternative | Original | Nextcloud selected; no separate OpenCloud deployment commitment |

Google Takeout, Google Drive and SSD/APFS migration are associated workstreams rather than additional server apps. Keep current holds and original-source protections in the recovery policy.

### Media, downloads and games
| Priority | App/service | Purpose | Origin | Status / decision |
| --- | --- | --- | --- | --- |
| P0 | Jellyfin | Media playback/library | Original | Running; validate actual playback |
| P0 | qBittorrent | Current download client | Later/current selection | Running; recurrent stalls need functional diagnosis |
| P0 | Sonarr | TV acquisition/library automation | Original | Running |
| P0 | Radarr | Movie acquisition/library automation | Original | Running |
| P0 | Prowlarr | Indexer management | Original | Running |
| P0 | FlareSolverr | Existing media-stack support | Existing implementation | Running; retain where currently needed |
| P1 | Invidious + companion/database | Self-hosted YouTube frontend | Later explicit request | Running; verify playback and playlist import |
| P1 | VueTorrent | Alternative UI for existing qBittorrent | Expanded | Planned; safe recreation/rollback window required; not a second client |
| P2 | Bazarr | Subtitle workflow | Original | Planned; no deployment observed |
| P2 | MeTube | Browser download utility | Original / Expanded | Planned candidate; no deployment observed |
| P2 | RomM | ROM library/game collection management | Original | Planned; no deployment observed |
| P3 | HolyArrs | Alternative/integrated media-stack evaluation | Expanded | Isolated trial only; do not replace working arr stack or share live management unsafely |
| Hold | Transmission | Original downloader option | Original | qBittorrent is current choice; not an instruction to run both |

The expanded roadmap also says “remaining arr” without naming every application. Bazarr is explicitly recoverable; do not invent Lidarr/Readarr or other selections without source evidence.

### Smart home, voice and device integrations
| Priority | App/service | Purpose | Origin | Status / decision |
| --- | --- | --- | --- | --- |
| P1 | Home Assistant OS | Home automation hub | Original, selected architecture | Dedicated Proxmox VM historically 604; preserve VM architecture; current integrations need review |
| P2 | Homebridge | Device ecosystem bridging | Original / Expanded | Planned |
| P2 | ESPHome | Embedded-device firmware/integrations | Original / Expanded | Planned |
| P2 | Willow | Voice-assistant component from original plan | Original | Planned candidate; exact hardware/integration still to verify |
| P2 | Nova | Separate voice assistant and homelab access project | Later | Windows project, not a confirmed core container; messaging/wake-word/voice work unresolved in recent history |
| P2 | OpenLinkHub | Linux Corsair lighting/controller integration | Later | Previously installed; LEDs remained unresolved; verify device ownership and actual lighting function |


### Surveillance and camera access
| Priority | App/service | Purpose | Origin | Status / decision |
| --- | --- | --- | --- | --- |
| P1 | Wyze local feeds / RTSP into Home Assistant | Camera access independent of vendor app where feasible | Later explicit request | Active design work; prefer supported/native feeds before custom development |
| P2 | Frigate | Surveillance/NVR candidate | Original | Choice against Viseron unresolved; not both by default |
| P2 | Viseron | Alternative surveillance/NVR candidate | Original | Choice against Frigate unresolved |
| P3 | tinyCam Pro | Possible camera-feed bridge | Later inquiry | Investigation only; no confirmed solution or deployment |

Confirm camera models, current firmware support, stream paths and hardware acceleration before committing the NVR architecture. Earlier plan grouped Frigate/Viseron under AI; this catalog groups them by surveillance purpose.

### AI, agents and knowledge
| Priority | App/service | Purpose | Origin | Status / decision |
| --- | --- | --- | --- | --- |
| P1 | Basic Memory | Markdown-backed AI memory/MCP | Expanded | Planned; verify client access and backups |
| P1 | Open WebUI | AI frontend | Expanded | Planned provider-first; avoid assuming local model capacity |
| P2 | Dedicated AI / Chaos VM | Isolated AI experimentation/runtime | Expanded | Recorded target architecture; capacity/GPU placement needs review |
| P2 | Ollama | Local model serving | Original / Expanded | Deferred pending GPU/RAM strategy |
| P2 | ComfyUI | Image-generation workflows | Original / Expanded | Planned; hardware/resource gate |
| P2 | Hermes Agent | Agent runtime | Expanded | Recorded roadmap item; no confirmed healthy deployment in snapshot |
| P3 | OpenClaw | Additional agent-platform candidate | Expanded discussion | Discussion-only; not a committed install |

Immich ML is already included with Immich above. Nova is listed with voice/device integration. Neither is evidence that a general local-LLM stack is operational.

### Maker, 3D printing and model management
| Priority | App/service | Purpose | Origin | Status / decision |
| --- | --- | --- | --- | --- |
| P2 | OctoPrint | Printer control/monitoring | Original | Planned after reliability gates; verify printer/controller connection |
| P2 | Obico | Printer monitoring/remote workflow | Original | Planned companion/candidate; confirm desired integration |
| P2 | Manyfold | 3D model collection management | Original | Planned |
| P2 | Spoolman | Filament inventory | Original | Planned |

### Automation, development, test systems and custom apps
| Priority | App/service | Purpose | Origin | Status / decision |
| --- | --- | --- | --- | --- |
| P1 | Spectral Soundworks app, database and portal | Business workflows and client access | Later explicit self-hosting request | Running; functional admin/client separation needs acceptance; before StageSync |
| P1 | Ansible | Reproducible host/VM configuration | Expanded | Inventory/playbook directory exists; operational completeness unverified |
| P1 | n8n | API/webhook automation | Expanded | Planned after backup/resource gates; local Postgres and fixed backed-up credential key |
| P2 | StageSync | Concert-video approval/publishing workflow | Later explicit self-hosting request | Pending confirmed deployment; preserve approval/publish separation |
| P2 | Development environments | Coding/build/test workloads | Expanded | Planned; specific services/runtimes not fully specified |
| P3 | UmbrelOS | Isolated app-platform evaluation | Expanded | Recorded separate-Proxmox-VM choice, later queue labels experimental; no production migration commitment |
| P3 | Windows / Hackintosh / Ubuntu test VMs | Separate test/workstation environments | Original/expanded VM scope | Historical guests include win11, macseq and other test VMs; verify actual inventory |
| P3 | World Monitor / WorldMonitor | Global news/markets/geopolitics dashboard | Original / Expanded | Optional experimental; not a homelab uptime monitor |

### What supersedes the early plan
- Selected paths: NPM over Traefik; AdGuard over Pi-hole; Nextcloud over OpenCloud; qBittorrent as current downloader; Homepage as primary launcher over Homarr.
- Keep Home Assistant in its own VM; Immich is selected on core. A separate AI/Chaos VM and isolated UmbrelOS evaluation remain later architecture items.
- Restic remains the backup engine. Zerobyte is an isolated management pilot; Duplicacy/Duplicati are deferred; PBS is not currently reliable.
- Kuma/Beszel first; Prometheus/Grafana/Netdata only if a concrete unmet need remains. Loki stays visible as original scope.
- Frigate versus Viseron remains a choice; OpenClaw/Paperless-ngx/Syncthing and TheOnePage are not silently promoted to committed installations.
- Original order was infrastructure → media → cloud, followed by the other workload groups. Current order must follow the recovery policy's reliability, recovery and resource gates because infrastructure/media/cloud are already substantially deployed.
- This is the recovered master catalog, not a verbatim copy of an original user-authored checklist. Where retrieval provided an earlier assistant plan rather than owner's exact approval, the entry remains labeled as original plan/candidate. Additional unnamed services cannot be reliably reconstructed.

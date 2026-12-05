# Architecture and recovery

## Documented design (December 2, 2026)

Proxmox virtualization, Ubuntu Docker/Compose application runtime, TrueNAS shared file storage over NFS, local SSD database state, and a dedicated Home Assistant VM. Tailscale private access and explicitly selected public application endpoints; management interfaces remain private. Separate Compose stacks for infrastructure, reverse proxy, cloud, media, smart home, AI, surveillance and maker workloads.

## Reliability priorities

- Replace workstation-dependent internet sharing with a resilient independent uplink; macOS Internet Sharing is live with an installed recovery daemon and verified scheduled NAT repair. Reboot, wake and bridge-loss recovery remain untested. See [gateway verification](macbook-gateway.md).
- Verify DNS from host and containers, NFS mount identity and application-user permissions before starting dependent containers.
- Bound Docker logs and review root filesystem growth. December 3 disk-full incident and requested daemon-wide log limit remain unverified in this import.
- Preserve active transfers; do not restart services or resume paused imports without checking activity and approval.
- Verify public cloud access, separate client/admin authorization, download behavior and monitoring alerts with functional tests.
- Preserve recovery timers, maintenance flags, and route-conflict protections. Never globally reset routes as a recovery shortcut.

## Backup policy

Restic encrypted application backups, database-consistent dumps, host configuration backups, independent off-pool replication and Proxmox guest backups. December 2 recorded successful scheduled jobs and historical restore tests; current coverage and offsite copy remain to verify. Legacy PBS is not dependable protection. Check retention, encryption key recovery, restore integrity and independent failure domains. Git is not a substitute for these backups.

## Acceptance gates

Functional tests, exposure checks, storage placement, restart persistence, bounded restore, alerts, rollback and updated documentation. Deploy the business application before the concert-video application. Preserve original audio and photo sources; only resume selected verified imports.

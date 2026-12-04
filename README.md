# Krashlab

Version-controlled homelab documentation and reproducible configuration templates. This public baseline is intentionally sanitized; it is not a complete backup or a live inventory.

- [Architecture and recovery](docs/architecture.md)
- [Service catalog](docs/service-catalog.md)
- [Import and synchronization checklist](docs/import-checklist.md)

Last documented service snapshot: 2026-12-02. On 2026-12-04 the Windows workstation was reachable, but the application VM and hypervisor remote agents were offline. No live server exports were captured during this import.

Keep credentials, host-specific addressing, private routes, personal data and backup payloads outside Git. Use private encrypted storage for those materials. Review changes before committing; never mirror a live configuration tree blindly.

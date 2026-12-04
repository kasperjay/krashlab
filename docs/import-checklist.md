# Source import and synchronization

## Initial import status (2026-12-04)

- [x] Recover December 2 handoff and master service catalog; publish sanitized documentation.
- [ ] Export reviewed Compose files and environment-variable templates from the application VM.
- [ ] Export recovery scripts, system/user service and timer units, backup scripts, Ansible inventory templates and deployment documentation.
- [ ] Export hypervisor guest configuration templates, storage and backup policy; verify NAS topology and dataset configuration.
- [ ] Recover Windows internet-sharing scripts (protected directory inaccessible during initial import) and document macOS migration.
- [ ] Port existing Nextcloud access checker to explicit local configuration, review public exposure behavior and test before publishing/deploying.
- [ ] Verify full inventory and compare source files across devices; establish a local clone on each management device.

## Suggested layout

`docs/`, `stacks/`, `automation/`, `proxmox/`, `truenas/`, `network/`, `scripts/`, `systemd/`.

## Change workflow

Pull before editing; make small reviewed commits; validate Compose syntax, scripts and unit files; scan staged content for secrets and private details; push without force; verify the remote commit. Keep host-specific settings in ignored local files or an encrypted private store. Never include raw environment files, authentication material, private endpoint maps, application databases or personal migration manifests. Review repository visibility before importing operational detail. Do not treat placeholders as deployable configurations.

Source availability: workstation online, application VM and hypervisor remote agents offline on December 4. Original full handoff and local Nextcloud access files remain outside this public repository. No services changed.

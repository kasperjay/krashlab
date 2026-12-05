# MacBook gateway verification

## Verified on December 5, 2026

The MacBook is the active interim gateway. Internet Sharing's bridge retains its Apple-assigned address and the existing homelab gateway alias. IPv4 forwarding is enabled, and the default uplink is Wi-Fi. Authenticated, read-only PF inspection confirmed that NAT covers both subnets in the Internet Sharing IPv4 anchor. No PF rules were changed during this session.

Dedicated SSH aliases for the hypervisor and application VM were created after confirming that the user's SSH config did not exist. Both aliases successfully authenticated using the existing dedicated key and strict host-key checking. Private keys were not exported. A NAS SSH alias remains pending verification of its login and host identity.

Both servers resolved IPv4 DNS and reached an external IP with two successful probes each. These are point-in-time connectivity checks, not availability guarantees. The application VM reported 28 running containers. Nextcloud reported installed, maintenance disabled and no database upgrade required; authenticated client upload/download behavior was not tested.

## Storage

The application VM's five NFSv4 shares (application data, backups, downloads, media and shared data) were mounted from the expected NAS, returned capacity information and passed directory-read checks. Application-user write permissions and restore integrity were not tested.

The hypervisor's current NAS backup storage was active. Its legacy NAS storage entry and legacy backup-server entry were inactive; the latter timed out. These entries were left unchanged. The NAS, application and home-automation guests were running.

## Persistent recovery remains blocked

A narrowly scoped recovery helper and launch daemon were prepared locally. The shell and plist passed syntax checks. The intended behavior is to check every 30 seconds, require the expected active Internet Sharing bridge, Ethernet member, Wi-Fi default route, forwarding and existing PF anchor hook, then restore only the gateway alias and a dedicated NAT anchor. Unexpected prefix or dedicated-anchor contents cause refusal. The helper does not enable sharing, globally reload PF, flush Apple rules or change server addresses.

Installation was denied by macOS with `Operation not permitted` when the authenticated administrator process tried to read the staged installer. The underlying privacy/access cause was not established. The installer did not execute, and the expected installed helper and launch-daemon files are absent. No workaround or relocation was attempted to bypass the denial. The original Desktop Commander command restrictions were preserved and the temporarily removed `sudo` block was restored.

Recovery is **not installed or runtime-tested**. Reboot, wake, alias-loss and sharing-toggle recovery remain unverified. Keep the MacBook awake with Internet Sharing enabled until this is resolved or a separate router takes over.

After the access restriction is resolved through the normal macOS permission process, review the staged files again. Capture the root and Apple anchor rules before installation, test repeated execution, test recovery of only the dedicated anchor, and compare Apple/root rules afterward. Recheck server DNS, internet and storage. Schedule disruptive recovery tests with local access and a rollback route available. Remove the daemon through launchd before removing its helper; flush only its dedicated anchor if rolling back, preserving the currently working gateway alias and Apple-managed NAT.

## Migration archive and upload

The Windows source workstation was offline in Desktop Commander. A read-only search inside Nextcloud's local data tree found no matching migration directory through depth seven, nor the expected recovery archive, checksum or inventory names through depth five. This bounded search does not establish absence from external storage, another destination or deeper paths.

Archive completion, integrity, encryption-key recovery and upload remain unverified. Reconnect the source workstation, inspect packing/test logs, compare the recorded archive checksum with the uploaded object, and verify download/decryption using the separately held key. Do not upload recovery keys with the archive. Git contains only this sanitized status record, not private manifests or backup payloads.

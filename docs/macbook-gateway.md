# MacBook gateway verification

## Verified on December 5, 2026

The MacBook is the active interim gateway. Internet Sharing's bridge retains its Apple-assigned address and the existing homelab gateway alias. IPv4 forwarding is enabled, and the default uplink is Wi-Fi. Authenticated PF inspection confirmed that NAT covers both subnets in the Internet Sharing IPv4 anchor. A separate, narrowly scoped recovery anchor is now installed; Apple's existing rules and the root NAT ruleset were preserved.

Dedicated SSH aliases for the hypervisor and application VM were created after confirming that the user's SSH config did not exist. Both aliases successfully authenticated using the existing dedicated key and strict host-key checking. Private keys were not exported. A NAS SSH alias remains pending verification of its login and host identity.

Both servers resolved IPv4 DNS and reached an external IP with two successful probes each. These are point-in-time connectivity checks, not availability guarantees. The application VM reported 28 running containers. Nextcloud reported installed, maintenance disabled and no database upgrade required; authenticated client upload/download behavior was not tested.

## Storage

The application VM's five NFSv4 shares (application data, backups, downloads, media and shared data) were mounted from the expected NAS, returned capacity information and passed directory-read checks. Application-user write permissions and restore integrity were not tested.

The hypervisor's current NAS backup storage was active. Its legacy NAS storage entry and legacy backup-server entry were inactive; the latter timed out. These entries were left unchanged. The NAS, application and home-automation guests were running.

## Persistent recovery installed

A narrowly scoped recovery helper and launch daemon are installed. The shell and plist passed syntax checks. The daemon runs at load and every 30 seconds, requires the expected active Internet Sharing bridge, Ethernet member, Wi-Fi default route, forwarding and existing PF anchor hook, then restores only the gateway alias and a dedicated NAT anchor. It refuses to overwrite an unexpected prefix or dedicated-anchor contents. The helper does not enable sharing, globally reload PF, flush Apple rules or change server addresses.

The initial AppleScript administrator-helper attempt failed at the Documents-folder permission check. The user confirmed that Terminal already had Full Disk Access and explicitly authorized running the reviewed installer there. Installation succeeded using local administrator authentication in Terminal, without changing macOS privacy settings or moving files to evade the check. The helper is root:wheel mode 755; its rules and launch-daemon plist are root:wheel mode 644. Desktop Commander's original command blocklist, including `sudo`, was restored afterward.

Verification passed: repeated helper execution, dedicated-anchor removal and immediate recovery, and dedicated-anchor removal followed by automatic scheduled recovery in six seconds. Root and Apple NAT snapshots matched before and after both tests. The existing Apple-managed homelab NAT remained active during testing. Launchd reported repeated runs with exit code zero. Both servers passed internet and DNS checks after installation, and all five application-VM NAS directories remained readable. Internet access also passed after the scheduled recovery test.

Reboot, wake, alias-loss and sharing-toggle recovery remain untested. The daemon registration is persistent, but it depends on Internet Sharing recreating the expected bridge and enabling forwarding/PF. Keep the MacBook awake with sharing enabled for service availability. Schedule disruptive recovery tests with local access and a rollback route available. Remove the daemon through launchd before removing its helper; flush only its dedicated anchor if rolling back, preserving the currently working gateway alias and Apple-managed NAT.

## Migration archive and upload

The Windows source workstation was offline in Desktop Commander. A read-only search inside Nextcloud's local data tree found no matching migration directory through depth seven, nor the expected recovery archive, checksum or inventory names through depth five. This bounded search does not establish absence from external storage, another destination or deeper paths.

Archive completion, integrity, encryption-key recovery and upload remain unverified. Reconnect the source workstation, inspect packing/test logs, compare the recorded archive checksum with the uploaded object, and verify download/decryption using the separately held key. Do not upload recovery keys with the archive. Git contains only this sanitized status record, not private manifests or backup payloads.

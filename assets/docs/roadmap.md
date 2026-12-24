# Roadmap and Completion Criteria

Living list as of 24 December 2026. Recorded progress and proposed milestones are distinct. These are suggested next steps, not approvals to change equipment.

| Area | State | Completion evidence / next gate |
|---|---|---|
| Wired VLAN migration | Deployed in latest supplied map | Preserve current switch and bridge assignments; verify persistence and intended access after reboot |
| HP memory upgrade | Verified | Two 8 GB DDR4 modules and 14 GiB usable; measure peaks with both VMs running |
| Minecraft | Working locally and externally, reported | Confirm backups, graceful save/restore, DDNS refresh and whitelist/authentication settings |
| Vaultwarden | Docker + private HTTPS working, reported | Scheduled encrypted off-host backup and independent test restore; review only-owner access before adding family |
| Development isolation | Recorded restricted policy | Repeat allowed/denied path matrix, including IPv6; preserve key-only SSH |
| OpenWrt update | Backup and image creation reported/shown | Confirm installed version, retained firewall/VLAN/DNS configuration and external service access |
| Retired assistant | Deleted | Review and retire unused port 8000 permissions after checking dependencies |
| DNS | Filtering and fallback demonstrated | Repeat post-upgrade tests; decide how to handle unfiltered fallback and bypass paths |
| Monitoring | Proposed | Establish limited WAN/forward logs, useful service checks, retention and review before adding more tools |
| Recovery | Incomplete evidence | Inventory guest and service backups, retain copies outside the hosts, document and test restoration |

## Optional later projects

Nginx Proxy Manager, media/file sync, additional machine-learning workloads and central monitoring remain possible additions. They are not represented as deployed. Consider current load, power, storage and isolation requirements before assigning another guest. The user's development VM already provides a separate place for application experimentation. Avoid putting a development workload on the password-manager host merely to reuse spare resources.

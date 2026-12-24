# Roadmap and Completion Criteria

My progress and what I want to work on next, as of 24 December 2026. I am keeping this list so I can finish and verify the things I have already built before adding too many new services.

| Area | State | What I still want to check or complete |
|---|---|---|
| Wired VLAN migration | Done | Preserve current switch and bridge assignments; verify persistence and intended access after reboot |
| HP memory upgrade | Verified | Two 8 GB DDR4 modules and 14 GiB usable; measure peaks with both VMs running |
| Minecraft | Working locally and externally | Confirm backups, graceful save/restore, DDNS refresh and whitelist/authentication settings |
| Vaultwarden | Docker + private HTTPS working | Scheduled encrypted off-host backup and independent test restore; review only-owner access before adding family |
| Development isolation | Configured | Repeat allowed/denied path matrix, including IPv6; preserve key-only SSH |
| OpenWrt update | Backup and new image ready | Confirm installed version, retained firewall/VLAN/DNS configuration and external service access |
| Retired assistant | Deleted | Review and retire unused port 8000 permissions after checking dependencies |
| DNS | Filtering and fallback demonstrated | Repeat post-upgrade tests; decide how to handle unfiltered fallback and bypass paths |
| Monitoring | Proposed | Establish limited WAN/forward logs, useful service checks, retention and review before adding more tools |
| Recovery | Still to finish | Inventory guest and service backups, retain copies outside the hosts, document and test restoration |

## Optional later projects

Some projects I would like to explore later are Nginx Proxy Manager, file syncing, media services, machine-learning experiments and central monitoring. I already have a separate VM for development, so I can start experimenting there. Before adding more services, I want to have a better idea of the current RAM and disk usage on both hosts.

# Documentation Changelog

## 24 December 2026 — December topology and deployed services

Quite a few things have changed since my last update in October. Here is what I added to the documentation:

- Finished the wired VLAN migration and documented my current Management, Homelab, Trusted and Development networks and separate Guest Wi-Fi.
- Added the current ES205G port assignments and the VLAN-aware bridge on the HP.
- Upgraded the HP to 16 GB RAM. Added Minecraft and the development VM there, plus Vaultwarden on the VAIO using LXC, Docker and Tailscale Serve.
- Removed my old local AI assistant from the active service list. Its old firewall rules still need cleanup.
- Added my notes on Minecraft port forwarding through both routers, DNS filtering, DNS rebind protection and OpenWrt upgrade preparation.
- Updated my configuration journal, test results, roadmap and notes for next time.

I still have a few checks to finish, especially backups, reboot persistence, the installed OpenWrt version and additional isolation tests.

## 11 October 2026 — staged VLAN design

Recorded Guest Wi-Fi separation, proposed Homelab VLAN 10 and Trusted VLAN 20, switch port planning and migration gates. The original chapters 19–26 preserve that point in time; the December topology supersedes its proposed endpoint assignments.

## 6–8 October 2026 — initial infrastructure

Recorded OpenWrt and switch installation, native AdGuard and Tailscale deployment, HP Proxmox installation and separate-host management through PDM, DNS fallback tests and preliminary LAN observations. See the [journal](configuration-journal.md) and [evidence](evidence.md) for historical details.

# Documentation Changelog

## 24 December 2026 — December topology and deployed services

Based on the network map dated 19 December plus prior setup and test reports:

- Replace the staged October VLAN description with the deployed management, Homelab, Trusted and Development VLAN layout and separate Guest bridge.
- Document the ES205G port map and compute host's VLAN-aware bridge, including untagged VLAN 10 and tagged VLAN 30 over one physical link.
- Record the HP RAM upgrade, Minecraft VM, restricted development VM and Vaultwarden LXC + Docker + Tailscale Serve architecture.
- Mark the former local AI assistant deleted; distinguish its old firewall entries from active services.
- Document the double-NAT Minecraft forwarding path, historical DNS blocking/rebind observations, firmware update preparation and remaining verification gaps.
- Append historical milestones and sanitized measurements, restore missing handoff/roadmap links, and clarify screenshot/privacy handling. No new original media, logs or private configuration exports are included.

This is a documentation refresh, not a live configuration or health audit. Raw evidence and private endpoints are excluded. The earlier baseline was repository commit `32955f5f9a0b182437d172745c64441670471ce0`.

## 11 October 2026 — staged VLAN design

Recorded Guest Wi-Fi separation, proposed Homelab VLAN 10 and Trusted VLAN 20, switch port planning and migration gates. The original chapters 19–26 preserve that point in time; the December topology supersedes its proposed endpoint assignments.

## 6–8 October 2026 — initial infrastructure

Recorded OpenWrt and switch installation, native AdGuard and Tailscale deployment, HP Proxmox installation and separate-host management through PDM, DNS fallback tests and preliminary LAN observations. See the [journal](configuration-journal.md) and [evidence](evidence.md) for historical details.

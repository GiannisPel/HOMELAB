# Micro Homelab — Network Engineering Journal

My homelab is a personal project where I get hands-on experience with networking, Linux, virtualization and self-hosting. I use this repository to keep track of what I build, why I configure things a certain way, the problems I run into and what I still need to improve.

Last updated: **24 December 2026** (network layout from 19 December).

**Note:** I use example IP addresses and hostnames here instead of publishing my actual network addresses, account details and private URLs. `192.0.2.0/24` represents Homelab, `198.51.100.0/24` represents the ISP transit network, and `203.0.113.0/24` represents Guest. Management, Trusted and Development use symbolic placeholders for three additional distinct `/24` subnets. These are examples, so actual IP addresses need to be substituted before using any configuration. See [privacy notes](docs/privacy.md).

## Where I am now

Since October, I have finished moving the wired devices to their own VLANs, upgraded the HP mini PC from 8 to 16 GB of RAM and set up both Minecraft and Vaultwarden. I also added a separate VLAN for development so I can work on projects remotely without giving the VM access to the rest of my network. The VAIO continues to host my lightweight infrastructure, while the HP handles the VMs.

1. [Current architecture](docs/architecture.md) — physical links, VLANs, DNS and failure dependencies.
2. [VLAN and firewall runbook](docs/vlan-migration.md) — switch configuration, firewall rules and tests.
3. [Service operations](docs/services.md) — Minecraft, Vaultwarden, development and retired AI workload.
4. [Session handoff](docs/HANDOFF.md) — my notes for the next maintenance session.

## Network overview

```mermaid
flowchart TD
    ISP["ISP gateway"] -->|"Wi-Fi / wwan"| R["Cudy WR3000 / OpenWrt"]
    R -->|"LAN1: U1, T10/20/30"| S["Omada ES205G"]
    R --> G["Guest Wi-Fi"]
    S -->|"Port 2: U10"| V["VAIO / pve-core"]
    S -->|"Port 3: U10, T30"| H["HP / pve-compute"]
    S -->|"Port 5: U20"| D["Trusted desktop"]
    V --> A["AdGuard, Tailscale, PDM, Vaultwarden"]
    H -->|"VLAN 10"| M["Minecraft VM 110"]
    H -->|"VLAN 30"| B["Development VM 100"]
```

U = untagged; T = tagged. Port 4 is spare (untagged VLAN 10). Switch management remains on VLAN 1 in its own subnet. The compute host uses a VLAN-aware `vmbr0` bridge, carrying its management and both guests over one cable.

## Hardware and roles

| Device | Hardware | Role |
|---|---|---|
| ISP gateway | Existing ISP router | Upstream internet and NAT |
| Lab router | Cudy WR3000 v1 | DHCP, DNS forwarding, routing, firewall and Wi-Fi |
| Switch | TP-Link Omada ES205G, five Gigabit Ethernet ports | VLAN membership and Ethernet connectivity |
| Core host (`pve-core`) | Sony VAIO, Pentium B950, 4 GB installed RAM | Infrastructure LXCs; no usable `/dev/kvm` at last check |
| Compute host (`pve-compute`) | HP EliteDesk 705 G4 DM, Ryzen 5 PRO 2400G, 16 GB DDR4, 256 GB NVMe | Minecraft and development VMs |
| Workstation | Wired Windows desktop | Administration and VS Code Remote SSH |

I upgraded the HP with two 8 GB DDR4 modules, running at 2667 MT/s. `free -h` showed 14 GiB of usable RAM after the upgrade. I manage both Proxmox hosts through PDM, but they are independent machines. I have not set up a PVE cluster. The VAIO battery only keeps the laptop powered, so it does not act as a UPS for my whole network.

## Network and service inventory

| Segment | VLAN | OpenWrt device / zone | Documentation subnet / gateway |
|---|---:|---|---|
| ISP transit | — | `wwan` / `wan` | `198.51.100.0/24` / `198.51.100.1` (ISP) |
| Management | 1 | `br-lan.1` / `lan` | `<MGMT_NET>/24` / `<MGMT_GW>` |
| Guest Wi-Fi | — | `br-guest` / `guest` | `203.0.113.0/24` / `203.0.113.1` |
| Homelab | 10 | `br-lan.10` / `homelab` | `192.0.2.0/24` / `192.0.2.1` |
| Trusted | 20 | `br-lan.20` / `trusted` | `<TRUSTED_NET>/24` / `<TRUSTED_GW>` |
| Development | 30 | `br-lan.30` / `dev` (documentation alias) | `<DEV_NET>/24` / `<DEV_GW>` |

| Role | Host / guest | Documentation endpoint | Last recorded status |
|---|---|---|---|
| Switch management | VLAN 1 | `<MGMT_SWITCH>`; HTTP 80 | Last known placement |
| Core PVE | VAIO | `192.0.2.3`; HTTPS 8006, SSH 22 | Running at last check |
| Compute PVE | HP | `192.0.2.4`; HTTPS 8006, SSH 22 | Running at last check |
| AdGuard Home | Core CT 100 | `192.0.2.5`; DNS 53, dashboard 80 | Running; DNS blocking and fallback tested |
| AI-memory guest | Core CT 101 | DHCP | Stopped at last check |
| Tailscale subnet router | Core CT 102 | `192.0.2.6` | Remote access working at last check |
| Vaultwarden | Core CT 103 | `<VAULT_IP>`; tailnet HTTPS 443 | Docker healthy; private HTTPS working |
| PDM | Core CT 200 | `192.0.2.10`; HTTPS 8443 | Both hosts online at last dashboard check |
| Minecraft | Compute VM 110 | `<MINECRAFT_IP>`; TCP 25565 | Local and external connections tested |
| Development | Compute VM 100 | `<DEV_VM>`; SSH 22 | Debian 13; VLAN 30, DHCP reservation, key-only SSH |
| Trusted desktop | VLAN 20 | `<TRUSTED_PC>` | DHCP reservation; administration and remote development |
| Former AI assistant | Previously on compute host | — | Removed |

## Current operating state

- **Segmentation:** I have separate networks for management, homelab services, my desktop, development and guest Wi-Fi. The development VM has restricted internet access and should not be able to initiate connections to my other internal networks. Its web access is restricted by IP ranges and ports, not by domain.
- **DNS:** clients query the Cudy, which forwards to AdGuard. I also configured a public fallback so DNS can still work if AdGuard is down. The trade-off is that filtering is bypassed during fallback.
- **Remote access:** I configured both routers to forward TCP 25565 to the Minecraft VM. For Vaultwarden I use Tailscale Serve and keep the service private to my tailnet.
- **Firmware and updates:** I downloaded an OpenWrt configuration backup and prepared the 25.12.6 Attended Sysupgrade image. My last saved version check shows 25.12.5, so I still need to record the version after upgrading. The VAIO last showed PVE 9.3.0 / manager 9.3.1; I need to check the HP version again.
- **Next:** work on backup and recovery, check that everything survives reboots, test IPv6 and guest isolation more thoroughly, and remove any unused rules left over from my former AI assistant. See the [roadmap](docs/roadmap.md).

I keep configuration plans separate from test results in the journal. The versions and resource figures here come from my last checks and may change as I update the lab.

## Documentation index

- [Architecture, DNS and availability](docs/architecture.md)
- [Configuration journal — historical chapters and later milestones](docs/configuration-journal.md)
- [Sanitized observations and tests](docs/evidence.md)
- [VLAN and firewall runbook](docs/vlan-migration.md)
- [Service operations](docs/services.md)
- [Session handoff](docs/HANDOFF.md)
- [Future goals and completion criteria](docs/roadmap.md)
- [Update history](docs/changelog.md)
- [Privacy notes](docs/privacy.md)
- [Screenshot handling](assets/screenshots/README.md)

References: [OpenWrt device information](https://openwrt.org/toh/hwdata/cudy/cudy_wr3000_v1), [OpenWrt DSA](https://openwrt.org/docs/guide-user/network/dsa/converting-to-dsa), [ES205G support](https://support.omadanetworks.com/en/product/es205g/v1/), [PDM documentation](https://pdm.proxmox.com/docs/), [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737).

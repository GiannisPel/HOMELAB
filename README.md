# Micro Homelab — Network Engineering Journal

A small homelab for learning routing, switching, DNS, virtualization, remote administration and service operations. Documentation refreshed **24 December 2026**, using the latest supplied network map dated **19 December 2026** and earlier setup/test reports.

**Public, anonymized edition:** All deployment addresses, host identities, account details and private service URLs are replaced or omitted. `192.0.2.0/24` represents Homelab, `198.51.100.0/24` represents the ISP transit network, and `203.0.113.0/24` represents Guest. Management, Trusted and Development use symbolic placeholders for three additional distinct `/24` subnets. These are documentation values, not deployment settings. VLAN numbers do not determine IP addresses. See [privacy notes](docs/privacy.md).

## Resume here

The wired VLAN migration is complete in the last reported topology. The core host runs lightweight infrastructure; the compute host now runs a Minecraft server VM and a separate development VM with restricted network access.

1. [Current architecture](docs/architecture.md) — physical links, VLANs, DNS and failure dependencies.
2. [VLAN and firewall runbook](docs/vlan-migration.md) — deployed membership, observed policy and validation gaps.
3. [Service operations](docs/services.md) — Minecraft, Vaultwarden, development and retired AI workload.
4. [Session handoff](docs/HANDOFF.md) — outstanding checks and sensible next steps.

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

The HP RAM upgrade was verified: two 8 GB DDR4 modules, configured at 2667 MT/s; Linux reported 14 GiB usable. The VAIO battery powers only the laptop. PDM aggregates two independent hosts; no PVE cluster or HA configuration is recorded.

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
| Core PVE | VAIO | `192.0.2.3`; HTTPS 8006, SSH 22 | Running at last report |
| Compute PVE | HP | `192.0.2.4`; HTTPS 8006, SSH 22 | Running at last report |
| AdGuard Home | Core CT 100 | `192.0.2.5`; DNS 53, dashboard 80 | Deployed; blocking and fallback observed |
| AI-memory guest | Core CT 101 | DHCP | Last seen stopped |
| Tailscale subnet router | Core CT 102 | `192.0.2.6` | Deployed; remote connection reported |
| Vaultwarden | Core CT 103 | `<VAULT_IP>`; tailnet HTTPS 443 | Docker healthy; private HTTPS and account setup reported |
| PDM | Core CT 200 | `192.0.2.10`; HTTPS 8443 | Deployed; earlier two-host dashboard verified |
| Minecraft | Compute VM 110 | `<MINECRAFT_IP>`; TCP 25565 | Private and external connections reported working |
| Development | Compute VM 100 | `<DEV_VM>`; SSH 22 | Debian 13; VLAN 30, DHCP reservation, key-only SSH |
| Trusted desktop | VLAN 20 | `<TRUSTED_PC>` | DHCP reservation; administration and remote development |
| Former AI assistant | Previously on compute host | — | Deleted; no active service claimed |

## Current operating state

- **Segmentation:** management, Homelab, Trusted and Development VLANs are deployed in the supplied December map; Guest has a separate wireless bridge. The development VM can initiate only limited WAN traffic plus router DNS/DHCP. Public web access is port-based, not a domain allowlist.
- **DNS:** clients use their own Cudy gateway; the router forwards to AdGuard with a public fallback in the recorded design. The fallback can bypass filtering. The local-AI DNS rebind warning was understood; a local exception was deferred.
- **Public access:** Minecraft Java has a TCP 25565 forwarding path through both IPv4 NAT routers. Vaultwarden uses Tailscale Serve; no public Vaultwarden forwarding is recorded.
- **Firmware:** OpenWrt 25.12.5 was last confirmed; an Attended Sysupgrade image for 25.12.6 was built after a configuration backup. Successful installation was not confirmed. VAIO later reported PVE 9.3.0 / manager 9.3.1; compute-host version needs a fresh check.
- **Remaining:** backup/restore coverage, firmware/power-cycle verification, complete IPv6 and guest-peer isolation tests, and review of the retired assistant's remaining port 8000 rules. See the [roadmap](docs/roadmap.md).

“Shown” means user-supplied output or configuration evidence. “Reported” means user confirmation. “Last recorded” is a checkpoint, not a live health check. Recommendations and pending tests do not establish deployment.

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



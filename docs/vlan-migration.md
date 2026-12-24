# VLAN and Firewall Runbook

**Updated: 19 December 2026.** I have completed the wired migration and added a separate development VLAN since the October plan. This page is my reference for the current layout. The earlier steps are in [journal chapters 19–26](configuration-journal.md#19--guest-wi-fi-and-subnet-separation) and Git history. I use example addresses and `dev` as a shortened alias for the development zone.

## Layer 2 and Layer 3 responsibilities

- ES205G: VLAN membership, tagged/untagged egress, PVID on untagged ingress, management VLAN.
- Cudy: DSA bridge VLAN devices, gateways, DHCP and DNS, inter-zone routing and firewall.
- Proxmox: guest NICs and VLAN-aware bridging on the compute host. Same-VLAN traffic bypasses the routed firewall.

| Port | Connection | PVID | Untagged | Tagged |
|---|---|---:|---|---|
| 1 | Cudy LAN1 | 1 | 1 | 10, 20, 30 |
| 2 | Core host | 10 | 10 | — |
| 3 | Compute host | 10 | 10 | 30 |
| 4 | Spare / unused | 10 | 10 | — |
| 5 | Trusted desktop | 20 | 20 | — |

I enabled ingress checking on all five ports. Cudy LAN2/LAN3 are currently unused and belong to VLAN 1. I ended up keeping switch management on VLAN 1 in its own subnet. I still need to recheck its gateway and startup configuration.

| Segment | OpenWrt device | Zone | Gateway documentation value |
|---|---|---|---|
| ISP transit | `wwan` | `wan` | `198.51.100.1` (upstream router) |
| Management | `br-lan.1` | `lan` | `<MGMT_GW>` |
| Guest | `br-guest` | `guest` | `203.0.113.1` |
| Homelab | `br-lan.10` | `homelab` | `192.0.2.1` |
| Trusted | `br-lan.20` | `trusted` | `<TRUSTED_GW>` |
| Development | `br-lan.30` | `dev` (alias) | `<DEV_GW>` |

I allow general WAN forwarding from `lan`, `guest`, `homelab` and `trusted`. The development zone only has the specific exceptions below. I still need to finish documenting the current router-input and IPv6 policies for the other zones.

## Compute bridge

Port 3 carries VLAN 10 untagged and VLAN 30 tagged on one Ethernet link. `nic0` connects to VLAN-aware `vmbr0`. Host management and Minecraft VM 110 are untagged; development VM 100 has `net0` tag 30. Debian sees ordinary frames on `ens18`. A Linux bridge PVID 1 on the untagged path is compatible with the switch PVID 10 on this link; no VLAN 1 tag is transmitted on that path. The core host on port 2 uses the ordinary access VLAN 10 path.

## Trusted forwarding rules

INPUT is traffic to the router itself. FORWARD is routed traffic across the router. OUTPUT originates on the router. Established replies to allowed sessions do not require a separate broad reverse-direction initiation rule.

| Initiator | Destination | Protocol / port |
|---|---|---|
| Trusted zone | `<MGMT_SWITCH>` | TCP 80 |
| Trusted zone | AdGuard `192.0.2.5` | TCP and UDP 80 (current rule; UDP necessity to check) |
| Trusted zone | PVE hosts `192.0.2.3` and `.4` | TCP 22, 80, 8006 |
| Trusted zone | PDM `192.0.2.10` | TCP 8443 |
| Trusted zone | Homelab zone | TCP 22; TCP/UDP 8000 |
| `<TRUSTED_PC>` | `<MINECRAFT_IP>` | TCP 25565 |
| `<TRUSTED_PC>` | `<DEV_VM>` | TCP 22 |

I still have the old port 8000 rules from my AI assistant even though I deleted the service. I want to review those, the broader SSH rule and whether I actually need the UDP port 80 exception. An allowed port in the firewall does not mean a service is listening on it. This table covers the paths I have checked in the firewall, not the entire ruleset.

## Development egress policy

I wanted my development VM to have internet access for software and updates, while keeping it away from my other devices. The rules below apply to **new connections from the VM**. I put the private-address rejection before the web allowances so the VM cannot use port 80 or 443 to reach my other internal networks.

| Order / path | Decision | Destination / protocol |
|---|---|---|
| INPUT 1 | Allow | DHCP UDP source 68 to destination 67 |
| INPUT 2 | Allow | Own router gateway `<DEV_GW>`, TCP/UDP 53 |
| INPUT 3 | Reject | Other new traffic to router itself |
| FORWARD 1 | Reject | IPv4 `10.0.0.0/8`, `100.64.0.0/10`, `169.254.0.0/16`, `172.16.0.0/12`, `192.168.0.0/16` |
| FORWARD 2 | Allow | Remaining IPv4 via WAN, TCP 80/443 |
| FORWARD 3 | Allow | WAN UDP 123 to `162.159.200.1` and `162.159.200.123` only |
| FORWARD 4 | Reject | All other new forwarded traffic, IPv4 and IPv6 |

These blocks cover my internal networks, the upstream ISP router and the shared IP range used by Tailscale. I allow public IPv4 web traffic so I can install packages and work on projects. This still gives the VM access to public web destinations, and arbitrary application traffic can use TCP 443. I am not treating it as an air-gapped environment. Established replies to my SSH session are still allowed.

I connect from my desktop (`<TRUSTED_PC>`) using VS Code Remote SSH and a public key. I disabled root, password and keyboard-interactive SSH logins on the VM. I keep my SSH keys and actual account details outside this repository.

## Test and recovery checklist

Before changing VLANs or firewall rules I want a configuration backup and a working way back into the router. I check the intended TCP/UDP service as well as ping, since a rejected ping alone does not establish that a service is unreachable.

| Check | Last recorded evidence / next validation |
|---|---|
| Guest lease, DNS, internet and private-network isolation | Basic isolation worked; still need a two-client test and IPv6 checks |
| Trusted desktop and both compute/core placements | Endpoints on their intended VLANs; recheck leases, gateways and dashboards after reboot |
| Trusted-to-development SSH | Working key-only path; verify a new SSH session before closing the old one |
| Development-to-router/private networks | Repeat router-management, ISP, Homelab, Trusted and Tailscale-range denial tests |
| Development public web/DNS/NTP | Retest allowed services and denial of other protocols/destinations |
| Other inter-zone paths and IPv6 | No exhaustive current reachability matrix; check intended denials separately |
| DNS fallback and restoration | October container-stop test passed with retry; retest after migration/upgrade |
| Public Minecraft | External access worked; inspect both NAT rules and listener if it fails |
| Tailnet Vaultwarden | Private HTTPS working and Docker healthy; retest on mobile data and with Tailscale disconnected |
| Persistence | Check switch save, router reboot, Proxmox guest startup and service restoration during a planned maintenance window |

Read-only local inspection examples: `bridge vlan show`, `ip -4 route`, `pct list`, `qm list`, `uci export firewall`, `nft list ruleset`. Review outputs privately; do not commit raw exports or live addresses. A LAN scan does not establish WAN exposure.

See [architecture](architecture.md), [service operations](services.md) and [handoff](HANDOFF.md) for dependent services and pending work.

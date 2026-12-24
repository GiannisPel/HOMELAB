# VLAN and Firewall Runbook

**Latest recorded topology: 19 December 2026.** The October staged-migration steps are historical (see journal chapters 19–26 and Git history); do not apply them to the deployed configuration. The tables here record the supplied December map. `<...>` endpoints and documentation ranges must be replaced privately before use. The development zone label `dev` is an alias, not a literal firewall configuration value.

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

Ingress checking was enabled on all five ports. LAN2/LAN3 on Cudy are idle and belong to VLAN 1. The switch management VLAN is 1, with its own management subnet; return gateway and saved startup persistence remain to be checked. Retain the distinct management subnet rather than moving its IP onto Homelab by following the obsolete October plan.

| Segment | OpenWrt device | Zone | Gateway documentation value |
|---|---|---|---|
| ISP transit | `wwan` | `wan` | `198.51.100.1` (upstream router) |
| Management | `br-lan.1` | `lan` | `<MGMT_GW>` |
| Guest | `br-guest` | `guest` | `203.0.113.1` |
| Homelab | `br-lan.10` | `homelab` | `192.0.2.1` |
| Trusted | `br-lan.20` | `trusted` | `<TRUSTED_GW>` |
| Development | `br-lan.30` | `dev` (alias) | `<DEV_GW>` |

The recorded `lan`, `guest`, `homelab` and `trusted` zones have general WAN forwarding. Development has only specific exceptions. The full current router-input and IPv6 policies for the other zones are not captured in the map.

## Compute bridge

Port 3 carries VLAN 10 untagged and VLAN 30 tagged on one Ethernet link. `nic0` connects to VLAN-aware `vmbr0`. Host management and Minecraft VM 110 are untagged; development VM 100 has `net0` tag 30. Debian sees ordinary frames on `ens18`. A Linux bridge PVID 1 on the untagged path is compatible with the switch PVID 10 on this link; no VLAN 1 tag is transmitted on that path. The core host on port 2 uses the ordinary access VLAN 10 path.

## Reported Trusted forwarding rules

INPUT is traffic to the router itself. FORWARD is routed traffic across the router. OUTPUT originates on the router. Established replies to allowed sessions do not require a separate broad reverse-direction initiation rule.

| Initiator | Destination | Protocol / port |
|---|---|---|
| Trusted zone | `<MGMT_SWITCH>` | TCP 80 |
| Trusted zone | AdGuard `192.0.2.5` | TCP and UDP 80 (as shown; listener requirements not independently verified) |
| Trusted zone | PVE hosts `192.0.2.3` and `.4` | TCP 22, 80, 8006 |
| Trusted zone | PDM `192.0.2.10` | TCP 8443 |
| Trusted zone | Homelab zone | TCP 22; TCP/UDP 8000 |
| `<TRUSTED_PC>` | `<MINECRAFT_IP>` | TCP 25565 |
| `<TRUSTED_PC>` | `<DEV_VM>` | TCP 22 |

The last row is the separately recorded development access path. The older assistant port 8000 rules remain despite its deletion; review them before cleanup. Rule presence allows a matching path but does not prove a listener is active. The broader Trusted-to-Homelab SSH permission and port 80/UDP entries should be checked against actual needs before tightening. The map is not a full firewall export.

## Development egress policy

These are the recorded restrictions on **new connections originating from the development VM**. The first matching forwarded rejection must precede public web allowances. Standard private/shared address blocks below are policy destinations, not published deployment addresses.

| Order / path | Decision | Destination / protocol |
|---|---|---|
| INPUT 1 | Allow | DHCP UDP source 68 to destination 67 |
| INPUT 2 | Allow | Own router gateway `<DEV_GW>`, TCP/UDP 53 |
| INPUT 3 | Reject | Other new traffic to router itself |
| FORWARD 1 | Reject | IPv4 `10.0.0.0/8`, `100.64.0.0/10`, `169.254.0.0/16`, `172.16.0.0/12`, `192.168.0.0/16` |
| FORWARD 2 | Allow | Remaining IPv4 via WAN, TCP 80/443 |
| FORWARD 3 | Allow | WAN UDP 123 to `162.159.200.1` and `162.159.200.123` only |
| FORWARD 4 | Reject | All other new forwarded traffic, IPv4 and IPv6 |

The policy covers home private networks, upstream ISP-router access and the shared address range used by Tailscale. It allows software updates and web requests; TCP 443 can carry arbitrary application traffic, so this is not a domain or content allowlist or an air gap. The development VM cannot initiate other new forwarded traffic under the documented policy. Replies to established SSH sessions remain allowed.

Its guest account accepts public-key SSH from `<TRUSTED_PC>`; root, password and keyboard-interactive logins are disabled at the recorded checkpoint. VS Code uses this path. No private key, account name or SSH configuration export is included.

## Test and recovery checklist

Use actual private values locally. Save configuration backups outside the public repository, preserve a known-good management path and make one change at a time. Never use a rejected ICMP echo alone as proof that an application path is blocked.

| Check | Last recorded evidence / next validation |
|---|---|
| Guest lease, DNS, internet and private-network isolation | Earlier basic isolation reported; two-client and IPv6 matrix not recorded |
| Trusted desktop and both compute/core placements | December map records target ports and VLANs; repeat leases/gateways and dashboards after reboot/firmware change |
| Trusted-to-development SSH | Key-only path reported; verify new SSH connection before closing a working session |
| Development-to-router/private networks | Restricted policy reconstructed from prior tests/screenshots; repeat representative router-management, ISP, Homelab, Trusted and Tailscale-range denial tests |
| Development public web/DNS/NTP | Exceptions recorded; test permitted services and rejection of other protocols/destinations |
| Other inter-zone paths and IPv6 | No exhaustive current reachability matrix; check intended denials separately |
| DNS fallback and restoration | October container-stop test passed with retry; retest after migration/upgrade |
| Public Minecraft | Working reported; inspect both NAT rules and listener if external connections fail |
| Tailnet Vaultwarden | Private HTTPS reported and healthy local Docker; test mobile data with Tailscale and denial with it disconnected |
| Persistence | Check switch save, router reboot, Proxmox guest startup and service restoration during a planned maintenance window |

Read-only local inspection examples: `bridge vlan show`, `ip -4 route`, `pct list`, `qm list`, `uci export firewall`, `nft list ruleset`. Review outputs privately; do not commit raw exports or live addresses. A LAN scan does not establish WAN exposure.

See [architecture](architecture.md), [service operations](services.md) and [handoff](HANDOFF.md) for dependent services and pending work.

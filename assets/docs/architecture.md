# Architecture and Availability

Latest documented topology: **19 December 2026**; refreshed 24 December. This is a reconstruction of supplied outputs and the updated network map, not a live network scan. All addresses and aliases follow the [public address plan](../README.md#network-and-service-inventory).

## Physical and logical state

```mermaid
flowchart TD
    ISP["ISP router / upstream NAT"] -->|"Wi-Fi station"| R["Cudy / OpenWrt / lab NAT"]
    R -->|"LAN1: U1 + T10/20/30"| S["ES205G switch"]
    R -->|"br-guest"| G["Guest Wi-Fi"]
    S -->|"Port 2 / U10"| V["Core host"]
    S -->|"Port 3 / U10 + T30"| H["Compute host"]
    S -->|"Port 5 / U20"| D["Trusted desktop"]
    V --> A["Infrastructure LXCs"]
    H --> M["Minecraft / VLAN 10"]
    H --> B["Development / VLAN 30"]
```

The upstream Wi-Fi station uses `wwan` in the WAN zone. Cudy routes and filters traffic between its internal networks and uses the upstream router for internet access. This is a routed double-NAT IPv4 arrangement, not a transparent Layer 2 extension of the ISP network. The last map records 48 Mbps down and 10 Mbps up; these figures are a connection snapshot, not an SLA.

Cudy LAN1 is the active switch uplink. LAN2/LAN3 are idle on management VLAN 1. Guest Wi-Fi uses `br-guest` and does not need a switch VLAN. The earlier main AP mapping was recorded in October; its current assignment is not shown in the December map. See [switch and firewall details](vlan-migration.md).

## One compute-host cable, two networks

```mermaid
flowchart LR
    S["Switch port 3 / PVID 10"] --> P["nic0 / vmbr0 VLAN-aware"]
    P -->|"Untagged"| H["Host + VM 110"]
    P -->|"net0 tag 30"| B["VM 100"]
```

The switch classifies untagged ingress on port 3 as VLAN 10. The host management interface and Minecraft VM use that untagged path. VLAN 30 stays tagged on the physical link and is assigned to the development VM by its Proxmox virtual NIC. The guest sees ordinary untagged frames on `ens18`; adding tag 30 again inside Debian is unnecessary. Linux bridge PVID 1 on the untagged bridge path does not change the switch's PVID 10. Ingress checking was enabled on all five switch ports.

Management VLAN 1 has its own routed subnet. The switch's last known management address is `<MGMT_SWITCH>`. The Trusted-to-switch HTTP exception is recorded; exact return gateway and startup persistence still warrant verification. Same-VLAN peers bypass Cudy's routed firewall; isolation within a VLAN needs additional host/service controls or separate segments.

## DNS path and failure behavior

```mermaid
flowchart TD
    C["Client: own gateway as DNS"] --> R["Cudy dnsmasq"]
    R -->|"Preferred upstream / port 53"| A["AdGuard CT 100"]
    A -->|"DNS over HTTPS"| Q["Quad9"]
    R -.->|"Fallback after timeout/retry"| F["Cloudflare 1.1.1.1"]
```

The earlier demonstrated design uses DHCP option 6 to advertise each subnet gateway, with `/etc/homelab-dns-upstreams.conf` ordering AdGuard first and `1.1.1.1` second. Last recorded dnsmasq settings were `strictorder=1`, `allservers=0`, with resolver-file reading. AdGuard's recorded upstream was `https://dns10.quad9.net/dns-query`. The exact current settings still need a post-upgrade check.

The stopped-container test on 6 October needed a retry after about three seconds; restoration was tested after clearing router caches. It does not show uninterrupted or instant failover. Filtering is unavailable when the public fallback is used. Cache TTLs, application retries, manually configured resolvers, encrypted browser DNS or VPN DNS may affect results. AdGuard often sees the router as the querying client rather than each originating device.

A later DNS capture showed a blocked telemetry-domain lookup returning `0.0.0.0` over TCP DNS. This demonstrates that lookup's blocking result, not a measurement of every device's data collection or proof of DNS enforcement. The historical local-assistant record resolved to a private address directly through AdGuard but was blocked by dnsmasq rebind protection. A scoped exception was deferred; no broad disablement is recorded.

## Public, private and administrative access

| Path | Last recorded behavior |
|---|---|
| Trusted client to selected management services | Routed through Cudy using explicit destination/port exceptions |
| Trusted desktop to development VM | TCP 22; key authentication, restricted account/source |
| Development VM to WAN | Limited public IPv4 TCP 80/443 and two NTP endpoints; private/transit ranges rejected first |
| Internet to Minecraft | ISP TCP 25565 forward to Cudy, followed by Cudy DNAT to the VM; externally working reported |
| Tailnet to Vaultwarden | Native Tailscale on the Vaultwarden LXC, HTTPS Serve to loopback Docker listener |
| Tailnet to Homelab | Separate Tailscale subnet-router LXC; connection previously reported |

TCP forwarding for Minecraft is intentional; its existence does not establish that other WAN ports are closed. Tailscale Serve is tailnet-only in the supplied output. PDM is neither a cluster nor HA; it does not pool resources or replicate guests. Administrative listeners should not be exposed via public port forwards. The full rules and validation boundaries are in the [runbook](vlan-migration.md).

## Dependencies and failure expectations

| Failure | Expected impact / evidence limits |
|---|---|
| VAIO unavailable | AdGuard filtering, PDM, Vaultwarden and the subnet-router service go offline. DNS fallback is expected from the tested design, with possible retry delay; whole-host outage was not tested. Compute VMs remain independent. |
| HP unavailable | Minecraft and the development VM are unavailable; core LXCs stay independent. |
| Cudy unavailable | Routed VLAN access, DHCP/DNS and upstream connectivity are disrupted. Some same-VLAN traffic may continue while the switch and endpoints are powered. |
| Switch unavailable | Wired host and desktop paths fail; Wi-Fi-only connectivity depends on Cudy/upstream. |
| ISP/WAN unavailable | Public Minecraft and remote tailnet access can fail; local switching and routing remain dependent on local infrastructure. |
| Storage failure | Local service data may be lost; no verified complete off-host restore coverage is recorded. |

The VAIO battery backs the laptop only. The router/switch/ISP and HP are separate power and failure domains. No redundant gateway, PVE HA or tested whole-system failover is claimed.

References: [OpenWrt DSA](https://openwrt.org/docs/guide-user/network/dsa/converting-to-dsa), [firewall configuration](https://openwrt.org/docs/guide-user/firewall/firewall_configuration), [dnsmasq](https://dnsmasq.org/docs/dnsmasq-man.html), [PDM remotes](https://pdm.proxmox.com/docs/remotes.html), [Tailscale subnet routers](https://tailscale.com/docs/features/subnet-routers/how-to/setup).

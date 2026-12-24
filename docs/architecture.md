# Architecture and Availability

This is how I have my network set up as of **19 December 2026**. I use the [example address plan](../README.md#network-and-service-inventory) throughout the repository and keep the real network map private.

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

My Cudy connects to the ISP router over Wi-Fi using `wwan` in the WAN zone. All of my lab VLANs are routed through the Cudy, and I have IPv4 NAT on both routers. This became important when setting up public access to Minecraft: a port forward on only one router was not enough. My last connection figure was 48 Mbps down and 10 Mbps up.

Cudy LAN1 is the active switch uplink. LAN2/LAN3 are idle on management VLAN 1. Guest Wi-Fi uses `br-guest` and does not need a switch VLAN. I still need to update my notes on the main AP assignment; the December map only includes the separate Guest AP. See [switch and firewall details](vlan-migration.md).

## One compute-host cable, two networks

```mermaid
flowchart LR
    S["Switch port 3 / PVID 10"] --> P["nic0 / vmbr0 VLAN-aware"]
    P -->|"Untagged"| H["Host + VM 110"]
    P -->|"net0 tag 30"| B["VM 100"]
```

I only have one Ethernet connection to the HP, so I configured port 3 to carry both networks. The Proxmox management interface and Minecraft VM use untagged VLAN 10. I set VLAN tag 30 on the development VM's virtual NIC in Proxmox. Inside Debian, `ens18` receives normal untagged frames, so I do not have to configure another VLAN interface there. Linux bridge PVID 1 on the untagged bridge path does not change the switch's PVID 10. I kept ingress checking enabled on all five ports.

Management VLAN 1 has its own routed subnet. The switch's last known management address is `<MGMT_SWITCH>`. I allow HTTP management from Trusted; I still need to recheck the switch gateway and whether the saved configuration survives a restart. Same-VLAN peers bypass Cudy's routed firewall; isolation within a VLAN needs additional host/service controls or separate segments.

## DNS path and failure behavior

```mermaid
flowchart TD
    C["Client: own gateway as DNS"] --> R["Cudy dnsmasq"]
    R -->|"Preferred upstream / port 53"| A["AdGuard CT 100"]
    A -->|"DNS over HTTPS"| Q["Quad9"]
    R -.->|"Fallback after timeout/retry"| F["Cloudflare 1.1.1.1"]
```

I keep DHCP on OpenWrt and use option 6 to advertise the client's own gateway as DNS. I put AdGuard first and `1.1.1.1` second in `/etc/homelab-dns-upstreams.conf`. My dnsmasq configuration used `strictorder=1` and `allservers=0`, with resolver-file reading enabled. AdGuard sends its own queries to `https://dns10.quad9.net/dns-query`. I need to check these settings again after the firmware update.

On 6 October I stopped the AdGuard container to test DNS fallback. The first lookup timed out; after a retry roughly three seconds later I got a public DNS answer. I restarted AdGuard and cleared the router cache before testing again. I have not tested uninterrupted failover with the existing cache. Filtering is unavailable when the public fallback is used. Cache TTLs, application retries, manually configured resolvers, encrypted browser DNS or VPN DNS may affect results. AdGuard often sees the router as the querying client rather than each originating device.

I later captured a DNS request for a telemetry domain and saw that AdGuard returned `0.0.0.0` over TCP. That confirms the block for that query; it does not mean all telemetry is blocked. I also ran into dnsmasq's rebind protection while setting up a local hostname for my AI assistant. AdGuard resolved it to a private IP, but the router returned NXDOMAIN. I left rebind protection in place and postponed adding a local exception.

## Public, private and administrative access

| Path | Last recorded behavior |
|---|---|
| Trusted client to selected management services | Routed through Cudy using explicit destination/port exceptions |
| Trusted desktop to development VM | TCP 22; key authentication, restricted account/source |
| Development VM to WAN | Limited public IPv4 TCP 80/443 and two NTP endpoints; private/transit ranges rejected first |
| Internet to Minecraft | ISP TCP 25565 forward to Cudy, followed by Cudy DNAT to the VM; external connection worked during testing |
| Tailnet to Vaultwarden | Native Tailscale on the Vaultwarden LXC, HTTPS Serve to loopback Docker listener |
| Tailnet to Homelab | Separate Tailscale subnet-router LXC; remote connection worked at last check |

I only intend Minecraft to be publicly reachable through port forwarding. My Vaultwarden Serve status shows tailnet-only access. I use PDM to manage the two hosts independently; it does not give me a shared storage pool or automatic failover. I still need to finish checking my WAN exposure and remaining firewall rules. See the [runbook](vlan-migration.md).

## Dependencies and failure expectations

| Failure | Expected impact / evidence limits |
|---|---|
| VAIO unavailable | AdGuard filtering, PDM, Vaultwarden and the subnet-router service go offline. DNS fallback is expected from the tested design, with possible retry delay; whole-host outage was not tested. Compute VMs remain independent. |
| HP unavailable | Minecraft and the development VM are unavailable; core LXCs stay independent. |
| Cudy unavailable | Routed VLAN access, DHCP/DNS and upstream connectivity are disrupted. Some same-VLAN traffic may continue while the switch and endpoints are powered. |
| Switch unavailable | Wired host and desktop paths fail; Wi-Fi-only connectivity depends on Cudy/upstream. |
| ISP/WAN unavailable | Public Minecraft and remote tailnet access can fail; local switching and routing remain dependent on local infrastructure. |
| Storage failure | Local service data may be lost; no verified complete off-host restore coverage is recorded. |

The VAIO battery only covers the laptop. If power goes out to the switch or router, the fact that the laptop is still running does not keep the whole network available. I have not added a redundant gateway or tested whole-system failover.

References: [OpenWrt DSA](https://openwrt.org/docs/guide-user/network/dsa/converting-to-dsa), [firewall configuration](https://openwrt.org/docs/guide-user/firewall/firewall_configuration), [dnsmasq](https://dnsmasq.org/docs/dnsmasq-man.html), [PDM remotes](https://pdm.proxmox.com/docs/remotes.html), [Tailscale subnet routers](https://tailscale.com/docs/features/subnet-routers/how-to/setup).

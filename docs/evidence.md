# My Tests and Measurements

I keep my test results here so I can compare them as the lab changes. The first sections are from October 2026; the later readings include the RAM upgrade and December network configuration. All addresses are examples.

## DNS 

| Evidence | Relevant observation |
|---|---|
| Creation wizard | CT 100; unprivileged; nesting selected; 5 GiB disk; 1000 MiB RAM / 512 MiB swap |
| Network | `vmbr0`; static `.5/24`; gateway `.1`; no VLAN tag |
| OS DNS | Inherited in wizard; final value to check |
| Direct resolution | A/AAAA lookups succeeded; AAAA records are not proof of IPv6 routing |
| Router preflight | dnsmasq 2.93; one instance; DHCP start 21, limit 234, lease 12h |
| AdGuard upstream | `https://dns10.quad9.net/dns-query` |
| Query log | Router-originated requests appeared; personal query history excluded |

My DNS test with AdGuard running and after restarting it (anonymized):

```text
query[A] example.net from <LAB_CLIENT>
forwarded example.net to 192.0.2.5
reply example.net is 0.0.0.0
```

When I stopped AdGuard, my first query went to it without a reply. After about three seconds the client retried and received public A records via `1.1.1.1`. I cleared the router cache between tests. I still need to test uninterrupted recovery and shutting down the whole VAIO.

## HP installer

| Observation | Sanitized value |
|---|---|
| Hardware | HP EliteDesk 705 G4 DM; Ryzen 5 PRO 2400G; 8 GB DDR4 |
| Storage | Nominal 256 GB NVMe; 238.47 GiB displayed |
| Disk choices | ext4; hdsize 238.0; other displayed fields automatic |
| Interface | Wired `r8169`; alternate Wi-Fi `iwlwifi` |
| Network | `.4/24`; gateway/DNS `.1`; pinned interface names selected |
| Management login | Successful after an initial 401 error |

Full drive identifiers, MACs and original hostnames are excluded.

## Version and memory snapshots

After updating both hosts in October, I got the following output:

```text
pve-manager/9.2.21/4f6e0ac86f9e8c7f
running kernel: 7.0.14-22-pve
```

| Host / checkpoint | Total RAM | Used | Available | Swap total / used |
|---|---:|---:|---:|---:|
| HP after update | 6.7 GiB | 1.6 GiB | 5.1 GiB | 6.7 GiB / 0 B |
| VAIO before PDM | 3.8 GiB | 1.6 GiB | 2.2 GiB | 4.0 GiB / 0 B |
| VAIO after guest creation | 3.8 GiB | 1.6 GiB | 2.1 GiB | 4.0 GiB / 0 B |
| VAIO with PDM running | 3.8 GiB | 1.8 GiB | 2.0 GiB | 4.0 GiB / 32 KiB |

Latest VAIO output also showed 829 MiB free and 1.5 GiB buff/cache. An earlier storage snapshot showed `local` 20.05% used and `local-lvm` 34.28% used. These were readings from that day; I check them again before allocating more resources.

| Guest | CPU use | RAM used / cap | Swap use | Storage use |
|---|---:|---|---|---|
| AdGuard / CT 100 | 0.16% | 61.35 MiB / 1000 MiB | 0 B | Not captured |
| Tailscale / CT 102 | 0.06% | 32.11 MiB / 1000 MiB | 0 B | Not captured |
| PDM / CT 200 | 0.34% of one core | 110.06 MiB / 1 GiB | 32 KiB / 512 MiB | 2.52 GiB / 15.58 GiB |

I learned that the memory limit of an LXC is a cap, so it does not reserve the entire amount of physical RAM. These readings were taken under light load; I would need to monitor peak use before reducing the caps.

## PDM dashboard 

| Observation | Recorded result |
|---|---|
| Version / host | PDM 1.1.7 / VAIO alias `pve-core` |
| Guest | CT 200, running, unprivileged |
| Remotes | Two reachable remotes, aliases `core` and `compute` |
| PVE nodes | Two online |
| Guests | No VMs; three running LXCs; one stopped LXC |
| Running services | AdGuard, Tailscale and PDM |
| Stopped guest | Purpose unrecorded |
| Registered PBS instances | None shown |
| Aggregate RAM | 3.424 GiB of 10.745 GiB, around 33% |
| Aggregate storage | 68.259 GiB of 407.454 GiB, around 17% |

Aggregates do not imply pooled resources. Original remote IDs, accounts, addresses and unique IPv6 prefix are omitted.

## LAN TCP scan

| Target role | Fictional address | Open TCP ports shown |
|---|---|---|
| Cudy | `192.0.2.1` | 22, 53, 80, 443 |
| Switch | `192.0.2.2` | 80 |
| VAIO | `192.0.2.3` | 22, 3128 |
| HP | `192.0.2.4` | 22, 111, 3128 |
| AdGuard | `192.0.2.5` | 22, 53, 80 |
| Tailscale | `192.0.2.6` | 22 |
| PDM | `192.0.2.10` | 22, 8443 |

I did not keep the exact scan command and have left out my personal devices. I cannot confirm that I scanned every TCP or UDP port or detected the actual service versions. I successfully accessed PVE on port 8006 even though it does not appear in these results.

This was a test from inside the LAN, so it does not tell me which ports are accessible from the internet. At this stage I still needed to inspect my WAN rules and check the listening processes. I did not close any ports as part of this test.

References: [Nmap port states](https://nmap.org/book/man-port-scanning-basics.html), [port selection](https://nmap.org/book/man-port-specification.html).

## Later hardware and service checkpoints (October–December)

| Observation | Sanitized recorded value |
|---|---|
| HP memory modules | 2 × 8 GB DDR4, configured speed 2667 MT/s, separate channels |
| HP CPU | Ryzen 5 PRO 2400G; 4 cores, 8 threads |
| HP after RAM upgrade | 14 GiB total, 2.0 GiB used, 12 GiB available, 6.7 GiB swap unused |
| HP local storage after RAM upgrade | `local` 71,230,608 KiB total, 60,798,808 KiB available; `local-lvm` 148,717,568 KiB total, then unused |
| VAIO virtualization query | Pentium B950; `/dev/kvm` absent at last check |
| VAIO later PVE version | `proxmox-ve` 9.3.0, `pve-manager` 9.3.1, running kernel 7.0.14-32-pve |
| VAIO before Vaultwarden | 3.8 GiB RAM, 1.8 GiB used, 2.0 GiB available; no VMs in that host snapshot |
| Vaultwarden LXC | 768 MiB total, 512 MiB swap |
| After Docker test | 63 MiB used, 704 MiB available; daemon active, Compose available |
| After Vaultwarden startup | 81 MiB used, 686 MiB available, about 9.8 MiB swap used; container healthy |
| Minecraft | Service active; `*:25565` Java listener; local access working; external access worked after forwarding was fixed |
| Historical assistant | Ollama 0.40.13; Python 3.14.2 venv; tokenizer test passed; later deleted |

These readings come from different stages of the build. I need fresh readings with both compute VMs running to see how much capacity I have now. I also need to check each host separately for its current PVE version.

## Network and service checks from December

| Check | Result |
|---|---|
| My topology diagram | Core/compute roles, guest IDs, retired assistant, DHCP-reserved desktop/development and separate Guest WLAN |
| Switch and bridge configuration | Four routed VLANs, mixed compute port, five ports with ingress checking, VLAN-aware bridge |
| Firewall and SSH configuration | Development SSH access and scoped egress ordering; Trusted administration ledger and residual assistant permissions |
| Vaultwarden status | Tailnet-only HTTPS proxy to `http://127.0.0.1:8080`; Compose healthy |
| OpenWrt board/space | WR3000 v1, 25.12.5, kernel 6.12.94, roughly 5.6 MiB free overlay |
| Upgrade preparation | Backup downloaded; custom DNS upstream file listed; 25.12.6 ASU image generated; post-upgrade check still to record |

See my [VLAN configuration](vlan-migration.md) and [service notes](services.md) for the actual paths and rules. I still need to repeat some of these checks after changes to the network. I keep the original map and raw outputs private.

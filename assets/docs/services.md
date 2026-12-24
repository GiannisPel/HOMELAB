# Service Operations

Recorded through the 19 December 2026 network map and prior setup reports. The latest package versions, listeners and backup status are not assumed from old snapshots. Commands below are local inspection examples or recorded service names; substitute actual private endpoints where necessary.

## Core host: lightweight infrastructure

AdGuard (CT 100), the Tailscale subnet router (CT 102) and Proxmox Datacenter Manager (CT 200) remain separate native LXCs on the VAIO. CT 101 is an AI-memory guest last seen stopped. PDM previously showed both independent PVE nodes online; it is a management dashboard rather than a cluster or shared resource pool. The native DNS resolver and fallback behavior are described in [architecture](architecture.md).

### Vaultwarden — CT 103

A password manager was deployed on the core host in a Debian 13 unprivileged LXC with nesting enabled. A VM was considered first, but the VAIO reported an Intel Pentium B950 with no usable `/dev/kvm`. The LXC + Docker design avoids the memory/storage overhead of another full VM. It shares the host kernel, so this is not equivalent to a VM isolation boundary.

| Item | Recorded configuration |
|---|---|
| Guest resources | 768 MiB RAM, 512 MiB swap (shown); 1-core / 16 GiB sizing was selected |
| Runtime | Docker and Compose; hello-world success; Compose v5.8.1 shown |
| Image at deployment | `vaultwarden/server:1.37.5` |
| Deployment directory | `/opt/vaultwarden` |
| Docker binding | `127.0.0.1:8080` → container port 80 |
| Private HTTPS | Native Tailscale Serve on the LXC → local HTTP listener |
| Health | Container healthy and tailnet-only Serve output shown |
| User access | Login/account setup reported successful; owner-only tailnet policy reported |

```mermaid
flowchart TD
    C["Owner device / tailnet"] -->|"HTTPS 443"| T["Tailscale Serve in LXC"]
    T -->|"Loopback 8080"| V["Vaultwarden Docker / port 80"]
    V --> D["Persistent data directory"]
```

The local Docker port is bound only on loopback. The password manager has its own Tailscale node; it does not depend on exposing its backend to the public internet through the existing subnet router. The Serve status was explicitly tailnet-only. Its private DNS name and Tailscale IP are omitted. No public forwarding to this service is recorded. The tailnet policy was changed from allow-all sources to the owner's identity, retaining broad destinations/ports for that identity. It is not a per-device or 443-only policy; additional family accounts would require deliberate grants. Account/recovery details are excluded.

Local checks from inside the LXC:

```sh
cd /opt/vaultwarden
docker compose ps
tailscale serve status
free -h
```

Before relying on the service for important credentials, plan and test a private, encrypted off-host backup/restoration of persistent data, database and necessary configuration. Backup setup was explicitly postponed; it is not documented as complete. Keep recovery material outside the service it is needed to recover. Review the existing sign-up setting, image version, guest startup, tailnet policy and restore process locally before declaring a production-ready backup/security baseline.

## Compute host: Minecraft — VM 110

The migrated Minecraft service runs on Debian on Homelab VLAN 10. A private-address connection worked before external testing. The Java process was shown listening on TCP 25565 and `minecraft@survival` was active. The owner later confirmed external connectivity after fixing the forwarding path. Exact public IP, DDNS name, player identities, world contents and raw logs are omitted.

```mermaid
flowchart TD
    I["External Minecraft client"] -->|"TCP 25565"| W["ISP router / public IPv4"]
    W -->|"First DNAT"| R["Cudy / private WWAN"]
    R -->|"Second DNAT / Homelab"| M["Minecraft VM 110"]
```

The ISP WAN IPv4 matched the external IPv4 check, while the Cudy's WAN address was private. Both routers therefore needed a forwarding rule: ISP → Cudy WWAN, then Cudy → Minecraft VM. During troubleshooting the Cudy redirect was missing an explicit internal destination; guest packet capture did not show external attempts. Setting the proper destination and testing from mobile data were part of the resolution. A failed connection without guest packets does not alone identify which network stage dropped it.

Local operations (run in the Minecraft VM):

```sh
sudo systemctl is-active minecraft@survival
sudo ss -ltnp 'sport = :25565'
sudo journalctl -u minecraft@survival -n 50 --no-pager
# For a planned maintenance shutdown:
sudo systemctl stop minecraft@survival
# After maintenance:
sudo systemctl start minecraft@survival
```

Use the existing service rather than launching a second Java instance. Check the shutdown log for a completed world save before modifying world files. For an update, back up the world and settings, verify release compatibility and the Java requirement privately, stop the service, update the server artifact, restart and inspect logs before allowing players back. These maintenance gates are guidance, not a claim that the latest update or a restore drill has passed.

Whitelisting formed part of the external-access setup. Confirm actual `white-list` and `online-mode` settings and any backup jobs before relying on them. DDNS was requested so players can connect by name when the public IP changes; its provider, hostname and final record/refresh verification are not available in this documentation. Router connection logging was discussed; persistent collection and any resulting alerting are unverified. A rejected/non-player connection alone is not proof of an attack.

## Compute host: development VM — VM 100

A separate Debian 13 VM occupies VLAN 30, with a DHCP reservation and its Proxmox NIC tagged 30. Its guest `ens18` interface receives normal Ethernet frames. The desktop uses VS Code Remote SSH with a key-only development account; root and interactive/password SSH are disabled in the last recorded configuration. The firewall permits the desktop's TCP 22 connection and established replies. The VM's own new outbound traffic has the limited policy in the [VLAN runbook](vlan-migration.md#development-egress-policy), including private-address rejection, router DNS/DHCP, IPv4 web ports and narrowly scoped NTP.

This network is for development and testing with reduced access to the rest of the lab. It still shares compute hardware and can access public web destinations. No claim is made about application-level isolation or the contents of the development project. Useful checks inside the VM: `ip -4 addr show ens18`, `ip -4 route`, `getent ahostsv4 deb.debian.org` and `sudo ss -ltnp`. Keep project secrets and SSH keys out of repository commits.

## Former local AI assistant — historical only

The HP was originally upgraded in preparation for a local AI assistant migration. A Debian LXC was created with a 10 GiB memory cap; the Linux-native Ollama installation was validated at 0.40.13, and the two selected models matched the Windows machine's IDs. System Python remained 3.13.5 while the service virtual environment used 3.14.2. The tokenizer test succeeded; the missing PyTorch warning was consistent with a tokenizer-only workflow where inference was to be handled by Ollama. A Windows dependency freeze was reference material, not proof that every dependency was required on Linux.

The December topology explicitly says this assistant was deleted. Its former address is not assigned to a service in this public update, its deployment instructions are historical, and no active inference service or endpoint is claimed. The old TCP/UDP 8000 firewall entries remained in the supplied rules and are an open cleanup item. The stopped core AI-memory guest is separate from the deleted compute workload.

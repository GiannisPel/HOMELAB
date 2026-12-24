# Service Operations

My current services and the reasons I chose their deployment methods. I also keep the commands I use for maintenance here so I do not have to look them up every time. Versions and resource figures are from my last checks.

## Core host: lightweight infrastructure

I use the old VAIO for my lightweight infrastructure: AdGuard (CT 100), the Tailscale subnet router (CT 102), and Proxmox Datacenter Manager (CT 200). They run as separate native LXCs. I also have my AI-memory container (CT 101), which was stopped at my last check. PDM lets me manage both Proxmox hosts from one place without putting them in a cluster. See [architecture](architecture.md) for my DNS setup.

### Vaultwarden — CT 103

I initially looked at setting up Vaultwarden in a VM with Docker. The VAIO only has a Pentium B950 and 4 GB of RAM, and `/dev/kvm` was not available when I checked. Instead I went with an unprivileged Debian 13 LXC with nesting enabled, then installed Docker inside it. Docker makes it easier to manage the service and its persistent data, while LXC keeps the deployment relatively light. I am aware that the container shares the host kernel and does not provide the same isolation as a VM.

| Item | Recorded configuration |
|---|---|
| Guest resources | 768 MiB RAM, 512 MiB swap; 1 core, 16 GiB disk selected |
| Runtime | Docker and Compose; hello-world test passed; Compose v5.8.1 |
| Image at deployment | `vaultwarden/server:1.37.5` |
| Deployment directory | `/opt/vaultwarden` |
| Docker binding | `127.0.0.1:8080` → container port 80 |
| Private HTTPS | Native Tailscale Serve on the LXC → local HTTP listener |
| Health | Container healthy; Serve status tailnet-only |
| Access | My account works; tailnet restricted to my identity |

```mermaid
flowchart TD
    C["My device / tailnet"] -->|"HTTPS 443"| T["Tailscale Serve in LXC"]
    T -->|"Loopback 8080"| V["Vaultwarden Docker / port 80"]
    V --> D["Persistent data directory"]
```

I wanted my vault to be accessible when I am away from home, without making it a public service. I installed Tailscale directly inside the Vaultwarden LXC, bound the Docker port to loopback and used Tailscale Serve for HTTPS. The Serve status confirmed tailnet-only access. I do not need a public port forward for it.

For access control, I changed the default allow-all policy to allow connections from my own Tailscale identity. My account still has broad access to destinations and ports within the tailnet, so this is not a device-by-device or HTTPS-only restriction. If I add family members later, I need to decide which services they should be able to access.

Commands I use to check Vaultwarden (inside the LXC):

```sh
cd /opt/vaultwarden
docker compose ps
tailscale serve status
free -h
```

The service itself is working, but I have left the backup setup for a later day. My next task is to arrange an encrypted backup outside the VAIO and test that I can restore the vault, including its database and configuration. I also need to keep my recovery material somewhere I can access if Vaultwarden itself is unavailable. Before relying on it long-term, I want to recheck sign-ups, startup after reboot, image updates and the tailnet policy.

## Compute host: Minecraft — VM 110

I moved my Minecraft server to a Debian VM on the HP. It sits on Homelab VLAN 10 and runs through the `minecraft@survival` systemd service. I verified that Java was listening on TCP 25565, connected using the private IP and then tested access from outside my network. Both paths worked after troubleshooting port forwarding.

```mermaid
flowchart TD
    I["External Minecraft client"] -->|"TCP 25565"| W["ISP router / public IPv4"]
    W -->|"First DNAT"| R["Cudy / private WWAN"]
    R -->|"Second DNAT / Homelab"| M["Minecraft VM 110"]
```

The most interesting part was getting the external connection working. My ISP router had the same public IPv4 I got from an external IP check, but the Cudy had a private WAN address. Since I have double NAT, I needed a port forward on each router: ISP → Cudy WWAN → Minecraft VM. At one point the Cudy rule was missing the internal destination IP. When I tried connecting from my laptop on mobile data, `tcpdump` inside the VM did not show any incoming packets. I eventually got it working by correcting the forwarding path. This was a useful exercise in checking where traffic actually stops instead of assuming the Minecraft service itself is the problem.

My usual service commands (inside the Minecraft VM):

```sh
sudo systemctl is-active minecraft@survival
sudo ss -ltnp 'sport = :25565'
sudo journalctl -u minecraft@survival -n 50 --no-pager
# For a planned maintenance shutdown:
sudo systemctl stop minecraft@survival
# After maintenance:
sudo systemctl start minecraft@survival
```

For maintenance I use systemd to stop the existing service and check that the world saved properly before touching any files. My update checklist is to back up the world and settings, check the Java and server version requirements, stop the service, replace the server artifact, restart and review the logs before players join again. I still need to keep a record of restore tests.

I want only whitelisted players to join, and I still need to document the actual `white-list` and `online-mode` settings and backup jobs. I also looked into DDNS so players can use a hostname instead of having to ask me for the public IP every time it changes. I need to record the final DDNS setup and test its refresh. Another thing I want to work on is router logging so I can see incoming connection attempts. A random or failed connection in the logs is not automatically an attack.

## Compute host: development VM — VM 100

I created a separate Debian 13 VM for development on VLAN 30. I gave it a DHCP reservation and assigned tag 30 to its virtual NIC in Proxmox; Debian receives normal untagged traffic on `ens18`. I can SSH into the VM from my Windows PC through VS Code, using a development account and a public key. I disabled root login, password authentication and keyboard-interactive SSH. The OpenWrt rules allow this connection and its established replies, while restricting new traffic initiated by the VM. See my [VLAN runbook](vlan-migration.md#development-egress-policy) for the actual policy.

The idea is to have somewhere I can experiment without giving the VM access to my other internal networks. It still runs on the same physical host and can reach public web destinations. Some useful checks inside the VM: `ip -4 addr show ens18`, `ip -4 route`, `getent ahostsv4 deb.debian.org` and `sudo ss -ltnp`. I keep project secrets and SSH keys out of this repository.

## Former local AI assistant — historical only

My original reason for upgrading the HP was to migrate my local AI assistant from Windows. I prepared a Debian LXC with a 10 GiB RAM limit, installed Ollama 0.40.13 and pulled the two models I needed. Their IDs matched the Windows installation. I kept Debian's Python 3.13.5 and installed Python 3.14.2 separately for the service environment. The tokenizer test passed without PyTorch, since inference was intended to run through Ollama. I used the Windows dependency list as a reference for the migration.

I ended up deleting the assistant from the HP. Minecraft and my development VM are the current workloads there. I still have some old TCP/UDP 8000 firewall rules that I need to review and clean up. The stopped AI-memory container on the VAIO is a separate guest.

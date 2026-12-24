# My Homelab Configuration Journal

This is my journal of how I built the lab from October to December 2026. I am keeping the earlier entries even where I changed my mind or the configuration has since changed. Chapters 01–13 cover the initial network and DNS setup; 14–18 cover the servers and services; 19–26 cover the initial VLAN work. Chapters 27 onward cover what I built since then. For the actual current layout, see my [architecture](architecture.md) and [VLAN runbook](vlan-migration.md).

**Privacy:** I use example IPv4 addresses and aliases instead of my real network details. `192.0.2.0/24` represents the lab; `198.51.100.0/24` represents the upstream; `203.0.113.0/24` represents Guest. Trusted, Management and Development use distinct symbolic subnet/gateway placeholders. The historical `.2` switch address in older chapters represents its old placement only; current switch management uses `<MGMT_SWITCH>`. These are example addresses; I substitute the actual values locally. Public resolver IPs and vendor URLs are retained. I keep new raw screenshots private; see [sanitized evidence](evidence.md) and [privacy notes](privacy.md).

I have kept my commands, notes and things I still had to test at each stage. Some command blocks are planned steps or checks rather than commands I have verified running. The older address assignments are historical.

## 01 — Hardware identification

I started by identifying the hardware I was going to use: a **Cudy WR3000 v1** (EU1.0), an **HP EliteDesk 705 G4 DM** and a **TP-Link ES205G** managed switch.

**Notes still missing:** device model labels, switch hardware revision, HP specifications, and the physical build. Hardware models can be recorded as text; source photographs remain outside the public archive.

## 02 — OpenWrt installation

I installed **OpenWrt 25.12.5** on the Cudy and was able to access LuCI afterward.

While flashing, my browser tab stayed on the reboot message. When I opened a new incognito session, I could access LuCI again. This taught me that the old browser page was not necessarily showing the current state of the router.

**Notes still missing:** firmware filenames and source URLs, upload confirmation, LuCI login, and the final status page. Exact image checksums and the intermediate firmware version have not been recorded here.

This chapter records the installation result; it is not yet a complete flashing tutorial.

## 03 — LAN addressing and administration

I wanted my lab to have its own subnet instead of putting everything directly on the ISP router's network.

| Setting | Recorded value |
|---|---|
| Cudy LAN address | `192.0.2.1` |
| Subnet mask | `255.255.255.0` |
| DHCP start | `21` |
| DHCP limit | `234` |
| Resulting dynamic range | `192.0.2.21`–`192.0.2.254` |

I managed to access LuCI at the new address. One of my attempts rolled back because LuCI could not verify connectivity after the address changed. I did not keep the full sequence of steps from that attempt.

**Notes still missing:** LAN configuration, DHCP pool, and an administration session at `192.0.2.1`.

## 04 — Wireless ISP uplink

I connected the Cudy to the ISP router over **5 GHz Wi-Fi**.

| Setting | Recorded value |
|---|---|
| Wireless operating mode | Client / station |
| Network interface | `wwan` |
| Address assignment | DHCP client |
| Firewall zone | `wan` |
| Upstream subnet | `198.51.100.0/24` |
| Upstream gateway | `198.51.100.1` |

I also set up a separate **2.4 GHz access point** with its own SSID and password for the lab. Internet access worked.

**Notes still missing:** wireless scan results, client association, `wwan` address, the LAN access point and a connectivity result. Password fields should remain obscured in any published image.

## 05 — Router SSH and software inspection

I used SSH to access OpenWrt:

```sh
ssh root@192.0.2.1
```

I used APK to check the package sizes before deciding where to run my VPN:

```sh
apk update
apk add --simulate luci-proto-wireguard
apk add --simulate tailscale
```

| Simulated installation | New packages | Reported total package size afterward |
|---|---:|---:|
| WireGuard and its LuCI interface | 12 | 18.6 MiB |
| Tailscale | 2 | 43.3 MiB |

I only simulated both installations at this point. The totals are for the uncompressed installed packages, including the ones already present. They do not directly tell me how much extra flash the VPN would use.

I only had about **5.6 MiB of free writable flash** on the router. The larger temporary filesystem uses RAM and does not give me additional persistent package storage.

**Notes still missing:** memory/storage status and the package simulation output. Never include private keys, authentication keys or passwords in terminal screenshots.

## 06 — Switch management address

I decided to give the switch a static management address within my infrastructure range.

| Setting | Selected value |
|---|---|
| DHCP client | Disabled |
| Management IP | `192.0.2.2` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.0.2.1` |
| DNS server, if exposed by firmware | `192.0.2.1` |

The documented menu is **System Info → IP Settings**. Applying the new address requires reconnecting at `http://192.0.2.2`. If the interface has a separate **Save** button, save the configuration after applying it.

Disabling DHCP here refers to the **switch's DHCP client**. The Cudy's DHCP server continues assigning addresses to LAN clients.

**Later observation:** The 8 October LAN scan found the management HTTP port reachable at the selected address. Final saved settings and persistence across a switch power cycle remain unverified.

## 07 — Desktop Ethernet connection

My wiring plan was Cudy LAN → switch port 1 using a 0.5 m Cat6 cable, then switch port 5 → desktop over the longer Cat6 cable.

For a clean test, turn off the desktop's Wi-Fi and leave its Ethernet IP/DNS settings on automatic.

```cmd
ipconfig /all
ping 192.0.2.1
ping 192.0.2.2
nslookup example.com
```

| Check | Expected result | Recorded result |
|---|---|---|
| Ethernet IPv4 | An address in `192.0.2.0/24` | To verify |
| Subnet mask | `255.255.255.0` | To verify |
| Default gateway | `192.0.2.1` | To verify |
| Router administration | LuCI opens at `192.0.2.1` | To test from Ethernet |
| Switch administration | Web interface opens at `192.0.2.2` | To verify |
| Internet and DNS | A website loads with desktop Wi-Fi off | To verify |

The ISP uplink remains wireless even after the desktop and switch are wired.

## 08 — Server nodes

My HP mini PC originally came with a Ryzen 5 PRO 2400G, 8 GB RAM and a 256 GB NVMe drive. Chapter 15 records the later Proxmox installation.

**VAIO:** I connected the older laptop running **Proxmox VE** to the switch on 6 October 2026, changed its management address to **`192.0.2.3/24`** and accessed **`https://192.0.2.3:8006`**. Later versions and workloads are recorded in chapters 14–17.

Read-only checks for recording the final interface and route configuration are:

```sh
ip -br addr
ip route
cat /etc/network/interfaces
```

In a typical Proxmox installation, the management address is assigned to a Linux bridge such as `vmbr0`. Plugging the host into another network does not necessarily update a manually configured address. Inspect the existing configuration before editing it.

The host previously had the reported address `198.51.100.50` and gateway `198.51.100.0`; the latter is a network address for a `/24`, rather than a valid host gateway. The recommended gateway and DNS on the new LAN are `192.0.2.1`. Successful web access confirms the new management address; the final default route and DNS configuration still need direct evidence.

**Service progress:** AdGuard Home runs at `192.0.2.5`. Direct DNS resolution, forwarding/blocking through Cudy, external fallback with CT 100 stopped, and restoration after CT 100 restart and router cache clearing are demonstrated in chapters 10–13. Whole-Vaio shutdown has not been tested. Tailscale was pending at this stage; chapter 14 records its later deployment. Reverse proxy and dashboards remain possible later workloads.

**Notes still missing:** specifications, installation screens and final storage/RAM configuration. DNS resolution and the three DNS-path tests are recorded in chapter 13; Later VPN progress is recorded in chapter 14. Jellyfin and file syncing remain planned options.

## 09 — AdGuard Home container creation

I started setting up AdGuard Home in its own LXC. The following table comes from my creation-wizard settings and the changes I was considering. I did not save the template or CPU selection. Later DNS tests in this journal confirm the service was running.

| Setting | Observed in screenshots | Recommended next setting |
|---|---|---|
| Node | `pve-core` | Keep |
| CT ID | `100` | Keep if available |
| Hostname | `AdGuard` | `adguard` for consistent naming |
| Unprivileged | Selected | Keep |
| Nesting | Selected | Retain the selected setting; modern Debian/systemd workloads can require nesting even without Docker |
| Storage / disk | `local-lvm`, 5 GiB | Keep; monitor log growth |
| RAM / swap limit | 1000 MiB / 512 MiB | 512 MiB RAM is a starting allocation; 1000 MiB is also valid |
| Network bridge | `vmbr0` | Keep |
| IPv4 address | `192.0.2.5/24` | Keep my selected AdGuard address |
| IPv4 gateway | `192.0.2.1` | Keep |
| VLAN tag | None | Keep for the current unsegmented LAN |
| Firewall flag | Selected | Keep; actual filtering depends on Proxmox firewall configuration |
| Container DNS | Inherit host settings | Explicit independent resolver, such as `1.1.1.1`, for this DNS-service container |

The container DNS field controls name resolution for the container's own OS. It does not configure the DNS addresses advertised to LAN clients or the upstream resolvers used by AdGuard Home.

On 6 October 2026 I settled on the following address plan: router `.1`, switch `.2`, Vaio `.3`, future mini PC server `.4`, AdGuard Home `.5`, and Tailscale `.6`, all within `192.0.2.0/24`. I kept the AdGuard address at `192.0.2.5/24`. AdGuard initial setup uses `http://192.0.2.5:3000`; after selecting web port 80, administration uses `http://192.0.2.5`. Chapter 10 records the later successful DNS tests.

General: CT 100, hostname AdGuard, unprivileged and nesting selected.

Disk: 5 GiB on local-lvm.

Memory: 1000 MiB RAM and 512 MiB swap limit.

Network: vmbr0, static 192.0.2.5/24, gateway 192.0.2.1, no VLAN tag.

DNS: host settings inherited in the wizard.

## 10 — AdGuard Home direct DNS validation

On 6 October 2026 I checked AdGuard's DNS listener at `192.0.2.5` and successfully resolved two domains directly from my desktop. I use example domains here instead of my actual queries.

The Router tab contains manual device-configuration instructions. Viewing that tab does not apply settings to OpenWrt.

```powershell
nslookup example.com 192.0.2.5
```

| Observation | Recorded result |
|---|---|
| DNS server queried | `192.0.2.5` |
| Two direct domain lookups (names anonymized) | Returned IPv4 and IPv6 addresses without timeout |
| Displayed server name | `UnKnown`; server address remained correctly shown as `.5` |
| Router forwarding / fallback | Not configured or tested in this evidence |
| Ad blocking behavior | Not established by these successful lookups |

The returned IPv6 addresses are DNS records; these tests do not establish working IPv6 connectivity. The displayed `UnKnown` name is consistent with an unavailable reverse DNS name for the local DNS server, rather than a failed forward lookup.

My next step was to keep the Cudy as the DNS server advertised to clients and configure AdGuard as its preferred upstream, with an external fallback. I wanted to check the dnsmasq configuration first and test what happens with AdGuard running, stopped and restarted. I would then set up Tailscale separately.

## 11 — DNS forwarding prerequisites and reasoning

On 6 October I checked the router's configuration, dnsmasq version, external DNS reachability and AdGuard's own upstream before changing the DNS path. At this point I had not configured or tested the fallback yet.

| Output | Why inspect it? | Observation and implication |
|---|---|---|
| `uci show dhcp` | Inspect persistent DHCP/DNS configuration and identify settings that must be preserved. | One dnsmasq instance; LAN DHCP start 21, limit 234, lease time 12h. The pool remains `.21`–`.254`, outside the infrastructure allocation. Upstreams currently come from `/tmp/resolv.conf.d/resolv.conf.auto`; no explicit AdGuard upstream or strict-order setting is present. |
| `dnsmasq --version` | Confirm the installed version and compiled features before selecting configuration options. | Version 2.93; DNS and DHCP available, with loop detection compiled. DNSSEC validation and dnsmasq's own DHCPv6 support are not compiled; OpenWrt has a separate odhcpd configuration for IPv6. No package change was made. |
| `nslookup example.com 1.1.1.1` on the Cudy | Test whether the router can contact an independent external resolver, rather than relying only on a configured address. | Successful IPv4 and IPv6 DNS answers. Cloudflare DNS is reachable from the router at the time of this test. Returned AAAA records do not establish IPv6 connectivity. |
| AdGuard upstream settings | Identify where AdGuard sends queries and avoid creating a circular dependency. | The displayed upstream is `https://dns10.quad9.net/dns-query`, a direct DNS-over-HTTPS endpoint. It does not point general queries back to the Cudy. Bootstrap and private reverse-DNS settings are not shown. |

AdGuard upstream: the displayed public upstream is Quad9 over HTTPS.

Router inspection: existing DHCP settings, dnsmasq 2.93 compile options and the direct lookup against `1.1.1.1`.

The completed lookup returned A and AAAA records without a timeout.

My plan was to make clients query Cudy at `192.0.2.1`, use AdGuard at `192.0.2.5` as the first upstream and keep an independent public resolver as fallback. AdGuard would then use Quad9 for its own public queries. I had to avoid creating a DNS loop between Cudy and AdGuard.

Dnsmasq's default upstream selection does not guarantee that AdGuard is preferred. Its documented `strict-order` setting tries servers in resolver-file order. An ordered resolver file avoids assuming that a GUI or command-line server list preserves that order. Default retry behavior relies on client retries, so failover timing requires a live test; instantaneous recovery has not been established.

My test plan was to apply the ordered upstreams, check a fresh client query in AdGuard, stop its container, test an uncached lookup and then restart it to check filtering again. I kept DHCP on Cudy and took DNS caching into account during the tests.

References: [dnsmasq manual](https://dnsmasq.org/docs/dnsmasq-man.html), [AdGuard Home configuration](https://adguard-dns.io/kb/adguard-home/configuration/).

## 12 — Queries received from the Cudy and command explanations

On 6 October I checked AdGuard's query log and saw that the queries were coming from the Cudy (`192.0.2.1`). I have left my actual query history and timestamps out.

This establishes that AdGuard receives and processes DNS queries from the router. It is consistent with the selected forwarding design, but the screenshot alone does not distinguish requests made by the router itself from requests forwarded for LAN clients. It does not prove that every device uses this path, that the exact ordered-forwarding commands were applied, that an ad domain was blocked, or that fallback works with AdGuard stopped.

When Cudy forwards clients' queries, AdGuard sees Cudy as the requesting client. Per-device query statistics are therefore aggregated under the router in this design. Entries marked `Processed` are not evidence of a blocking test. `A` denotes an IPv4-address lookup. `HTTPS` denotes a DNS resource-record type containing connection information; it is distinct from DNS-over-HTTPS transport. `Plain DNS` describes the incoming router-to-AdGuard DNS transport, while the selected AdGuard-to-Quad9 upstream uses HTTPS.

### Meaning of the proposed router commands

These were the configuration steps I noted down for ordered DNS forwarding on Cudy. I verified the behavior later in chapter 13, though I do not have a full transcript of each command being applied.

```sh
test -e /etc/config/dhcp.before-adguard ||
    cp /etc/config/dhcp /etc/config/dhcp.before-adguard

cat > /etc/homelab-dns-upstreams.conf <<'EOF'
nameserver 192.0.2.5
nameserver 1.1.1.1
EOF

uci set 'dhcp.@dnsmasq[0].resolvfile=/etc/homelab-dns-upstreams.conf'
uci set 'dhcp.@dnsmasq[0].noresolv=0'
uci set 'dhcp.@dnsmasq[0].strictorder=1'
uci set 'dhcp.@dnsmasq[0].allservers=0'
uci set 'dhcp.@dnsmasq[0].localuse=1'
uci commit dhcp
/etc/init.d/dnsmasq restart
```

| Command or setting | Meaning |
|---|---|
| `test -e ... || cp ...` | Check whether the backup exists; copy the current DHCP/DNS configuration only if it does not. An earlier backup is preserved. |
| `cat > ... <<'EOF'` | Create or overwrite the file with the literal lines up to the closing `EOF`. |
| `nameserver` lines | File contents defining AdGuard first and Cloudflare second, rather than shell commands. |
| `uci set` | Stage a change through OpenWrt's configuration interface. `dhcp` is the configuration file; `@dnsmasq[0]` selects its first dnsmasq section. |
| `resolvfile=...` | Read upstream resolver addresses from the specified custom file. |
| `noresolv=0` | Leave resolver-file reading enabled; zero disables the option named noresolv. |
| `strictorder=1` | Try upstream resolvers in file order. Retry and failure behavior still need a live test. |
| `allservers=0` | Disable sending each query to all upstreams simultaneously. |
| `localuse=1` | Make the router's own default name resolution use its local dnsmasq service. |
| `uci commit dhcp` | Save the staged configuration persistently. |
| `/etc/init.d/dnsmasq restart` | Restart the dnsmasq service to apply the settings; does not reboot the router. |

The desktop test `nslookup example.net 192.0.2.1` explicitly queries Cudy. It does not change or verify the desktop's default DNS setting. To inspect default behavior, run `ipconfig /all` and `nslookup example.net` without a server argument, then check AdGuard's log. Cached router responses might not appear as new upstream requests.

### Coverage of wired and wireless devices

At this stage, before the VLAN migration, clients obtaining DNS automatically from Cudy should use `192.0.2.1`, whether they connect through the Ethernet switch or the Cudy's LAN Wi-Fi. The router forwards uncached public-domain queries to AdGuard when available. Clients therefore continue to display Cudy as their configured DNS address; AdGuard supplies filtering upstream.

Devices connected directly to ISP Wi-Fi are on the upstream ISP network and are not covered by this configuration. A manually selected external resolver, externally directed secure/private DNS, or VPN-provided DNS may bypass the router's chosen DNS path. Future guest networks or VLANs need their own DHCP/DNS and firewall checks. No DNS-enforcement firewall rules have been applied in this journal.

**Subsequent results:** Chapter 13 records blocking, stopped-container fallback and restored blocking. Default DNS coverage for every wired/wireless client remains unverified. Filtering is unavailable while requests use the public fallback.

References: [OpenWrt DHCP/DNS configuration](https://openwrt.org/docs/guide-user/base-system/dhcp), [dnsmasq manual](https://dnsmasq.org/docs/dnsmasq-man.html), [RFC 9460: HTTPS DNS records](https://www.rfc-editor.org/rfc/rfc9460.html), [Firefox DNS over HTTPS](https://support.mozilla.org/en-US/kb/firefox-dns-over-https).

## 13 — DNS forwarding and failover validation

### A: AdGuard running — passed

On 6 October I queried Cudy from my desktop and received the blocking address `0.0.0.0` for `example.net`. The router log records the same query from `<LAB_CLIENT>`, forwarding to AdGuard at `192.0.2.5`, and the reply `0.0.0.0`. This validates router forwarding and the expected blocking response for the temporary `||example.net^` rule. I did not save the AdGuard query-log view of the matched rule at this step.

```powershell
nslookup -type=A -timeout=3 -retry=3 example.net. 192.0.2.1
```

The queried DNS server is `OpenWrt.lan`, address `192.0.2.1`. The answer for `example.net` is `0.0.0.0`.

The relevant request follows this anonymized sequence:

```text
query[A] example.net from <LAB_CLIENT>
forwarded example.net to 192.0.2.5
reply example.net is 0.0.0.0
```

A subsequent repeated lookup is answered from Cudy's cache as `0.0.0.0`. Clear that cache before testing AdGuard shutdown; otherwise a cached blocked answer could conceal the fallback behavior.

### B: AdGuard container stopped — passed with a client retry

In Proxmox, shut down only CT 100 and wait until its status is stopped. Keep Cudy and the Vaio host running. Restart dnsmasq on Cudy to clear the cached blocking response, repeat the desktop lookup, and inspect the matching router logs:

```sh
/etc/init.d/dnsmasq restart
```

```powershell
nslookup -type=A -timeout=3 -retry=3 example.net. 192.0.2.1
```

```sh
logread -e dnsmasq | grep 'example.net' | tail -n 15
```

On 6 October I stopped CT 100 and repeated my DNS test. The first request went to `.5`; approximately three seconds later a repeated query went to `1.1.1.1`. Public A records followed. Windows displayed one three-second timeout before the successful answer.

| Sequence | Observed event |
|---|---|
| First query | Query from `<LAB_CLIENT>` forwarded to AdGuard at `.5`. |
| About three seconds later | Repeated query forwarded to external fallback `1.1.1.1`. |
| Following reply | Public IPv4 answers returned. |

This establishes external fallback for the tested lookup with the AdGuard container stopped and Cudy's cache cleared. It does not establish zero-delay failover or identical behavior for every application. The observed fallback depends on the Windows client's retry after three seconds; strict-order is not a global health check that permanently switches all future requests to the fallback. New uncached queries may incur a delay while AdGuard remains unavailable. Filtering is bypassed during this public-fallback path.

The `udhcpc: no lease, failing` line also appears during dnsmasq restart. OpenWrt's startup script uses a DHCP-client probe to check for another DHCP server on a LAN interface, which is consistent with this message; the displayed message alone does not establish an ISP lease failure. The successful public-DNS exchange demonstrates upstream connectivity during the lookup.

References: [dnsmasq retry behavior](https://dnsmasq.org/docs/dnsmasq-man.html), [OpenWrt dnsmasq startup script and DHCP probe](https://git.openwrt.org/openwrt/staging/hauke/tree/?path=package/network/services/dnsmasq/files/dnsmasq.init).

### C: AdGuard restarted — passed after cache clearing

I then started CT 100 again. After restarting dnsmasq to clear Cudy's cache, a desktop query from `<LAB_CLIENT>` was forwarded to `.5` and received the blocking answer `0.0.0.0`. The desktop lookup displayed that answer with no timeout message.

```text
query[A] example.net from <LAB_CLIENT>
forwarded example.net to 192.0.2.5
reply example.net is 0.0.0.0
```

| Scenario | Recorded result |
|---|---|
| AdGuard running | Passed: `.5` supplied the blocking answer. |
| AdGuard container stopped | Passed: public fallback `1.1.1.1` supplied IPv4 answers after one three-second client timeout. |
| AdGuard container restarted | Passed after router cache clearing: `.5` supplied the blocking answer again, with no displayed timeout. |

These tests validate the selected DNS paths for the tested desktop A-record lookup. Each scenario was run after a dnsmasq restart to clear router caches; recovery during an uninterrupted running dnsmasq instance and its existing caches was not separately tested. Cached public answers may persist until their TTL expires after AdGuard returns. No guarantee of instant failover or identical application retry behavior is implied.

### Test cleanup — to verify

1. In AdGuard's custom filtering rules, remove only the temporary `||example.net^` rule and apply the change.
2. On Cudy, disable diagnostic logging and restart dnsmasq to clear the cached blocking answer:

```sh
uci set 'dhcp.@dnsmasq[0].logqueries=0'
uci commit dhcp
/etc/init.d/dnsmasq restart
```

3. From the desktop, confirm the test domain resolves to public addresses again with AdGuard still running:

```powershell
nslookup -type=A example.net. 192.0.2.1
```

Whole-Vaio shutdown and a live AdGuard instance with an unavailable Quad9 upstream have not been tested. Per-device default-DNS coverage has not been established for every wired/wireless device. Tailscale was pending at this stage; chapter 14 records its later deployment.

## 14 — Tailscale deployment on the VAIO

On **7 October 2026** I got Tailscale working. I decided to run it natively in an unprivileged LXC on the VAIO (CT **102**, example address `192.0.2.6`) instead of installing it on Cudy. This saves the router its limited storage. I keep my account details and VPN keys private.

My setup notes include nesting/keyctl, access to `/dev/net/tun`, prerequisites and the official Tailscale install script:

```sh
apt update
apt install -y curl ca-certificates
curl -fsSL https://tailscale.com/install.sh | sh
systemctl enable --now tailscaled
```

Subnet-router configuration I used as a reference:

```sh
# Historical example: substitute the real lab subnet before advertising.
cat > /etc/sysctl.d/99-tailscale.conf <<'EOF'
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
EOF
sysctl -p /etc/sysctl.d/99-tailscale.conf
tailscale up --advertise-routes=192.0.2.0/24 --accept-dns=false
```

I went through the authentication and route approval setup and confirmed I could connect. I did not save the complete command output or final route-approval screen, and I still need to document a separate mobile-data test. My configuration plan kept the default subnet-router SNAT.

`tailscaled` service enablement and Proxmox **Start at boot** are different: one starts the daemon inside the guest; the other starts the guest with its host. I wanted both enabled, but I still need to verify the guest startup setting and test a reboot. Preserve guest VPN state through reboots. This access path is unavailable whenever the container or VAIO is off.

My later screenshot still showed a 1000 MiB cap. I considered reducing it to 256–512 MiB, but did not record applying that change.

References: [Tailscale unprivileged LXC](https://tailscale.com/docs/features/containers/lxc/lxc-unprivileged), [subnet-router setup](https://tailscale.com/docs/features/subnet-routers/how-to/setup).

## 15 — HP Proxmox installation and updates

On **8 October 2026** I replaced the HP's Windows 11 installation with Proxmox VE and accessed its web interface. I refer to this host as `pve-compute` in the documentation, with example address `192.0.2.4`.

| Installer observation | Recorded value |
|---|---|
| Target | Nominal 256 GB UMIS NVMe, about 238.47 GiB displayed |
| Filesystem | ext4 |
| Disk-size option | 238.0; other displayed size fields blank/automatic |
| Management interface | Wired `r8169` |
| Alternate interface | Wi-Fi `iwlwifi`, not selected for management |
| Address / gateway / DNS | `.4/24` / router `.1` / router `.1` |
| Pin interface names | Selected |

I enabled SVM virtualization in the BIOS. AMD DASH was also selected at that point; I still need to verify whether I left it enabled. I initially got a 401 error when logging into Proxmox but managed to get in afterward. I did not establish the cause of the error or keep a record of the final FQDN suffix.

Initially HP reported PVE 9.2.2 with kernel `7.0.2-6-pve`; VAIO reported PVE 9.2.21 with kernel `7.0.14-20-pve`. After updates, both reported:

```text
pve-manager/9.2.21/4f6e0ac86f9e8c7f
running kernel: 7.0.14-22-pve
```

HP `free -h` showed 6.7 GiB usable RAM, 1.6 GiB used, 5.1 GiB available and 6.7 GiB swap with none used. Unit conversion and hardware reservations can contribute to the difference from 8 GB installed. Exact GPU-reserved memory was not measured. Final partition sizes were not independently listed.

## 16 — Proxmox Datacenter Manager

On **8 October 2026** I installed PDM **1.1.7** on the VAIO and got both Proxmox hosts online in one dashboard. I decided to keep the hosts independent rather than form a PVE cluster. This way shutting down the VAIO does not introduce a shared cluster quorum dependency.

| Guest setting | Recorded configuration |
|---|---|
| CT / host | 200 / `pve-core` |
| OS | Debian 13 |
| Privilege | Unprivileged |
| CPU | One-core limit |
| RAM / swap | 1 GiB / 512 MiB cap |
| Storage | 16 GiB allocated on `local-lvm` |
| Address / interface | Fictional `.10` / HTTPS port 8443 |

I installed PDM natively in Debian using `proxmox-datacenter-manager-container-meta`, rather than using Docker. My setup notes cover Debian 13/Trixie and `pdm-no-subscription`, though I did not save the final repository listing.

I added both hosts as remotes (called `core` and `compute` here). A remote ID is a local management label, not a username, IP or cluster-join operation. The dashboard showed two reachable remotes, two online PVE nodes, no VMs, three running containers and one stopped container. AdGuard, Tailscale and PDM were the running guests; the stopped guest's role was unrecorded.

No PBS was registered in that view; this does not establish whether separate PVE backup jobs exist. A no-valid-subscription notice does not indicate failed connectivity. I still need to check the start-at-boot setting and test a host reboot. Hosts continue operating when the PDM dashboard is down. PDM does not pool RAM/storage, replicate guests or provide HA.

References: [PDM installation](https://pdm.proxmox.com/docs/installation.html), [remotes](https://pdm.proxmox.com/docs/remotes.html), [web UI](https://pdm.proxmox.com/docs/web-ui.html), [subscription FAQ](https://pdm.proxmox.com/docs/faq.html).

## 17 — Memory review and service planning

The latest VAIO snapshot with PDM running showed **3.8 GiB total, 1.8 GiB used, 2.0 GiB available**, and **32 KiB swap used**. AdGuard used **61.35 MiB / 1000 MiB**, Tailscale **32.11 MiB / 1000 MiB**, and PDM **110.06 MiB / 1 GiB**. PDM disk use was **2.52 GiB / 15.58 GiB**. These are light-activity snapshots, not peak-load measurements.

LXC memory caps limit growth; they do not reserve that entire amount as physical RAM. Reducing an idle cap does not release the difference as previously reserved memory. Linux `available` includes reclaimable memory; `free` alone understates usable headroom. Although PDM was using very little RAM when I checked, I considered keeping its 1 GiB cap until I had a better idea of its peak usage.

At this stage I was considering **Nginx Proxy Manager** (planned address `.7`) on the VAIO, with one core, 768 MiB RAM, 256 MiB swap and 8 GiB disk using SQLite. I had not installed or tested it yet. NPM is a poor fit for Cudy's limited persistent flash; plain Nginx is smaller, and the conclusion does not apply to every possible Nginx configuration.

I was also thinking of adding a password manager such as Vaultwarden later; neither option was installed at this stage. Media, file-sync, Homepage, Uptime Kuma and other compute services remain possible future work. Hardware transcoding has not been configured or tested. PDM aggregate figures are totals across independent nodes, not a memory/storage pool.

One thing I learned was that nesting is not only relevant to Docker. Some systemd features used in native Debian LXCs can require it, so I did not treat disabling nesting as an automatic improvement.

References: [PVE LXC memory settings](https://github.com/proxmox/pve-docs/blob/master/pct.adoc), [Debian free manual](https://manpages.debian.org/trixie/procps/free.1.en.html), [NPM setup](https://nginxproxymanager.com/setup/), [systemd/nesting guidance](https://github.com/proxmox/pve-docs/blob/master/pct.adoc).

## 18 — LAN port scan; firewall review deferred

On **8 October 2026**, I looked at open TCP ports on my LAN; see [my test results](evidence.md). I did not keep the exact scan command. Counts are consistent with a common default 1000-port scan, but exact options and coverage remain unverified. UDP and all 65,535 TCP ports were not demonstrated as tested.

Open listeners reachable from the LAN do not prove public internet exposure. Basic service labels identify conventional port names, not confirmed installed software or versions. `squid-http` on 3128 does not prove Squid is installed; Proxmox commonly uses it for the SPICE proxy. HP's TCP 111 listener needs process identification. Port 8006 did not appear in the displayed scan even though PVE web access works; omission is not proof it is closed.

At this stage I had not gone through my WAN and upstream forwarding/DMZ/UPnP settings, public IPv6 or an external-source test. I could not conclude anything about my public exposure from the LAN scan alone. A reverse proxy does not close backend ports or replace firewall rules. Same-subnet traffic normally travels through the switch without crossing the router's routed firewall.

I planned to check `uci show firewall` on OpenWrt and `ss -lntup` on HP next, but put that review aside for the time being. I had not yet applied changes to close ports or installed NPM. Future restrictions must preserve intended PDM-to-PVE access on 8006 and Tailscale management paths.

I finished that session by updating my notes instead of making more configuration changes.

References: [Nmap port states](https://nmap.org/book/man-port-scanning-basics.html), [port selection](https://nmap.org/book/man-port-specification.html), [PVE firewall/service ports](https://github.com/proxmox/pve-docs/blob/master/pve-firewall.adoc), [OpenWrt security](https://openwrt.org/docs/guide-user/security/openwrt_security).


## 19 — Guest Wi-Fi and subnet separation

On **11 October** I got the separate Guest Wi-Fi working and tested internet access and isolation. The Guest AP is mapped to `guest`, using `br-guest` with no physical switch member. Its gateway is represented here by `203.0.113.1/24`.

| Setting | Recorded / supplied value |
|---|---|
| Guest DHCP | IPv4 enabled; start 100, limit 150, lease 12h |
| Client DNS advertisement | DHCP option `6,203.0.113.1` |
| Zone | INPUT Reject; OUTPUT Accept; forwarding to WAN only |
| Router DNS exception | TCP/UDP destination 53 on own Guest gateway |
| Router DHCP exception | UDP source 68 → destination 67; no fixed destination IP |
| Upstream private-network block | Guest → WAN destination `198.51.100.0/24`, Reject, IPv4 |
| Wireless peer isolation | Planned; still need a two-client test |

DHCP option 6 advertises a DNS-server address, not a port. DNS/DHCP exceptions accept traffic into Cudy itself. Cudy then forwards DNS to AdGuard, using the existing upstream/fallback design. No direct Guest access to AdGuard's dashboard is intended.

In this LuCI workflow, the destination selector did not expose the intended router-input choice. Cloning a working INPUT rule preserved the needed classification. A rule with a destination forwarding zone is a different path. Completed rules were checked for **Accept input**.

Guest isolation is based on firewall policy as well as a separate subnet. A hidden SSID is not an access-control boundary. A captive portal, open SSID and 24-hour access expiry from an example article were not deployed. IPv6/peer isolation still need full tests.

## 20 — Switch discovery and management recovery

At one point I could no longer reach the switch at its static IP. I noticed that my VPN was enabled on the desktop, so I disabled it and tried some temporary IP and ARP checks. I learned that a missing entry in the ARP cache alone was not enough to conclude that the switch was offline.

Using the **Omada Discovery Utility**, I found the switch at a different DHCP address. I reapplied the static address (represented here by `192.0.2.2`) and could access its interface again.

My recovery notes were to set the `/24` mask, gateway `192.0.2.1`, disable the switch DHCP client and use the separate **Save** button. I still needed to check the return gateway and whether the settings survived a reboot. There had been power outages, but I did not establish that they caused the address change.

I also ran into a Windows shell difference: `Get-NetAdapterBinding` is a PowerShell cmdlet, while I can use `netsh` addressing commands from CMD. I noted that the desktop should go back to automatic IP/DNS settings after troubleshooting.

## 21 — Final VLAN IDs and physical-port correction

I settled on **VLAN 10 for Homelab** and **VLAN 20 for Trusted** at this stage. Guest remains Wi-Fi-only on its own bridge/subnet. This supersedes the early drawing with Guest VLAN 10 and Homelab VLAN 30.

I corrected my earlier drawing: **port 2 goes to the VAIO** and **port 3 goes to the HP**. Port 1 goes to Cudy LAN1, port 4 is spare and port 5 goes to the desktop.

I enabled 802.1Q and first staged the switch with all ports untagged in VLAN 1/PVID 1, adding tagged VLANs 10 and 20 on port 1. Other ports were nonmembers of the new VLANs. Management remained VLAN 1 and ingress checking was enabled.

This prepares the trunk definitions without moving endpoint traffic. Startup persistence remains untested.

## 22 — Cudy bridge VLAN and Trusted interface staging

My bridge plan kept VLAN 1 untagged/PVID on LAN1–3 and added tagged VLANs 10/20 on LAN1, with Local participation checked. I had not kept the full final bridge table at this point.

A later interface screenshot showed:

| Interface | Device | State |
|---|---|---|
| `guest` | `br-guest` | Separate Guest gateway, active |
| `lan` | `br-lan.1` | Existing LAN gateway, active |
| `trusted` | `br-lan.20` | Separate Trusted gateway, active; no client test recorded |
| Extra `homelab` | `br-lan.10` | Marked for deletion |

At this point my plan was to **reuse `lan` for Homelab**, moving its device to `br-lan.10` and keeping the server addresses. I had to avoid making two static interfaces for the same subnet. I planned to remove the extra `homelab` logical interface while keeping VLAN 10 itself. I did not record the final apply result. This October plan was later superseded by the deployed configuration with a separate Management subnet and `homelab` zone.

For Trusted I planned DHCP start 100, limit 150, lease 12h and option `6,<TRUSTED_GW>`, with DHCPv4 enabled and RA/DHCPv6/NDP disabled for the first IPv4 tests. Those final DHCP settings were not fully audited. The main AP still belongs to `lan` in the last verified mapping.

Wired WAN carrier absence is expected when the actual uplink is wireless `wwan`; it is not by itself an ISP outage.

## 23 — Trusted firewall exceptions

The Trusted zone screenshot showed INPUT Reject, OUTPUT Accept and intra-zone forwarding Reject. I wanted general forwarding to WAN only, with explicit exceptions for Trusted → LAN. I still had to verify the saved forwarding rules.

Three reviewed INPUT rules cover router DNS, DHCP and administration. They had both address families selected. I noted the corrections I needed to make: IPv4 only and both TCP and UDP for DNS. The screenshot did not establish the exact DNS protocol selection.

My planned administration FORWARD rules for Trusted → existing `lan` covered the PVE hosts `.3`/`.4` on TCP 22/8006, PDM `.10` on TCP 8443 and switch `.2` on TCP 80. I had still to verify the final rules and live access from Trusted.

The rule names and fields are listed in the [migration runbook](vlan-migration.md). Stateful replies do not require a broad reciprocal initiation rule. Same-VLAN traffic bypasses the router firewall.

## 24 — AdGuard dashboard port and latest stopping point

I had trouble accessing AdGuard when I added `:3000` to its address. I wanted to figure out which port the dashboard was actually using before I added the corresponding firewall rule. I had not recorded the final URL or listener at this point.

Port 80 had appeared in my earlier scan. My next check was to open the working address and look at the URL scheme: **HTTP means TCP 80; HTTPS without an explicit port means TCP 443**. A port-specific redirect/listener check remains available if needed.

The `Allow-Trusted-AdGuard-Admin` rule I planned was: source `trusted`, destination `lan`, AdGuard `.5`, TCP on the verified dashboard port, Accept, IPv4 only and blank source IP/port. It should say **Accept forward**. I had not verified the saved rule or tested access from Trusted at this stage.

## 25 — Migration still pending

My next steps in October were rule/interface verification; one Trusted wireless test device while desktop remains wired on VLAN 1; desktop port 5 migration to VLAN 20; explicit switch management decision; then Homelab server/router cutover to VLAN 10.

Keeping switch management in Homelab with its current address preserves the baseline but permits same-VLAN server access. Moving it to Trusted requires a changed IP/gateway and revised rule. I had not decided between those choices at this point.

The final migration should preserve current Proxmox/guest IPs, PDM remotes and DNS upstreams. Hosts/guests remain untagged behind switch access ports. Post-cutover isolation, DNS fallback, remote Tailscale, restart persistence and IPv6 tests remain outstanding.

## 26 — Updating my project notes

On 11 October I stopped to organize my documentation and notes about the current setup, VLAN migration and future goals.

My main priority at that point was to finish separating the networks, then work on backup, restoration and availability. I was still deciding what I would run on the HP and considering NPM on the VAIO. Media, file sync, password management and an AI-security sandbox remain options, not deployed services.

I kept my actual network addresses and device/account identifiers out of the documentation.

References for chapters 19–26: [OpenWrt firewall](https://openwrt.org/docs/guide-user/firewall/firewall_configuration), [DSA](https://openwrt.org/docs/guide-user/network/dsa/converting-to-dsa), [DHCP](https://openwrt.org/docs/guide-user/base-system/dhcp), [ES205G user guide](https://static.tp-link.com/upload/manual/2024/202408/20240813/1910013715_Omada%20Easy%20Managed%20Switch_UG.pdf), [AdGuard configuration](https://github.com/AdguardTeam/AdGuardHome/wiki/Configuration), [PDM web UI](https://pdm.proxmox.com/docs/web-ui.html).

## 27 — HP RAM upgrade and initial AI service experiment

I upgraded the HP from 8 to 16 GB of RAM so I could move my local AI assistant off my Windows desktop. I checked the memory using `dmidecode -t 17` and `free -h`. Both 8 GB DDR4 modules were recognized in separate channels at 2667 MT/s and Linux showed about 14 GiB usable. At idle I had 2.0 GiB used and 12 GiB available. The Ryzen 5 PRO 2400G has 4 cores and 8 threads. I initially could not access the Proxmox interface, but restarting the mini PC restored it. I did not establish why it had become unreachable.

For the assistant I created a Debian LXC with a 10 GiB RAM limit. I learned that the limit is a cap, not RAM that Proxmox permanently takes away from the host. The guest showed a root filesystem of about 79 GiB. Installing Ollama 0.40.13 initially failed because `zstd` was missing, but after installing that dependency I got the service working and pulled two Qwen models whose IDs matched the ones on Windows. The Debian system Python stayed at 3.13.5, while my application venv used 3.14.2 to match Windows. `pip check` passed and the tokenizer test produced 13 tokens. I did not document a finished end-to-end Linux application migration. I eventually deleted that guest (see chapter 31).

Before the migration I tried to use a local DNS name for the assistant. AdGuard returned the correct private IP, but OpenWrt returned NXDOMAIN and logged a possible DNS rebind attack. I learned why private answers from an upstream DNS server can trigger rebind protection. I decided not to add a local exception yet.

## 28 — Minecraft service migration and double NAT

I moved the Minecraft server onto the HP. I verified that `minecraft@survival` was active, Java was listening on TCP 25565 and I could connect from inside my network. The current VM is 110 on Homelab VLAN 10.

Getting it accessible to friends from outside was a bit more involved. I compared the ISP router's WAN IP with the result of an external IPv4 check and they matched. The Cudy itself still had a private WAN address behind the ISP router. I needed a port forward on both routers. One of my initial OpenWrt rules was missing the actual internal VM IP. My attempts from a laptop connected to mobile data timed out or were refused, and `tcpdump` inside the guest showed no incoming packets. I eventually got the forwarding working and could connect externally. This was a useful exercise in tracing connections through double NAT.

I also looked into DDNS so the players can use a hostname instead of changing their saved server IP each time mine changes. I still need to record the final DDNS setup and test its refresh. See [my service notes](services.md#compute-host-minecraft--vm-110) for maintenance and backup checks.

## 29 — Vaultwarden deployment on the core host

I wanted to host my own password manager. My first thought was a VM with Docker, but the old VAIO has only 4 GB of installed memory and `/dev/kvm` was not available. I went with Debian 13 in an unprivileged LXC (CT 103) with nesting and Docker Compose. At my last check the `vaultwarden/server:1.37.5` container was healthy, with port 80 mapped to `127.0.0.1:8080` inside the LXC.

I set up Tailscale Serve so I could access the vault securely through my tailnet instead of opening it to the internet. I reached the login page and set up my account. I also changed the default allow-all Tailscale source rule to my identity; the destinations and ports are still broad for my own account. I am the only user in my tailnet for now. If I add family members later, I need to set up their access separately.

I left the backup setup for another day. See [my Vaultwarden notes](services.md#vaultwarden--ct-103). I want an off-host backup and a tested way to restore it before relying on the service for important credentials.

## 30 — DNS filtering and OpenWrt maintenance preparation

I experimented with blocking some telemetry domains through AdGuard and captured a TCP DNS exchange that returned `0.0.0.0`. That was the result I wanted to see for the blocked query; I cannot conclude from this alone that all telemetry is blocked.

I also started preparing an OpenWrt firmware update. My Cudy WR3000 v1 (`cudy,wr3000-v1`, `mediatek/filogic`, squashfs) was running 25.12.5 with kernel 6.12.94. `df -h` showed 5.6 MiB free overlay storage and about 116.6 MiB available under `/tmp`. I downloaded a configuration backup and added `/etc/homelab-dns-upstreams.conf` to the list of files kept during sysupgrade. I checked that it appeared in `sysupgrade -l`. Attended Sysupgrade successfully built the 25.12.6 image, with Keep settings selected. I still need to record the installed version and verify DNS, VLANs and the other services after the upgrade.

## 31 — Latest topology: dedicated development VLAN

On **19 December 2026**, I updated my network map. The wired migration is complete: switch management is on VLAN 1 in its own subnet, the servers use VLAN 10, and my desktop uses VLAN 20. I have also added a separate VLAN 30 for a Debian 13 development VM. Guest Wi-Fi stays separate.

Since I only have one Ethernet connection to the HP, I configured switch port 3 to carry VLAN 10 untagged and VLAN 30 tagged, with a VLAN-aware Proxmox bridge. I set tag 30 on the development VM's virtual NIC while keeping the HP management interface and Minecraft untagged. Inside the development VM, I do not need to configure tag 30 again. Port 4 is back on access VLAN 10 and currently unused.

I want to work in the VM through VS Code Remote SSH from my desktop, while restricting what the VM can reach. I set up key-only SSH and allow only the required DNS/DHCP traffic to Cudy, public IPv4 TCP 80/443 and two specific NTP endpoints for new outgoing traffic. The private/shared network blocks come before the web rules. I still need to repeat the isolation tests periodically, especially after updating the router. I am not treating the VM as completely disconnected from the internet.

I also deleted my former local AI assistant. The HP now runs the Minecraft VM (110) and development VM (100); the VAIO still hosts my infrastructure LXCs and the stopped AI-memory guest. I noticed some old Assistant-named port 8000 rules in my firewall. Reviewing those is on my cleanup list. My [current architecture](architecture.md) and [VLAN rules](vlan-migration.md) replace the staged October plans.

# Privacy and Publication Notes

I keep this repository public so I can share what I am learning and document the technical side of my homelab. I use example IPs and aliases for my devices and keep sensitive configuration details private. Hardware, software versions, guest IDs, VLANs, relevant ports and resource measurements are useful to keep in the documentation.

| Information | What I publish |
|---|---|
| Real LAN/upstream addresses | Documentation-only ranges or role placeholders |
| Unique IPv6 addresses/prefixes | Omitted |
| Original hostnames, tailnet names/IPs, remote IDs and DDNS | Role aliases or omitted |
| SSIDs, wireless credentials, MACs, serials | Omitted |
| Passwords, keys, API/auth tokens and recovery material | Excluded |
| Personal usernames, emails, device identities, player identities | Omitted |
| Raw logs, firewall/configuration exports, backups | Excluded |
| Original network map, screenshots and photographs | No new originals published |

`192.0.2.0/24` represents Homelab; `198.51.100.0/24` represents ISP transit; `203.0.113.0/24` represents Guest. Management, Trusted and Development use role placeholders such as `<MGMT_NET>`, `<TRUSTED_NET>` and `<DEV_NET>`. All six real subnets are distinct `/24` networks. Neither these addresses nor VLAN IDs can be used to derive real deployment addresses. `pve-core` and `pve-compute` are documentation aliases, not actual renames. `dev` is a documentation alias for the development firewall zone. Public resolver/NTP addresses, standard blocked private address ranges and vendor links retain their technical meaning.

I use [sanitized test results](evidence.md) for most of my evidence. The existing screenshots and photographs are from earlier work and I have not done a new review of their redactions or Git history. See [screenshot handling](../assets/screenshots/README.md).

Before adding new screenshots or logs, I need to review them for actual addresses, credentials and identifying information, including metadata. Covering a password field is not enough if other details are still visible. I keep real configuration backups and the original network map outside GitHub. If a secret ever ends up in Git history, simply removing it from the latest version will not revoke it.

The `.gitignore` excludes screenshots, common private folders, credential files and archives from routine staging. It cannot remove already tracked files or guarantee privacy.

Reference: [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737).

# Privacy and Publication Notes

This is the **public, anonymized documentation edition**, refreshed 24 December 2026. It retains hardware models, observed software versions, guest IDs, VLAN design, service ports, resource measurements and learning outcomes.

| Information | Handling in this update |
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

[Sanitized evidence](evidence.md) uses anonymized tables and selected transcriptions instead of adding private source material. Existing tracked screenshots and photographs predate this update and are left unchanged; their redaction status and Git history have not been audited. See [screenshot handling](../assets/screenshots/README.md).

No network settings, credentials or Git history are changed by sanitizing this update. Do not publish any original-to-fictional identity map. Review new images, files, transcripts and metadata before publication. A hidden password field alone is insufficient. If a credential was already exposed elsewhere, redaction does not revoke it; credential rotation is separate.

The `.gitignore` excludes screenshots, common private folders, credential files and archives from routine staging. It cannot remove already tracked files or guarantee privacy.

Reference: [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737).

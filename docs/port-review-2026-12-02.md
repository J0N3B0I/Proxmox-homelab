# Open-port review and access restrictions

Reviewed December 2, 2026, local time. Some UTC test timestamps fall on December 3.

## Outcome

Restricted two unnecessarily broad Wazuh LAN access paths without restarting any service or guest. TCP **55000** (manager API) and **1515** (agent enrollment) are no longer allowed from the entire home subnet in either its IPv4 or configured IPv6 rule. The Proxmox host retains an explicit IPv4 exception for controlled administration and enrollment. The services still listen inside Wazuh; this is a network-access restriction rather than a software patch or shutdown.

The dashboard uses its API locally. Existing agents use TCP 1514 for reports and retain that path. Authenticated local API access with the dashboard's configured credentials returned the agent inventory after the change; all four remote agents were active. No credentials are included in this report.

## Ports retained and why

| System | Port or service | Observed restriction / purpose |
| --- | --- | --- |
| Proxmox | TCP 22, 8006, 3128 | Existing management firewall policy; SSH, web management, SPICE console proxy retained |
| Proxmox | TCP 1514 | Bound to the lab bridge address and allowed only from the practice guest |
| Proxmox/media/Wazuh | UDP 41641 | Tailscale encrypted transport; needed for private remote access |
| Media container | Nine application ports | Bound to its Tailscale address; Jellyfin 8096 also bound to its LAN address for local viewing |
| Media container | TCP 22 | Existing LAN SSH access retained |
| Media Docker network | 2375 and 8191 | Docker socket proxy and helper not published to the container's host interfaces |
| Wazuh | TCP 443 | LAN dashboard preserved; current listener is IPv4 |
| Wazuh | TCP 1514 | LAN agent-reporting preserved; current listener is IPv4 |
| Wazuh | TCP 1515, 55000 | Removed from whole-LAN allows; IPv4 Proxmox-host exception added. Local access remains. Existing Tailscale configuration preserved |
| Wazuh | TCP 9200, 9300 | Indexer listeners on loopback, not the LAN |
| Practice VM | TCP 22 | Host-only administration through its isolated bridge |
| Loopback listeners | DNS, mail, internal APIs and local tooling | Local-only listeners retained; they were not treated as externally open ports |

An open listener is not automatically a liability. Its purpose, authentication, binding address, and effective firewall path determine exposure. Closing required management or media ports would break intended use.

## Actual validation

A LAN-source probe from the media container reached Wazuh 1515 and 55000 before the change and could not connect afterward. It still reached SSH 22, dashboard 443, and agent events 1514. Indexer 9200/9300 were unreachable before and after.

Afterward, probes to both discovered global LAN IPv6 addresses could still reach SSH while 1515, 55000, 9200, and 9300 were unreachable. IPv6 dashboard/event probes were also unreachable, consistent with their IPv4-only listeners; that is not evidence of a newly disabled dashboard.

Proxmox-host probes still reached 1514, 1515, and 55000. Inside Wazuh, local API and indexer connections worked, and the dashboard's configured API credentials successfully retrieved all five monitoring sources: four remote agents and the local manager.

The firewall compiled and reached enabled/running with no pending changes. All 13 existing media container identities were unchanged, nine HTTP endpoint checks ended at 200 after redirects, and the manager, indexer, dashboard, and Filebeat were active. A fresh harmless create/modify/delete exercise produced matching real-time manager and indexed alerts with expected hashes. The practice guest's existing event-only path remained available.

## Future enrollment and rollback

Use the Proxmox host as the approved LAN source for enrollment or API administration. A new agent elsewhere on the LAN needs a deliberate, narrowly scoped temporary enrollment exception or enrollment through the host. Preserve TCP 1514 for established agents. Existing Tailscale transport was not altered; this review does not verify or change tailnet identity ACLs.

The private pre-change firewall backup is retained locally. To reverse only this change, remove the new Proxmox-host exception and restore 1515/55000 to the two previous LAN allow rules, compile, allow the firewall to apply, and retest. Restoring the broad rules reopens the exposure addressed here. No rollback was required.

## Scope and remaining uncertainty

This review enumerated actual listeners on the Proxmox host, media container and Docker publications, Wazuh VM, and isolated practice VM, then tested relevant ports. It was not a full TCP-range discovery scan or software vulnerability audit. The Raspberry Pi's agent was active, but its own ports were not inventoried.

No Tailscale Serve/Funnel configuration was present on the inspected host, media container, or Wazuh VM. Router forwarding and independent internet-side IPv4/IPv6 reachability were not inspected. Therefore this review does not certify that the entire homelab has no internet exposure or vulnerabilities. Existing kernel findings and backup limitations are separate work items.

## Evidence and references

- [Sanitized before/after port checks and regression evidence](../evidence/port-review-2026-12-02.json)
- [Wazuh architecture and required ports](https://documentation.wazuh.com/current/getting-started/architecture.html)
- [Wazuh agent enrollment requirements](https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/requirements.html)
- [Proxmox firewall and management ports](https://github.com/proxmox/pve-docs/blob/master/pve-firewall.adoc)

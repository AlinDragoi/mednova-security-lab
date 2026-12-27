# Chapter 02 — Architecture

**On-Premises Enterprise Operations · Enterprise telemetry ingestion with Splunk Enterprise**

This directory documents the implemented MedNova on-premises environment, its five virtual machines, and the collection paths that deliver security and operational telemetry to Splunk Enterprise on `MN-FS01`.

## Architecture diagram

![MedNova Chapter 02 — On-Premises Enterprise Architecture](./MedNova-Chapter-02-Architecture.svg)

[Open the full-size architecture diagram](./MedNova-Chapter-02-Architecture.svg)

The diagram is an implementation view of the current lab. It does not represent a distributed Splunk deployment, a high-availability cluster, or network traffic that the Zeek sensor does not receive.

## Virtual machine inventory

| System | Platform | Role | Address |
|---|---|---|---|
| `MN-DC01` | Windows Server 2025 | Active Directory Domain Services, DNS, Group Policy | `10.10.10.10` |
| `MN-FS01` | Windows Server 2025 | Splunk Enterprise 10.6.2.5, File Server auditing, PostgreSQL, IIS | `10.10.10.20` |
| `MN-CLIENT01` | Windows 11 Enterprise | Domain-joined workstation and endpoint telemetry | `10.10.10.100` (observed DHCP lease) |
| `MN-FW01` | pfSense CE 2.9.2 | Lab gateway, DHCP, firewall/system logging, Suricata IDS, syslog-ng | `10.10.10.1` |
| `MN-ZEEK01` | Ubuntu Server 24.04 | Zeek network sensor and Splunk Universal Forwarder | `10.10.10.30` |

## Network and identity baseline

- **Hypervisor:** VMware Workstation.
- **Lab network:** `VMnet2`, subnet `10.10.10.0/24`.
- **Active Directory domain:** `mednova.test`.
- **Default gateway and DHCP:** `MN-FW01` (`10.10.10.1`).
- **DHCP pool:** `10.10.10.100–10.10.10.199`.
- **Internal DNS:** `MN-DC01` (`10.10.10.10`).
- **Central SIEM:** Splunk Enterprise on `MN-FS01` (`10.10.10.20`).

The address shown for `MN-CLIENT01` is an observed DHCP lease; it is not documented as a static assignment.

## Telemetry coverage

The lab collects **eight telemetry categories across seven Splunk indexes**. File Server Auditing is routed to the `windows` index, which explains the difference between category and index counts.

| # | Telemetry category | Source / content | Splunk index |
|---:|---|---|---|
| 01 | Windows Endpoint Telemetry | Windows Security and PowerShell events from `MN-DC01` and `MN-CLIENT01` | `windows` |
| 02 | Sysmon Endpoint Telemetry | Sysmon process and system activity | `sysmon` |
| 03 | File Server Auditing | File and SMB access/audit events from `MN-FS01` | `windows` |
| 04 | pfSense Firewall Telemetry | pfSense system and firewall-related logs | `pfsense` |
| 05 | Suricata IDS Telemetry | Suricata EVE JSON alerts and events | `suricata` |
| 06 | Zeek Network Telemetry | Zeek network and protocol metadata | `zeek` |
| 07 | PostgreSQL Audit Telemetry | PostgreSQL audit and database activity | `postgresql` |
| 08 | IIS Web Server Telemetry | IIS W3C HTTP access logs | `web` |

## Collection paths and service ports

| Collection / service | Implementation | Port |
|---|---|---:|
| Splunk Universal Forwarder | Forwarded Windows and Zeek telemetry to the Splunk receiver | TCP `9997` |
| Splunk HTTP Event Collector (HEC) | Receives pfSense and Suricata data relayed through syslog-ng | TCP `8088` |
| Local Splunk inputs / file monitoring | Collects local File Server, PostgreSQL, and IIS log files on `MN-FS01` | Local |
| Splunk Web | Search, dashboards, and administration interface | TCP `8000` |

Splunk Web is the management interface, not an ingestion endpoint. The HEC and Universal Forwarder receiver are separate collection paths.

## SOC monitoring

The **MedNova SOC Operations Overview** dashboard contains **13 panels** and provides operational views for:

- Total events, active indexes, monitored hosts, and telemetry categories.
- Security telemetry activity, index distribution, and telemetry freshness.
- Suricata IDS alert severity and frequently triggered signatures.
- Windows authentication and Sysmon activity.
- File Server auditing.
- PostgreSQL, IIS, and Zeek activity.

The architecture diagram records the dashboard coverage at the time it was documented. The interactive dashboard requires `MN-FS01` to be running and Splunk to be reachable with valid access.

## Design boundaries and validation notes

- Splunk is deployed as a **single-instance lab platform**; this is not a distributed indexer cluster or a high-availability deployment.
- pfSense system-log ingestion is validated. The available evidence does not establish complete parsing and searchability of firewall filter `PASS` / `BLOCK` records.
- VMware `VMnet2` does not automatically mirror every east-west unicast flow to `MN-ZEEK01`. Zeek visibility is limited to traffic delivered to its sensor interface.
- File Server Auditing shares the `windows` index, resulting in eight telemetry categories mapped to seven indexes.

## Related Chapter 02 material

- [Chapter 02 overview](../README.md)
- [Evidence and validation notes](../Evidence/)
- [Technical reports](../Reports/)

# Chapter 02 — On-Premises Enterprise Operations

**Technical implementation:** Complete  
**Primary objective:** centralized Splunk ingestion from the configured on-premises telemetry sources.  
**Environment:** VMware Workstation · Windows Server 2025 · Windows 11 Enterprise · Ubuntu Server 24.04 · pfSense CE 2.9.2  
**Active Directory domain:** `mednova.test`

## Architecture

![MedNova On-Premises SOC Architecture](./Architecture/MedNova%20On-Premises%20SOC%20Architecture.svg)

The [Architecture documentation](./Architecture/) provides the VM inventory, network baseline, telemetry mapping, collection paths, and design boundaries. The SVG above is the single source-of-truth architecture diagram for Chapter 02.

## Virtual machine inventory

| System | Platform | Role | Address |
|---|---|---|---|
| `MN-DC01` | Windows Server 2025 | Active Directory Domain Services, DNS, Group Policy | `10.10.10.10` |
| `MN-FS01` | Windows Server 2025 | Splunk Enterprise 10.6.2.5, File Server, PostgreSQL 18, IIS | `10.10.10.20` |
| `MN-FW01` | pfSense CE 2.9.2 | Gateway, DHCP, firewall, Suricata, syslog-ng | `10.10.10.1` |
| `MN-ZEEK01` | Ubuntu Server 24.04 | Dedicated Zeek network sensor, Splunk Universal Forwarder | `10.10.10.30` |
| `MN-CLIENT01` | Windows 11 Enterprise | Domain-joined workstation and endpoint telemetry | `10.10.10.100` (observed DHCP lease) |

Zeek runs only on `MN-ZEEK01`. It is not installed on `MN-FW01`.

VMware `VMnet2` uses `10.10.10.0/24`. pfSense provides the lab gateway and DHCP services; `MN-DC01` provides internal DNS. The configured DHCP pool is `10.10.10.100–10.10.10.199`.

## Ingestion coverage

The implementation collects **eight telemetry categories across seven Splunk indexes**. File Server Auditing shares the `windows` index.

| Telemetry category | Collection path | Index | Validation |
|---|---|---|---|
| Windows Security and PowerShell — `MN-DC01` / `MN-CLIENT01` | Splunk Universal Forwarder → TCP 9997 | `windows` | Events searchable |
| Sysmon — Windows endpoints | Splunk Universal Forwarder → TCP 9997 | `sysmon` | Process, network, file, and registry events |
| File Server auditing — `MN-FS01` | Local Splunk input on `MN-FS01` | `windows` | Events 4660, 4663, 5140, and 5145 observed |
| pfSense system logs | pfSense → Splunk UDP input on port 5514 (restricted to `10.10.10.1`) | `pfsense` | `pfsense:syslog` events searchable |
| Suricata EVE JSON | syslog-ng on `MN-FW01` → Splunk HEC on TCP 8088 | `suricata` | `suricata:json` event types searchable |
| Zeek protocol logs — `MN-ZEEK01` | Splunk Universal Forwarder monitors `/opt/zeek/logs/current/` → TCP 9997 | `zeek` | `zeek:tsv` parsing validated |
| PostgreSQL audit logs — `MN-FS01` | Local Splunk file input monitors PostgreSQL log files | `postgresql` | SQL and authentication activity validated |
| IIS W3C access logs — `MN-FS01` | Local file monitoring and IIS add-on | `web` | `ms:iis:auto` HTTP events searchable |

**Ingestion distinction:** the Universal Forwarder is used for Windows and Zeek telemetry. pfSense system logs arrive directly at the Splunk UDP input on port `5514`, restricted to `10.10.10.1`. Suricata EVE JSON follows the separate syslog-ng → HEC path. PostgreSQL, File Server auditing, and IIS are collected locally by Splunk Enterprise on `MN-FS01`; they are not documented as syslog inputs.

Splunk Enterprise runs on `MN-FS01`. The configured service ports are Splunk Web TCP `8000`, the Universal Forwarder receiver TCP `9997`, HTTP Event Collector (HEC) TCP `8088`, and the Splunk management API TCP `8089`.

## Implemented capabilities

- Active Directory domain, DNS, Group Policy, and Windows endpoint telemetry.
- Windows Security, PowerShell, and Sysmon event collection.
- File Server SMB/NTFS permissions and auditing.
- pfSense system-log ingestion through a source-restricted UDP input on port `5514`.
- Suricata EVE JSON ingestion through syslog-ng and Splunk HEC.
- Dedicated Zeek network sensor on Ubuntu Server 24.04, with log collection through Splunk Universal Forwarder.
- PostgreSQL connection, SQL statement, privilege, and authentication logging.
- IIS W3C access-log ingestion with extracted HTTP fields.
- Centralized search and SOC monitoring through Splunk Dashboard Studio.

## Evidence, architecture, and reports

- [Evidence screenshots and validation notes](./Evidence/)
- [Architecture documentation and editable SVG diagram](./Architecture/)
- [Enterprise Infrastructure, AD & GPO Report](./Reports/MedNova-Ch02-Enterprise-Infrastructure-AD-GPO-Report.html)
- [SOC Operations Dashboard Snapshot](./Reports/MedNova-Ch02-SOC-Operations-Dashboard-Snapshot.html)
- [Reports directory documentation](./Reports/)

## Known limitations and validation boundaries

- The pfSense evidence validates system-log ingestion; it does not demonstrate parsed firewall filter `PASS` / `BLOCK` records.
- Suricata EVE evidence demonstrates event and alert ingestion. Separate evidence of IPS prevention behavior is not included in the currently published Chapter 02 evidence set.
- VMware `VMnet2` does not automatically mirror every east-west unicast flow to `MN-ZEEK01`. Zeek observes traffic delivered to its sensor interface; full east-west visibility is not claimed.
- A Finance write attempt was denied by effective NTFS permissions, but a corresponding Event ID 4656 denial was not observed during that test interval.
- Splunk is deployed as a single lab instance, not a clustered or high-availability architecture.

## Repository scope

The published chapter contains architecture documentation, validation screenshots, and generated HTML reports. It does not currently include all deployed Splunk, Universal Forwarder, Zeek, syslog-ng, or Suricata configuration files. The collection paths above are consistent with the indexed source metadata and current implementation documentation, but the repository is not yet a complete deployment bundle.

## Next chapter

**Chapter 03 — Hybrid Cloud Security Ecosystem:** extend the on-premises identity and telemetry foundation into a hybrid cloud/on-premises environment.

# Chapter 02 — On-Premises Enterprise Operations

**Status:** Completed  
**Primary objective:** centralized Splunk ingestion from all configured on-premises telemetry sources.  
**Environment:** VMware Workstation · Windows Server 2025 · Windows 11 Enterprise · Ubuntu Server 24.04 · pfSense CE  
**Domain:** `mednova.test`

## Architecture

![MedNova Chapter 02 ingestion architecture](./Architecture/MedNova-On-Premises-Architecture.svg)

| System | Role | Address |
|---|---|---|
| MN-DC01 | Active Directory, DNS, Windows telemetry | 10.10.10.10 |
| MN-FS01 | File Server, Splunk Enterprise, PostgreSQL, IIS | 10.10.10.20 |
| MN-FW01 | pfSense gateway, DHCP, Suricata IDS | 10.10.10.1 |
| MN-ZEEK01 | Zeek network sensor | 10.10.10.30 |
| MN-CLIENT01 | Windows 11 domain endpoint | 10.10.10.100 (observed DHCP lease) |

VMware VMnet2 uses `10.10.10.0/24`. pfSense provides gateway/DHCP services; MN-DC01 provides internal DNS.

## Ingestion Coverage

| Telemetry source | Collection path | Index | Validation |
|---|---|---|---|
| Windows Security, PowerShell, Defender — DC01/CLIENT01 | Universal Forwarder | `windows` | Events searchable |
| Sysmon — DC01/CLIENT01 | Universal Forwarder | `sysmon` | Process, network, file, registry events |
| File Server auditing — FS01 | Local Splunk input | `windows` | 4660, 4663, 5140, 5145 observed |
| pfSense system logs | syslog-ng → HEC | `pfsense` | `pfsense:syslog` events searchable |
| Suricata EVE JSON | syslog-ng → HEC | `suricata` | `suricata:json` event types searchable |
| Zeek protocol logs | Universal Forwarder | `zeek` | `zeek:tsv` parsing validated |
| PostgreSQL audit logs | Local Splunk file input | `postgresql` | SQL and authentication activity validated |
| IIS W3C access logs | Local file monitor + IIS add-on | `web` | `ms:iis:auto` HTTP events searchable |

Splunk Enterprise runs on MN-FS01: Web TCP 8000, Universal Forwarder receiver TCP 9997, and HTTP Event Collector (HEC) TCP 8088.

## Implemented Capabilities

- Domain and endpoint telemetry through Group Policy, Windows Event Logs, PowerShell logging, Defender, and Sysmon.
- File Server SMB/NTFS permissions and auditing.
- pfSense system-log collection and Suricata EVE JSON ingestion.
- Zeek connection and protocol metadata collection.
- PostgreSQL connection, SQL statement, privilege, and authentication logging.
- IIS W3C access-log ingestion with extracted HTTP fields.

## Evidence and Report

- [Evidence screenshots and validation notes](./Evidence/)
- [GPO & Windows Telemetry Report](./Reports/MedNova-GPO-Windows-Telemetry-Report.html)
- [Splunk ingestion report](./Reports/MedNova-Splunk-Ingestion-Report.html)
- [Architecture diagram](./Architecture/)

## Known Limitations

- The pfSense evidence currently validates system-log ingestion; it does not demonstrate parsed firewall filter PASS/BLOCK records.
- VMware VMnet2 does not automatically mirror every east-west unicast flow to Zeek. The sensor only observes traffic delivered to it.
- A Finance write attempt was denied by effective NTFS permissions, but a corresponding Event ID 4656 denial was not observed in the tested interval.
- Splunk is deployed as a single lab instance, not a clustered or high-availability architecture.

## Next Chapter

**Chapter 03 — Hybrid Cloud Security Ecosystem:** extend the on-premises identity and telemetry foundation with Microsoft Entra ID, Defender for Identity, Defender XDR, and endpoint/identity security controls.

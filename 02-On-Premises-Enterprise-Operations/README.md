# Chapter 02 — On-Premises Enterprise Operations

**Technical implementation:** Complete  
**Primary objective:** centralized Splunk ingestion from the configured on-premises telemetry sources.  
**Environment:** VMware Workstation · Windows Server 2025 · Windows 11 Enterprise · Ubuntu Server 24.04 · pfSense CE 2.9.2  
**Active Directory domain:** `mednova.test`

## Architecture

![MedNova On-Premises SOC Architecture](./Architecture/MedNova%20On-Premises%20SOC%20Architecture.png)

The [Architecture documentation](./Architecture/) provides the VM inventory, network baseline, telemetry mapping, collection paths, and design boundaries. The PNG above is the single architecture diagram for this chapter.

| System | Role | Address |
|---|---|---|
| `MN-DC01` | Active Directory Domain Services, DNS, Group Policy | `10.10.10.10` |
| `MN-FS01` | Splunk Enterprise 10.6.2.5, File Server, PostgreSQL, IIS | `10.10.10.20` |
| `MN-FW01` | pfSense gateway, DHCP, Suricata IDS, syslog-ng | `10.10.10.1` |
| `MN-ZEEK01` | Zeek network sensor, Splunk Universal Forwarder | `10.10.10.30` |
| `MN-CLIENT01` | Windows 11 domain workstation | `10.10.10.100` (observed DHCP lease) |

VMware `VMnet2` uses `10.10.10.0/24`. pfSense provides the lab gateway and DHCP services; `MN-DC01` provides internal DNS. The configured DHCP pool is `10.10.10.100–10.10.10.199`.

## Ingestion coverage

The implementation collects **eight telemetry categories across seven Splunk indexes**. File Server Auditing shares the `windows` index.

| Telemetry category | Collection path | Index | Validation |
|---|---|---|---|
| Windows Security and PowerShell — `MN-DC01` / `MN-CLIENT01` | Universal Forwarder | `windows` | Events searchable |
| Sysmon — Windows endpoints | Universal Forwarder | `sysmon` | Process, network, file, and registry events |
| File Server auditing — `MN-FS01` | Local Splunk input | `windows` | Events 4660, 4663, 5140, and 5145 observed |
| pfSense system logs | syslog-ng → HEC | `pfsense` | `pfsense:syslog` events searchable |
| Suricata EVE JSON | syslog-ng → HEC | `suricata` | `suricata:json` event types searchable |
| Zeek protocol logs | Universal Forwarder | `zeek` | `zeek:tsv` parsing validated |
| PostgreSQL audit logs | Local Splunk file input | `postgresql` | SQL and authentication activity validated |
| IIS W3C access logs | Local file monitoring and IIS add-on | `web` | `ms:iis:auto` HTTP events searchable |

Splunk Enterprise runs on `MN-FS01`. The configured service ports are Splunk Web TCP `8000`, the Universal Forwarder receiver TCP `9997`, and HTTP Event Collector (HEC) TCP `8088`.

## Implemented capabilities

- Active Directory domain, DNS, Group Policy, and Windows endpoint telemetry.
- Windows Security, PowerShell, and Sysmon event collection.
- File Server SMB/NTFS permissions and auditing.
- pfSense system-log collection and Suricata EVE JSON ingestion through syslog-ng and HEC.
- Zeek connection and protocol metadata collection.
- PostgreSQL connection, SQL statement, privilege, and authentication logging.
- IIS W3C access-log ingestion with extracted HTTP fields.
- Centralized search and SOC monitoring through Splunk Dashboard Studio.

## Evidence, architecture, and reports

- [Evidence screenshots and validation notes](./Evidence/)
- [Architecture documentation and original diagram](./Architecture/)
- [Enterprise Infrastructure, AD & GPO Report](./Reports/MedNova-Ch02-Enterprise-Infrastructure-AD-GPO-Report.html)
- [SOC Operations Dashboard Snapshot](./Reports/MedNova-Ch02-SOC-Operations-Dashboard-Snapshot.html)
- [Reports directory documentation](./Reports/)

## Known limitations

- The pfSense evidence validates system-log ingestion; it does not demonstrate parsed firewall filter `PASS` / `BLOCK` records.
- VMware `VMnet2` does not automatically mirror every east-west unicast flow to Zeek. The sensor only observes traffic delivered to it.
- A Finance write attempt was denied by effective NTFS permissions, but a corresponding Event ID 4656 denial was not observed in the tested interval.
- Splunk is deployed as a single lab instance, not a clustered or high-availability architecture.

## Next chapter

**Chapter 03 — Hybrid Cloud Security Ecosystem:** extend the on-premises identity and telemetry foundation with Microsoft Entra ID, Defender for Identity, Defender XDR, and endpoint/identity security controls.

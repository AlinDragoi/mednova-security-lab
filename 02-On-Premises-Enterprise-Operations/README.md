# Chapter 02 — On-Premises Enterprise Operations

**Status:** Completed  
**Primary objective:** Enterprise-wide Splunk ingestion from all configured on-premises telemetry sources.  
**Environment:** VMware Workstation · Windows Server 2025 · Windows 11 Enterprise · Ubuntu Server 24.04 · pfSense CE  
**Domain:** `mednova.test`

## Main Objective — Splunk Ingestion

The central goal of Chapter 02 was to build a realistic, centralized security telemetry pipeline in Splunk Enterprise. The environment collects and makes searchable security events from identity infrastructure, Windows endpoints and servers, firewall/network sensors, and the database platform.

This is an enterprise-style multi-source ingestion implementation at lab scale. It does not claim a clustered or high-availability Splunk deployment.

## Lab Architecture

![MedNova Chapter 02 Splunk ingestion architecture](./Architecture/MedNova-On-Premises-Architecture.svg)

| System | Role | Address |
|---|---|---:|
| MN-DC01 | Active Directory Domain Services, DNS, Windows telemetry | 10.10.10.10 |
| MN-FS01 | File Server, Splunk Enterprise, PostgreSQL | 10.10.10.20 |
| MN-FW01 | pfSense gateway, DHCP, Suricata IDS | 10.10.10.1 |
| MN-ZEEK01 | Zeek Network Security Monitoring sensor | 10.10.10.30 |
| MN-CLIENT01 | Domain-joined Windows 11 endpoint | 10.10.10.100 (DHCP lease observed) |

The lab network uses VMware Workstation VMnet2 (10.10.10.0/24). pfSense provides DHCP and MN-DC01 provides internal DNS.

## Ingestion Sources and Paths

| Source | Collection method | Splunk index | Validation |
|---|---|---|---|
| MN-DC01 Windows Security, PowerShell, Defender | Universal Forwarder | `windows` | Security, PowerShell and Defender events observed |
| MN-DC01 Sysmon | Universal Forwarder | `sysmon` | Sysmon event IDs 1, 3, 5, 12, 17 and 22 observed |
| MN-CLIENT01 Windows Security, PowerShell, Defender | Universal Forwarder | `windows` | Events 4103, 4104, 4688 and Defender events observed |
| MN-CLIENT01 Sysmon | Universal Forwarder | `sysmon` | Sysmon events ingested |
| MN-FS01 File Server Security auditing | Local Splunk Enterprise input | `windows` | Events 5140, 5145, 4663 and 4660 observed |
| pfSense system logs | syslog-ng / HEC integration | `pfsense` | Firewall/system events observed |
| Suricata EVE JSON | syslog-ng → Splunk HEC | `suricata` | JSON events observed |
| Zeek protocol logs | Universal Forwarder | `zeek` | TSV parsing and protocol fields validated |
| PostgreSQL logs | Local Splunk input | `postgresql` | SQL activity and failed authentication observed |

### Splunk service endpoints on MN-FS01

- Splunk Web: TCP 8000
- Splunk receiving port for Universal Forwarders: TCP 9997
- HTTP Event Collector (HEC): TCP 8088

### Key sourcetypes

- Zeek: `zeek:tsv`
- Suricata: `suricata:json`
- PostgreSQL: `postgresql`
- Windows sources use their configured Windows Event Log sourcetypes and channels.

## Implemented Security Capabilities

### Windows and Active Directory
- Advanced audit policies configured through Group Policy.
- PowerShell Module Logging (4103) and Script Block Logging (4104).
- Process creation auditing (4688), including command-line capture.
- Windows Defender Operational telemetry.
- Sysmon on MN-CLIENT01 and MN-DC01.
- Active Directory object-change auditing validated with Event ID 5136.

### File Server
- Departmental SMB share hosted on MN-FS01.
- NTFS access controls and file-system/file-share auditing.
- Events 5140, 5145, 4663 and 4660 validated in Splunk.
- A standard-user write attempt against the Finance directory was denied.

### Network monitoring
- Suricata on pfSense with EVE JSON events forwarded to Splunk.
- Zeek 9.0.2 on MN-ZEEK01 with protocol logs forwarded to Splunk.
- Zeek TSV parsing validated for connection, DNS, SMB and other protocol metadata.
- MedNova Network Monitoring dashboard created in Splunk.

**Coverage limitation:** VMware Workstation VMnet2 does not automatically mirror every unicast flow between other VMs to the Zeek sensor. Full east-west visibility is not assumed without traffic mirroring or an equivalent capture design.

### PostgreSQL
- PostgreSQL 18 hosted on MN-FS01.
- Connection/disconnection, SQL statement, slow-statement and authentication-failure logging.
- Schema/table operations, role creation, grants/revocation and failed authentication observed in Splunk.

## Chapter Deliverables

- [Architecture](./Architecture/) — complete source-to-Splunk architecture and data-flow diagram.
- [Evidence](./Evidence/) — validation register and reproducible SPL searches for the configured sources.
- [Reports](./Reports/) — Splunk ingestion and source coverage reports.

## Known Technical Limitations

- VMware virtual networking does not provide automatic full east-west packet visibility to Zeek.
- File Server audit evidence confirms successful file operations and an effective NTFS denial; a denied NTFS write was not independently confirmed through a corresponding 4656 event in the tested interval.
- Source coverage reflects the configured and validated lab telemetry sources; it does not claim every possible enterprise log source or every attack technique.

## Next Chapter

**Chapter 03 — Hybrid Cloud Security Ecosystem**

The next phase extends this telemetry foundation into hybrid identity and cloud security, focusing on Microsoft Entra ID, Microsoft Defender for Identity, Microsoft Defender XDR, endpoint protection, and identity security controls.

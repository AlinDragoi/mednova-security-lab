# Chapter 02 — On-Premises Enterprise Operations

**Status:** Completed  
**Environment:** VMware Workstation · Windows Server 2025 · Windows 11 Enterprise · Ubuntu Server 24.04 · pfSense CE  
**Domain:** `mednova.test`

## Objective

Build and secure the on-premises infrastructure of the simulated MedNova enterprise, establish centralized security telemetry, and validate visibility across identity, endpoints, network, file services, and databases.

## Lab Architecture

![MedNova Chapter 02 on-premises architecture](./Architecture/MedNova-On-Premises-Architecture.svg)

| System | Role | Address |
|---|---|---:|
| MN-DC01 | Active Directory Domain Services and DNS | 10.10.10.10 |
| MN-FS01 | File Server, Splunk Enterprise, PostgreSQL | 10.10.10.20 |
| MN-FW01 | pfSense gateway, DHCP, Suricata IDS | 10.10.10.1 |
| MN-ZEEK01 | Zeek Network Security Monitoring sensor | 10.10.10.30 |
| MN-CLIENT01 | Domain-joined Windows 11 endpoint | DHCP |

The lab network uses VMware Workstation VMnet2 (10.10.10.0/24). pfSense provides DHCP and MN-DC01 provides internal DNS for the domain.

## Implemented Security Capabilities

### 1. Identity and Windows Security Monitoring
- Active Directory domain, organizational units, users, and security groups.
- Group Policy-based Advanced Audit Policy configuration.
- PowerShell Script Block Logging (4104) and Module Logging (4103).
- Process creation auditing (4688), including command-line capture.
- Windows Defender Operational telemetry.
- Sysmon deployed on MN-CLIENT01 and MN-DC01.
- Active Directory object-change auditing validated through Event ID 5136.

### 2. File Server Security
- Departmental SMB share hosted on MN-FS01.
- NTFS access controls separating departmental access.
- File-system and file-share auditing.
- File operations validated through Security events 5140, 5145, 4663, and 4660.
- A standard-user write attempt against the Finance directory was denied.

### 3. Network Security Monitoring
- pfSense CE provides routing and DHCP for the lab network.
- Suricata runs on pfSense and exports EVE JSON telemetry to Splunk.
- Zeek 9.0.2 runs on MN-ZEEK01 and forwards protocol logs to Splunk.
- Zeek TSV parsing validated for connection, DNS, SMB, and other protocol metadata.
- A MedNova Network Monitoring dashboard was created in Splunk.

**Coverage limitation:** VMware Workstation VMnet2 does not automatically mirror every unicast flow between other VMs to the Zeek sensor. Full east-west visibility is not assumed without traffic mirroring or an equivalent capture design.

### 4. SIEM and Centralized Telemetry
Splunk Enterprise on MN-FS01 centralizes data from:
- Windows Security and operational event channels.
- Sysmon.
- pfSense system logs.
- Suricata EVE JSON.
- Zeek protocol logs.
- PostgreSQL logs.

Indexes include `windows`, `sysmon`, `pfsense`, `suricata`, `zeek`, and `postgresql`.

### 5. Database Security Monitoring
- PostgreSQL 18 hosted on MN-FS01.
- Connection and disconnection logging.
- SQL statement and slow-statement logging.
- Role creation, privilege grants/revocation, schema/table operations, and failed authentication validated in Splunk.

## Chapter Deliverables

- [Architecture](./Architecture/) — network and infrastructure diagram.
- [Evidence](./Evidence/) — screenshots and validation evidence.
- [Reports](./Reports/) — technical implementation and validation reports.

## Known Technical Limitations

- VMware virtual networking does not provide automatic full east-west packet visibility to Zeek.
- File Server audit evidence confirms successful file operations and an effective NTFS denial; a denied NTFS write was not independently confirmed through a corresponding 4656 event in the tested interval.
- The lab demonstrates centralized telemetry and control validation; it does not claim that every possible attack path or network flow is covered.

## Next Chapter

**Chapter 03 — Hybrid Cloud Security Ecosystem**

The next phase extends the existing on-premises environment with Microsoft Entra ID, Microsoft Defender for Identity, Microsoft Defender XDR, hybrid identity controls, and cloud security integration.

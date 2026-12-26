# MedNova Systems — On-Premises Enterprise Operations Report

**Chapter:** 02  
**Environment:** VMware Workstation  
**Domain:** `mednova.test`  
**Status:** Completed

## 1. Executive Summary

Chapter 02 established the on-premises infrastructure and centralized security monitoring foundation for MedNova Systems. The environment combines Active Directory, Windows endpoints and servers, a perimeter firewall, network monitoring sensors, a file server, PostgreSQL, and Splunk Enterprise.

The focus was to generate useful security telemetry, forward it to a central SIEM, and validate that security-relevant activity could be observed during controlled tests.

## 2. Infrastructure Inventory

| Host | Operating system / platform | Primary role | Address |
|---|---|---|---|
| MN-DC01 | Windows Server 2025 | AD DS, DNS, domain controller | 10.10.10.10 |
| MN-FS01 | Windows Server 2025 | File Server, Splunk Enterprise, PostgreSQL | 10.10.10.20 |
| MN-FW01 | pfSense CE 2.9.2 | Gateway, DHCP, Suricata | 10.10.10.1 |
| MN-ZEEK01 | Ubuntu Server 24.04.5 | Zeek 9.0.2 network sensor | 10.10.10.30 |
| MN-CLIENT01 | Windows 11 Enterprise | Domain-joined workstation | DHCP |

The lab subnet is `10.10.10.0/24` on VMware Workstation VMnet2.

## 3. Centralized Security Monitoring

Splunk Enterprise is hosted on MN-FS01. Telemetry is organized in the following indexes:

| Index | Data source |
|---|---|
| `windows` | Windows Security, PowerShell, Defender, and related event channels |
| `sysmon` | Sysmon operational telemetry |
| `pfsense` | pfSense system logs |
| `suricata` | Suricata EVE JSON events |
| `zeek` | Zeek protocol logs |
| `postgresql` | PostgreSQL server logs |

## 4. Windows and Active Directory Telemetry

Group Policy was used to configure advanced auditing and PowerShell telemetry on applicable domain systems.

Validated sources include:
- Security events for logon, account management, Kerberos, process creation, and directory service changes.
- PowerShell Module Logging (Event ID 4103).
- PowerShell Script Block Logging (Event ID 4104).
- Process creation auditing (Event ID 4688).
- Sysmon Operational events.
- Windows Defender Operational events.

Active Directory directory-service change auditing was validated through Event ID 5136 during a controlled attribute modification.

## 5. File Server Controls and Auditing

MN-FS01 hosts the departmental data share at `C:\CompanyData\Departments`.

The lab uses NTFS permissions to separate departmental access and Windows auditing to record file-share and file-system activity.

Observed test evidence included:
- Event ID 5140 — network share access.
- Event ID 5145 — detailed file-share access check.
- Event ID 4663 — object access.
- Event ID 4660 — object deletion.

A standard domain user was denied a write attempt against the Finance directory. The test confirmed the effective access restriction. A corresponding denied NTFS handle-request event (4656) was not observed in the tested interval, and this is retained as a telemetry limitation rather than represented as validated evidence.

## 6. Network Security Monitoring

### pfSense and Suricata
MN-FW01 provides the lab gateway and DHCP service. Suricata runs on the LAN interface and forwards EVE JSON telemetry to Splunk.

### Zeek
MN-ZEEK01 runs Zeek 9.0.2 in standalone mode. The Zeek Universal Forwarder sends protocol logs to Splunk under the `zeek` index. TSV parsing was configured and validated.

Observed Zeek protocol logs include connection, DNS, SMB, HTTP, TLS, LDAP, and Kerberos metadata.

A Splunk dashboard named **MedNova Network Monitoring** was created.

**Network visibility limitation:** VMware Workstation VMnet2 does not automatically deliver every unicast flow between other VMs to the Zeek sensor. Full east-west visibility requires traffic mirroring or an equivalent capture architecture.

## 7. PostgreSQL Security Auditing

PostgreSQL 18 is hosted on MN-FS01. Logging covers connection and disconnection activity, SQL statements, slow statements, and authentication failures.

Controlled validation included:
- Schema and table creation.
- Insert, select, update, and delete operations.
- Role creation and removal.
- Privilege grants and revocation.
- Failed authentication attempts.

The resulting PostgreSQL events were observed in Splunk under the `postgresql` index.

## 8. Operational Outcomes

Chapter 02 delivered:
- A functioning on-premises enterprise domain and server environment.
- Centralized Windows and infrastructure telemetry in Splunk.
- Endpoint telemetry through Sysmon, PowerShell logging, and Defender logs.
- Network security telemetry through Suricata and Zeek.
- File Server access controls and auditing.
- PostgreSQL activity and authentication auditing.
- A network monitoring dashboard and validated event ingestion paths.

## 9. Known Limitations

1. Zeek does not receive a guaranteed copy of every east-west unicast flow in the current VMware network topology.
2. The tested denied Finance write operation was blocked, but the expected 4656 denial event was not observed during the test.
3. The lab demonstrates the documented data sources and tests; it does not claim complete coverage of all attack techniques or traffic.

## 10. Next Phase

Chapter 03 will extend the existing on-premises environment into a hybrid cloud security ecosystem, focusing on Microsoft Entra ID, Microsoft Defender for Identity, Microsoft Defender XDR, endpoint protection, and identity security controls.

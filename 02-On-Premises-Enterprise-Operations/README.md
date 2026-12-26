# Chapter 02 — On-Premises Enterprise Operations

**Status:** Completed (laboratory milestone)  
**Environment:** VMware Workstation · Windows Server 2025 · Windows 11 Enterprise · Ubuntu Server 24.04 · pfSense CE  
**Domain:** `mednova.test`

## Objective

Build the on-premises foundation for a simulated enterprise and centralize security telemetry for monitoring, investigation, and incident response.

## Infrastructure

| System | Role | Address |
|---|---|---:|
| MN-DC01 | Active Directory Domain Services, DNS, domain controller | 10.10.10.10 |
| MN-FS01 | File Server, Splunk Enterprise, PostgreSQL | 10.10.10.20 |
| MN-FW01 | pfSense gateway, DHCP, Suricata | 10.10.10.1 |
| MN-ZEEK01 | Zeek Network Security Monitoring sensor | 10.10.10.30 |
| MN-CLIENT01 | Domain-joined Windows 11 endpoint | DHCP |

The lab network is hosted on VMware Workstation VMnet2 (10.10.10.0/24). pfSense provides DHCP for the lab network and the domain controller provides internal DNS.

## Security Monitoring Stack

- **Splunk Enterprise:** central log collection, search, correlation, and dashboards.
- **Windows Event Logging:** Security, PowerShell Operational, Windows Defender Operational, and domain-controller security events.
- **Sysmon:** endpoint and domain-controller process, network, DNS, registry, and selected file telemetry.
- **Suricata:** IDS alert and EVE JSON telemetry from pfSense.
- **Zeek:** network protocol metadata including connection, DNS, HTTP, TLS, SMB, LDAP, and Kerberos activity.
- **PostgreSQL:** connection, disconnection, authentication-failure, and SQL statement logging.

Splunk indexes used in the lab include `windows`, `sysmon`, `suricata`, `pfsense`, `postgresql`, and `zeek`.

## Implemented Controls and Validation

### Windows, Active Directory, and endpoint telemetry
- Domain structure, OUs, users, and security groups established in Chapter 01.
- Group Policy used to configure advanced audit policy and PowerShell logging.
- Security events collected from MN-CLIENT01, MN-DC01, and MN-FS01.
- PowerShell Script Block Logging (4104), Module Logging (4103), and process creation auditing (4688) enabled where configured.
- Sysmon telemetry collected centrally.
- Active Directory object-change auditing validated with Event ID 5136.
- Windows Defender Operational telemetry collected from endpoint and domain controller.

### File Server
- File share and NTFS access controls configured for departmental data.
- File-system and file-share auditing enabled.
- File operations validated through Security events including 5140, 5145, 4663, and 4660.
- A test confirmed that a standard user was denied a write operation to the Finance folder.
- Share-layer auditing showed an allowed share-level access check in one test; this did not override the effective NTFS denial.

### Network monitoring
- Suricata configured on pfSense and EVE JSON telemetry forwarded to Splunk.
- Zeek 9.0.2 deployed on MN-ZEEK01 with logs forwarded to Splunk.
- Zeek TSV parsing validated and a MedNova Network Monitoring dashboard created.
- SMB metadata visibility validated against a domain file-share session.

**Coverage note:** VMware Workstation VMnet2 does not automatically mirror every unicast flow between other VMs to the Zeek sensor. Full east-west visibility requires an appropriate traffic-mirroring or network-tap design; do not interpret sensor ingestion as proof that every network flow is visible.

### PostgreSQL
- PostgreSQL 18 configured to log connections, disconnections, statements, and slow statements.
- Role creation, grants, revocation, schema/table operations, and failed authentication were validated in Splunk.
- Database backup and restore were tested successfully.

## Backup and Recovery Status

- **PostgreSQL:** database dumps and global-role export created; restore into a temporary database validated, including row-count checks.
- **File Server:** Robocopy completed with 7 directories and 2 files copied, 0 failures. The command used `/COPYALL` and `/DCOPY:DAT` to preserve NTFS security metadata. A separate restore test has not been completed.
- **Active Directory:** Windows Server Backup feature is installed. A System State backup attempt to a separate 5 GB volume failed. Event data reported approximately 19.5 GB of System State data; no successful System State backup was produced.
- **pfSense and Zeek:** configuration backup/export and retention should be maintained as separate operational items where applicable.

The chapter is marked complete as a **lab build milestone**, not as a claim that every disaster-recovery path has been tested. Active Directory System State recovery remains an acknowledged gap.

## Known Limitations

1. Active Directory System State backup has not been validated.
2. File Server backup copy completed, but a full restore test remains outstanding.
3. Zeek visibility is constrained by VMware virtual-network traffic delivery; complete east-west visibility is not assumed.
4. A tested backup and recovery process for every VM and service is not claimed.

## Next Chapter

**Chapter 03 — Hybrid Cloud Security Ecosystem**

Planned focus:
- Hybrid identity integration between on-premises Active Directory and Microsoft Entra ID.
- Microsoft Defender for Identity (MDI).
- Microsoft Defender XDR and Defender for Endpoint integration.
- Identity security controls, including Conditional Access, MFA, and privileged access management.
- Hybrid security monitoring and policy design.

Docker, analysis VMs, and malware sandboxing will be introduced only when justified by the later architecture. Malware detonation is not part of this chapter.

## Evidence and Documentation

Add sanitized screenshots, exported configuration summaries, architecture diagrams, and investigation evidence under this chapter's `Evidence/`, `Architecture/`, and `Reports/` folders as they are prepared. Never commit passwords, tokens, private keys, live personal data, or sensitive tenant identifiers.

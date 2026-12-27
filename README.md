# MedNova Systems — Enterprise Cybersecurity Lab

A hands-on enterprise cybersecurity environment built incrementally and validated through implementation, telemetry, and controlled testing.

## Project Progress

| Chapter | Focus | Status |
|---|---|---|
| 01 | Identity & Endpoint Security | Completed |
| 02 | On-Premises Enterprise Operations | Completed |
| 03 | Hybrid Cloud Security Ecosystem | In Progress |

The project roadmap remains open and will evolve as implementation priorities are refined.

## Implemented Environment

### Chapter 01 — Identity & Endpoint Security
- Windows Server 2025 Active Directory Domain Services and DNS.
- Domain structure, users, security groups, Group Policy, and a domain-joined Windows 11 endpoint.
- [Chapter 01 documentation](./01-AD-Endpoint-Security/)

### Chapter 02 — On-Premises Enterprise Operations
- Five-VM on-premises environment using VMware Workstation and VMware VMnet2.
- Splunk Enterprise centralized ingestion from Windows, Sysmon, File Server auditing, pfSense, Suricata, Zeek, PostgreSQL, and IIS.
- pfSense CE gateway, Suricata IDS/IPS, dedicated Ubuntu-based Zeek sensor, and PostgreSQL auditing.
- [Chapter 02 documentation](./02-On-Premises-Enterprise-Operations/)

## Current Technology Scope

- **Identity:** Active Directory Domain Services, DNS, Group Policy; hybrid identity and Microsoft Entra security are part of Chapter 03.
- **SIEM:** Splunk Enterprise.
- **Endpoint telemetry:** Windows Event Logs, Sysmon, Microsoft Defender.
- **Network security:** pfSense, Suricata, Zeek.
- **Data and web services:** PostgreSQL, Microsoft IIS.
- **Hybrid security work in progress:** Microsoft Entra ID, Defender for Identity, and Defender XDR.

## Methodology

Each capability is configured, tested, and documented. Published evidence distinguishes implemented behavior from known design boundaries and validation gaps.

## Safety and Data Handling

This is a controlled lab. Do not commit production credentials, tokens, private keys, or sensitive tenant data. Security testing and any malware analysis must remain within isolated, controlled environments.

**Status:** Active development.

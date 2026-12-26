# MedNova Systems — Enterprise Cybersecurity Lab

A hands-on enterprise cybersecurity environment built incrementally and validated through implementation, telemetry, and controlled testing.

## Project Progress

| Chapter | Focus | Status |
|---|---|---|
| 01 | Identity & Endpoint Security | Completed |
| 02 | On-Premises Enterprise Operations | Completed |
| 03 | Hybrid Cloud Security Ecosystem | Planned |
| 04 | Advanced Automation & AI Security | Planned |
| 05 | Enterprise Technology Integration | Planned |
| 06 | Enterprise Adversarial Testing & Resilience | Planned |

## Implemented Environment

### Chapter 01 — Identity & Endpoint Security
- Windows Server 2025 Active Directory Domain Services and DNS.
- Domain structure, users, security groups, Group Policy, and a domain-joined Windows 11 endpoint.
- [Chapter 01 documentation](./01-AD-Endpoint-Security/)

### Chapter 02 — On-Premises Enterprise Operations
- Windows Server 2025 domain controller and file server; Windows 11 domain endpoint.
- Splunk Enterprise centralized ingestion from Windows, Sysmon, file auditing, pfSense, Suricata, Zeek, PostgreSQL, and IIS.
- pfSense CE gateway, Suricata IDS, Zeek network monitoring, and PostgreSQL auditing.
- [Chapter 02 documentation](./02-On-Premises-Enterprise-Operations/)

## Technology Areas

- Identity: Active Directory, Group Policy; Microsoft Entra ID planned.
- SIEM: Splunk Enterprise.
- Endpoint telemetry: Windows Event Logs, Sysmon, Microsoft Defender.
- Network security: pfSense, Suricata, Zeek.
- Data and web services: PostgreSQL, Microsoft IIS.
- Automation: Logic Apps, Microsoft Graph API, SOAR, and AI-assisted workflows (planned).

## Methodology

Each major capability is configured, tested, and documented. Future chapters extend the lab into hybrid identity, security automation, and controlled adversary emulation.

## Safety and Data Handling

This is a controlled lab. Do not commit production credentials, tokens, private keys, or sensitive tenant data. Malware detonation is reserved for a later chapter and must use an isolated environment.

**Status:** Active development.

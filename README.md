# MedNova Systems — Enterprise Cybersecurity Lab

A hands-on enterprise cybersecurity project focused on designing, deploying, securing, monitoring, and testing a simulated corporate IT environment.

MedNova Systems represents a fictional healthcare-technology company. The lab is built incrementally, with each chapter adding practical enterprise capabilities and validating them through configuration, telemetry, tests, and technical documentation.

## Project Progress

| Chapter | Focus | Status |
|---|---|---|
| 01 | Identity & Endpoint Security | Completed |
| 02 | On-Premises Enterprise Operations | Completed as a lab build milestone |
| 03 | Hybrid Cloud Security Ecosystem | Planned |
| 04 | Advanced Automation & AI Security | Planned |
| 05 | Enterprise Technology Integration | Planned |
| 06 | Enterprise Adversarial Testing & Resilience | Planned |

## Implemented Environment

### Chapter 01 — Identity & Endpoint Security
- Windows Server 2025 Active Directory Domain Services and DNS.
- Domain structure, organizational units, users, and security groups.
- Windows 11 Enterprise domain-joined workstation.
- Group Policy management and Windows Defender Firewall baseline.

[Chapter 01 documentation](./01-AD-Endpoint-Security/)

### Chapter 02 — On-Premises Enterprise Operations
- Windows Server 2025 domain controller, file server, and Windows endpoint telemetry.
- Splunk Enterprise for centralized security logging and investigation.
- Sysmon and Windows Event Log collection.
- pfSense CE with Suricata IDS telemetry.
- Zeek Network Security Monitoring.
- PostgreSQL security auditing and monitoring.
- File Server access auditing and backup/recovery exercises.

[Chapter 02 documentation](./02-On-Premises-Enterprise-Operations/)

## Technology Areas

- Identity and access management: Active Directory, Group Policy, Microsoft Entra ID (planned).
- SIEM and monitoring: Splunk Enterprise.
- Endpoint telemetry: Windows Event Logging, Sysmon, Microsoft Defender.
- Network security monitoring: pfSense, Suricata, Zeek.
- Database security: PostgreSQL auditing.
- Automation and orchestration: Logic Apps, Microsoft Graph API, SOAR, and AI-assisted workflows (planned).

## Project Methodology

The goal is practical security engineering rather than a collection of unconnected product installations. Each major control is configured, tested, and documented. Future chapters will use controlled adversary emulation to evaluate prevention, detection, investigation, containment, eradication, and recovery.

## Important Lab Limitations

- Chapter 02 is complete as an implementation milestone, but not every disaster-recovery path has been validated.
- PostgreSQL backup and restore were validated.
- File Server backup copy completed without errors; a separate restore test remains outstanding.
- Active Directory System State backup did not succeed and is documented as an outstanding recovery gap.
- Zeek sensor visibility depends on which traffic VMware delivers to its monitoring interface; full east-west visibility is not assumed.

## Safety and Data Handling

This is a controlled lab. No production credentials, tokens, private keys, or sensitive personal or tenant data should be committed. Malware detonation is reserved for a later chapter and must use an isolated environment.

**Status:** Active development.


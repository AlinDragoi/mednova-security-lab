# MedNova Systems — Enterprise Cybersecurity Lab

MedNova is a hands-on lab for building and validating a small enterprise security environment. The work is organized into chapters so the infrastructure, telemetry and security controls can be followed from setup through testing.

## Project progress

| Chapter | Focus | Status |
|---|---|---|
| 01 | Identity & Endpoint Security | Complete |
| 02 | On-Premises Enterprise Operations | Complete |
| 03 | Hybrid Cloud Security Ecosystem | In progress — not published in this repository yet |

## What's in the lab

**Chapter 01 — Identity & Endpoint Security**  
Windows Server 2025 provides Active Directory Domain Services and DNS. The chapter covers the domain structure, Group Policy, a domain-joined Windows 11 workstation and its endpoint firewall policy. [View Chapter 01](./01-AD-Endpoint-Security/).

**Chapter 02 — On-Premises Enterprise Operations**  
A five-VM environment built in VMware Workstation brings together Windows endpoints, pfSense, Suricata, Zeek, PostgreSQL, IIS and Splunk Enterprise. Security and operational events from these systems are centralized for search and SOC monitoring. [View Chapter 02](./02-On-Premises-Enterprise-Operations/).

## Technology in use

- **Identity and endpoints:** Active Directory, DNS, Group Policy, Windows Event Logs, Sysmon and Microsoft Defender.
- **Network monitoring:** pfSense, Suricata and Zeek.
- **SIEM:** Splunk Enterprise.
- **Applications and data:** PostgreSQL and Microsoft IIS.
- **Hybrid work (Chapter 03, in progress):** Microsoft Entra ID, Defender for Identity and Defender XDR.

## How the lab is documented

Each chapter includes an architecture overview, evidence from the running environment and reports where they add useful context. The documentation distinguishes completed tests from areas that have not yet been validated.

## Lab safety

This is a controlled environment. Production credentials, tokens, private keys and sensitive tenant data do not belong in the repository. Security testing and malware analysis must remain inside isolated lab systems.

**Project status:** active development.

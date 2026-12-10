# MedNova Systems — Enterprise Cybersecurity Lab

A hands-on enterprise cybersecurity project focused on designing, deploying, and securing a simulated corporate IT environment.

The project explores enterprise infrastructure, identity management, endpoint security, cloud security, security monitoring, threat detection, incident response, and security automation.

## Project Overview

MedNova Systems simulates the IT infrastructure of a fictional company in the healthcare technology sector.

The objective is to build a realistic enterprise environment and implement security controls through practical configuration, testing, and documentation.

## Implemented Components

### 01. Active Directory & Endpoint Security

- Windows Server 2025 configured as an Active Directory Domain Controller.
- Active Directory Domain Services (AD DS) and DNS.
- Organizational Units (OUs) and security groups.
- Separate standard user and administrative accounts.
- Windows 11 Enterprise joined to the domain.
- Centralized Group Policy management.
- Windows Defender Firewall baseline.
- Inbound traffic blocked by default; outbound traffic allowed by default.
- Firewall logging for dropped packets.
- Practical validation of blocked ICMP traffic.

### Lab Architecture

- Virtualization: VMware Workstation
- Network: VMware NAT (VMnet8)
- Domain Controller: MN-DC01
- Workstation: MN-CLIENT01
- Domain: mednova.test

### Planned Areas of Development

- Hybrid Identity and Cloud Security
- Privileged Identity and Access Management
- Security Information and Event Management (SIEM)
- Threat Detection and Hunting
- Digital Forensics and Incident Response
- Security Automation and Orchestration (SOAR)
- Vulnerability Management
- Governance and Compliance

## Project Philosophy

The focus is on practical implementation rather than theoretical configuration alone.

Each component is validated through hands-on testing, technical evidence, and documentation.

**Status:** Active development.

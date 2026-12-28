# Chapter 02 — On-Premises Enterprise Operations

**Status:** Complete  
**Environment:** VMware Workstation · five virtual machines · `10.10.10.0/24`  
**Domain:** `mednova.test`  
**SIEM:** Splunk Enterprise on `MN-FS01`

Chapter 02 extends the Active Directory environment into a small on-premises enterprise network. Windows, network, database and web telemetry is collected in Splunk so activity from different parts of the lab can be searched and reviewed in one place.

## The environment

| System | Role | Address |
|---|---|---|
| `MN-DC01` | Windows Server 2025 · AD DS, DNS and Group Policy | `10.10.10.10` |
| `MN-FS01` | Windows Server 2025 · Splunk Enterprise, File Server, PostgreSQL and IIS | `10.10.10.20` |
| `MN-FW01` | pfSense CE · gateway, DHCP, firewall and Suricata | `10.10.10.1` |
| `MN-ZEEK01` | Ubuntu Server 24.04 · Zeek sensor and Splunk Universal Forwarder | `10.10.10.30` |
| `MN-CLIENT01` | Windows 11 Enterprise · domain workstation | `10.10.10.100` (observed DHCP lease) |

Zeek runs only on `MN-ZEEK01`. pfSense provides the gateway and DHCP service; `MN-DC01` provides internal DNS.

## Centralized telemetry

Splunk brings together **eight telemetry categories across seven indexes**:

- Windows Security, PowerShell, Defender and Sysmon events.
- File Server and SMB auditing.
- pfSense system and firewall filter logs.
- Suricata EVE JSON events and alerts.
- Zeek protocol logs.
- PostgreSQL audit and activity logs.
- IIS access logs.

The collection paths are not all the same: Windows and Zeek use the Universal Forwarder, pfSense system messages use UDP syslog, Suricata EVE JSON is sent through syslog-ng and HEC, and the services hosted on `MN-FS01` are monitored locally. The [architecture notes](./Architecture/) show the full mapping.

## Suricata test

The published controlled blocking demonstration is a **Legacy Mode** test. The evidence shows the custom DROP rule, the matching Suricata alert, the host listed as blocked and a failed TCP/80 connectivity check. The alert and host-block entry share the same SID and timestamp. The 404 response visible in the connectivity-test capture indicates that an HTTP request reached the nginx server; in Legacy Mode, the triggering request can reach the server before Suricata blocks subsequent traffic from that source host.

This documents the specific test performed in the lab; it is not a claim that every traffic type or every network path is covered by IPS.

## What the chapter demonstrates

- Centralized collection from Windows, network and application sources.
- Searchable telemetry across seven Splunk indexes.
- Network activity visibility through Suricata and a dedicated Zeek sensor.
- A 13-panel SOC Operations dashboard for reviewing security and infrastructure activity.

Splunk is deployed as a single lab instance. Zeek analyzes the packets delivered to its sensor interface; `VMnet2` is not configured to mirror every east-west unicast flow.

## Project material

- [Architecture and collection paths](./Architecture/)
- [Evidence and test results](./Evidence/)
- [Infrastructure report and SOC dashboard snapshot](./Reports/)

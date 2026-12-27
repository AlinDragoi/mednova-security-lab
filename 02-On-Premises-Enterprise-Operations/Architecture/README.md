# Chapter 02 — Architecture

**On-Premises Enterprise Operations · Enterprise telemetry ingestion with Splunk Enterprise**

This directory documents the five-VM MedNova on-premises environment and the collection paths that deliver security and operational telemetry to Splunk Enterprise on `MN-FS01`.

## Architecture diagram

![MedNova On-Premises SOC Architecture](./MedNova%20On-Premises%20SOC%20Architecture.svg)

The SVG is the single source-of-truth architecture diagram for Chapter 02. It is editable and reflects the documented VM roles and ingestion paths. Zeek is shown only on the dedicated `MN-ZEEK01` Ubuntu VM; it is not installed on pfSense.

## Virtual machine inventory

| System | Platform | Role | Address |
|---|---|---|---|
| `MN-DC01` | Windows Server 2025 | Active Directory Domain Services, DNS, Group Policy | `10.10.10.10` |
| `MN-FS01` | Windows Server 2025 | Splunk Enterprise 10.6.2.5, File Server auditing, PostgreSQL 18, IIS | `10.10.10.20` |
| `MN-CLIENT01` | Windows 11 Enterprise | Domain-joined workstation and endpoint telemetry | `10.10.10.100` (observed DHCP lease) |
| `MN-FW01` | pfSense CE 2.9.2 | Lab gateway, DHCP, firewall/system logging, Suricata, syslog-ng | `10.10.10.1` |
| `MN-ZEEK01` | Ubuntu Server 24.04 | Zeek 9.0.2 standalone sensor on `ens33`, Splunk Universal Forwarder, ZeekControl recovery | `10.10.10.30` |

## Network and identity baseline

- **Hypervisor:** VMware Workstation.
- **Lab network:** `VMnet2`, subnet `10.10.10.0/24`.
- **Active Directory domain:** `mednova.test`.
- **Default gateway and DHCP:** `MN-FW01` (`10.10.10.1`).
- **DHCP pool:** `10.10.10.100–10.10.10.199`.
- **Internal DNS:** `MN-DC01` (`10.10.10.10`).
- **Central SIEM:** Splunk Enterprise on `MN-FS01` (`10.10.10.20`).

The address shown for `MN-CLIENT01` is an observed DHCP lease; it is not documented as a static assignment.

## Telemetry coverage

The lab collects **eight telemetry categories across seven Splunk indexes**. File Server Auditing is routed to the `windows` index, resulting in eight categories mapped to seven indexes.

| # | Telemetry category | Source / content | Splunk index |
|---:|---|---|---|
| 01 | Windows Endpoint Telemetry | Windows Security and PowerShell events from `MN-DC01` and `MN-CLIENT01` | `windows` |
| 02 | Sysmon Endpoint Telemetry | Sysmon process and system activity | `sysmon` |
| 03 | File Server Auditing | File and SMB access/audit events from `MN-FS01` | `windows` |
| 04 | pfSense System Telemetry | pfSense system and firewall-related logs | `pfsense` |
| 05 | Suricata IDS/IPS Telemetry | Suricata EVE JSON events and alerts | `suricata` |
| 06 | Zeek Network Telemetry | Zeek network and protocol metadata generated only on `MN-ZEEK01` | `zeek` |
| 07 | PostgreSQL Audit Telemetry | PostgreSQL audit and database activity on `MN-FS01` | `postgresql` |
| 08 | IIS Web Server Telemetry | IIS W3C HTTP access logs on `MN-FS01` | `web` |

## Collection paths and service ports

| Collection / service | Implementation | Port |
|---|---|---:|
| Windows and Sysmon telemetry | Splunk Universal Forwarder on the Windows endpoints → Splunk receiver | TCP `9997` |
| Zeek protocol logs | Splunk Universal Forwarder monitors `/opt/zeek/logs/current/*.log` (`followSymlink=true`), with `index=zeek` and `sourcetype=zeek:tsv` → `MN-FS01` | TCP `9997` |
| pfSense system logs | `MN-FW01` → source-restricted Splunk UDP input (`acceptFrom=10.10.10.1`) | UDP `5514` |
| Suricata EVE JSON | syslog-ng on `MN-FW01` → Splunk HTTP Event Collector | TCP `8088` |
| File Server auditing | Local Splunk input on `MN-FS01` | Local |
| PostgreSQL audit logs | Local Splunk file monitoring on `MN-FS01` | Local |
| IIS W3C logs | Local file monitoring and IIS add-on on `MN-FS01` | Local |
| Splunk Web | Search, dashboards, and administration interface | TCP `8000` |
| Splunk management API | Infrastructure report data collection | TCP `8089` |

Splunk Web is the management interface, not an ingestion endpoint. HEC, the Universal Forwarder receiver, and the UDP syslog input are separate collection paths. The current Splunk input configuration confirms pfSense system logs on UDP `5514` with `acceptFrom=10.10.10.1`; Suricata EVE JSON uses the separate HEC token input on TCP `8088`. PostgreSQL and IIS are local data sources on the same VM that hosts Splunk Enterprise; they are not syslog inputs.

## Zeek lifecycle and operational validation

MN-ZEEK01 runs Zeek 9.0.2 in standalone mode on `ens33`. ZeekControl manages the process, which runs as root. No separate Zeek systemd unit was present.

The active root crontab runs the ZeekControl recovery check every minute:

~~~cron
* * * * * /opt/zeek/bin/zeekctl cron >> /var/log/zeekctl-cron.log 2>&1
~~~

The Ubuntu cron service is active. A controlled process-termination test was recorded on 27 December 2026: after Zeek was terminated, `zeekctl status` returned to running following the scheduled cron execution. This verifies recovery from that controlled process termination. A clean VM reboot/recovery test has not yet been recorded. Output is written to `/var/log/zeekctl-cron.log`.

The Universal Forwarder input monitors `/opt/zeek/logs/current/*.log` with symlink following enabled, maps the events to `zeek:tsv` in index `zeek`, and forwards to `10.10.10.20:9997`. The `splunkfwd` account belongs to the `zeek` group and was verified to read active Zeek log files.

**27 December 2026 validation:** a DNS capture on `ens33` observed selected flows from MN-CLIENT01 and MN-FS01 to MN-DC01:53 (413 packets captured; zero tcpdump kernel drops). Zeek generated `dns.log`, and Splunk returned 373 events for that source in a 30-minute search window, latest at 2026-12-27 07:22:11 (Splunk display time). This validates the DNS collection path, not complete east-west visibility.

Some TCP/53 connection attempts from MN-ZEEK01 to MN-DC01 received resets during the capture; UDP DNS succeeded. TCP DNS behavior remains to be checked. ZeekControl crash-report email delivery is unavailable because Postfix configuration (`/etc/postfix/main.cf`) is absent; this is a notification limitation, not an ingestion failure.

## SOC monitoring

The **MedNova SOC Operations Overview** dashboard contains **13 panels** and provides operational views for:

- Total events, active indexes, monitored hosts, and telemetry categories.
- Security telemetry activity, index distribution, and telemetry freshness.
- Suricata IDS alert severity and frequently triggered signatures.
- Windows authentication and Sysmon activity.
- File Server auditing.
- PostgreSQL, IIS, and Zeek activity.

The interactive dashboard requires `MN-FS01` to be running and Splunk to be reachable with valid access.

## Design boundaries and validation notes

- Splunk is deployed as a **single-instance lab platform**; this is not a distributed indexer cluster or a high-availability deployment.
- pfSense system-log ingestion is validated. The currently published evidence does not establish complete parsing and searchability of firewall filter `PASS` / `BLOCK` records.
- Suricata EVE ingestion and alert telemetry are demonstrated. Supplementary captures 101–105 document a specific custom DROP-rule test and related alert, host-block view, endpoint connectivity test, and Splunk event search. They do not establish broad IPS prevention coverage.
- The Suricata Blocked Hosts page in evidence 103 states that it lists blocked IPs from Legacy Mode interfaces; Inline IPS dropped IPs are highlighted on the Alerts tab. The host-list screenshot therefore cannot independently establish that an Inline IPS alert caused that host-list entry.
- Evidence 104 shows a failed TCP connectivity test, but does not include packet-level correlation proving that Suricata caused the failure. Evidence 105 shows `action.value=blocked`, but its `source.ip` grouping also contains non-IP values; that extraction needs validation before the result is treated as an authoritative blocked-IP report.
- VMware `VMnet2` does not automatically mirror every east-west unicast flow to `MN-ZEEK01`. The 27 December capture confirms selected DNS visibility on `ens33`, but does not establish full east-west traffic visibility.
- Zeek is installed only on `MN-ZEEK01`; pfSense hosts the firewall, Suricata, and syslog-ng roles.

## Repository reproducibility boundary

The repository publishes the architecture, evidence screenshots, and generated reports. The deployed Splunk, Universal Forwarder, Zeek, syslog-ng, and Suricata configuration files are not currently included. The collection paths documented here are supported by Splunk source metadata and the implementation records, but a clean-room redeployment cannot yet be reproduced from this repository alone.

## Related Chapter 02 material

- [Chapter 02 overview](../README.md)
- [Evidence and validation notes](../Evidence/)
- [Technical reports](../Reports/)

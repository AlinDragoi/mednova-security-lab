# Chapter 02 — On-Premises Enterprise Operations

**Technical implementation:** Complete  
**Primary objective:** centralized Splunk ingestion from the configured on-premises telemetry sources.  
**Environment:** VMware Workstation · Windows Server 2025 · Windows 11 Enterprise · Ubuntu Server 24.04 · pfSense CE 2.9.2  
**Active Directory domain:** `mednova.test`

## Architecture

![MedNova On-Premises SOC Architecture](./Architecture/MedNova%20On-Premises%20SOC%20Architecture.svg)

The [Architecture documentation](./Architecture/) provides the VM inventory, network baseline, telemetry mapping, collection paths, and design boundaries. The SVG above is the single source-of-truth architecture diagram for Chapter 02.

## Virtual machine inventory

| System | Platform | Role | Address |
|---|---|---|---|
| `MN-DC01` | Windows Server 2025 | Active Directory Domain Services, DNS, Group Policy | `10.10.10.10` |
| `MN-FS01` | Windows Server 2025 | Splunk Enterprise 10.6.2.5, File Server, PostgreSQL 18, IIS | `10.10.10.20` |
| `MN-FW01` | pfSense CE 2.9.2 | Gateway, DHCP, firewall, Suricata, syslog-ng | `10.10.10.1` |
| `MN-ZEEK01` | Ubuntu Server 24.04 | Zeek 9.0.2 standalone sensor on `ens33`, Splunk Universal Forwarder, ZeekControl recovery | `10.10.10.30` |
| `MN-CLIENT01` | Windows 11 Enterprise | Domain-joined workstation and endpoint telemetry | `10.10.10.100` (observed DHCP lease) |

Zeek runs only on `MN-ZEEK01`. It is not installed on `MN-FW01`.

VMware `VMnet2` uses `10.10.10.0/24`. pfSense provides the lab gateway and DHCP services; `MN-DC01` provides internal DNS. The configured DHCP pool is `10.10.10.100–10.10.10.199`.

## Ingestion coverage

The implementation collects **eight telemetry categories across seven Splunk indexes**. File Server Auditing shares the `windows` index.

| Telemetry category | Collection path | Index | Validation |
|---|---|---|---|
| Windows Security and PowerShell — `MN-DC01` / `MN-CLIENT01` | Splunk Universal Forwarder → TCP 9997 | `windows` | Events searchable |
| Sysmon — Windows endpoints | Splunk Universal Forwarder → TCP 9997 | `sysmon` | Process, network, file, and registry events |
| File Server auditing — `MN-FS01` | Local Splunk input on `MN-FS01` | `windows` | Events 4660, 4663, 5140, and 5145 observed |
| pfSense system logs | pfSense → Splunk UDP input on port 5514 (restricted to `10.10.10.1`) | `pfsense` | `pfsense:syslog` events searchable |
| Suricata EVE JSON | syslog-ng on `MN-FW01` → Splunk HEC on TCP 8088 | `suricata` | `suricata:json` event types searchable |
| Zeek protocol logs — `MN-ZEEK01` | Splunk Universal Forwarder monitors `/opt/zeek/logs/current/*.log` (`followSymlink=true`) → `MN-FS01:9997` | `zeek` | `zeek:tsv`; DNS, connection, SSL, HTTP, Kerberos and other protocol logs indexed |
| PostgreSQL audit logs — `MN-FS01` | Local Splunk file input monitors PostgreSQL log files | `postgresql` | SQL and authentication activity validated |
| IIS W3C access logs — `MN-FS01` | Local file monitoring and IIS add-on | `web` | `ms:iis:auto` HTTP events searchable |

**Ingestion distinction:** the Universal Forwarder is used for Windows and Zeek telemetry. pfSense system logs arrive directly at the Splunk UDP input on port `5514`, restricted to `10.10.10.1`. Suricata EVE JSON follows the separate syslog-ng → HEC path. PostgreSQL, File Server auditing, and IIS are collected locally by Splunk Enterprise on `MN-FS01`; they are not documented as syslog inputs.

Splunk Enterprise runs on `MN-FS01`. The configured service ports are Splunk Web TCP `8000`, the Universal Forwarder receiver TCP `9997`, HTTP Event Collector (HEC) TCP `8088`, and the Splunk management API TCP `8089`.

## Implemented capabilities

- Active Directory domain, DNS, Group Policy, and Windows endpoint telemetry.
- Windows Security, PowerShell, and Sysmon event collection.
- File Server SMB/NTFS permissions and auditing.
- pfSense system-log ingestion through a source-restricted UDP input on port `5514`.
- Suricata EVE JSON ingestion through syslog-ng and Splunk HEC.
- Dedicated Zeek network sensor on Ubuntu Server 24.04, with log collection through Splunk Universal Forwarder.
- PostgreSQL connection, SQL statement, privilege, and authentication logging.
- IIS W3C access-log ingestion with extracted HTTP fields.
- Centralized search and SOC monitoring through Splunk Dashboard Studio.

## Zeek operations and validation

MN-ZEEK01 runs Zeek 9.0.2 as a standalone sensor on interface `ens33`. ZeekControl manages the process. The Zeek process runs as root, and the recovery job is installed in root's crontab.

The verified Universal Forwarder input monitors `/opt/zeek/logs/current/*.log` with `disabled=0` and `followSymlink=true`, assigning `index=zeek` and `sourcetype=zeek:tsv`. The forwarding destination is `10.10.10.20:9997` (MN-FS01). The Linux account `splunkfwd` is a member of group `zeek`; read access to `conn.log` and `dns.log` was verified.

**Process recovery:** no dedicated Zeek systemd unit is installed. The Ubuntu cron service is active, and root's crontab contains:

~~~cron
* * * * * /opt/zeek/bin/zeekctl cron >> /var/log/zeekctl-cron.log 2>&1
~~~

A controlled process-termination test was recorded on 27 December 2026: after the Zeek process was terminated, `zeekctl status` returned to running following the scheduled cron execution. A clean `MN-ZEEK01` VM reboot/recovery test has not yet been recorded. The recovery command output is appended to `/var/log/zeekctl-cron.log`.

**End-to-end DNS validation (27 December 2026):** a tcpdump capture on `ens33` observed DNS traffic involving MN-CLIENT01 (`10.10.10.100`), MN-FS01 (`10.10.10.20`), and MN-ZEEK01 (`10.10.10.30`) to MN-DC01 (`10.10.10.10:53`). It reported 413 packets captured and zero packets dropped by the tcpdump kernel capture path. Zeek generated `dns.log`; the Splunk search for that source returned 373 events over the last 30 minutes, with the latest event at 2026-12-27 07:22:11 (Splunk display time).

The capture also showed some TCP/53 connection attempts from MN-ZEEK01 to MN-DC01 being reset, while UDP DNS queries and responses succeeded. TCP/53 behavior remains uninvestigated; it does not invalidate the verified UDP DNS pipeline.

**Notification note:** ZeekControl crash-report mail is not configured because `/etc/postfix/main.cf` is absent. This prevents delivery of mail notifications, but did not prevent Zeek from starting, generating logs, or forwarding telemetry.

## Evidence, architecture, and reports

- [Evidence screenshots and validation notes](./Evidence/)
- [Architecture documentation and editable SVG diagram](./Architecture/)
- [Enterprise Infrastructure & Telemetry Report](./Reports/MedNova-Enterprise-Infrastructure-Report.html)
- [SOC Operations Dashboard Snapshot](./Reports/MedNova-Ch02-SOC-Operations-Dashboard-Snapshot.html)
- [Reports directory documentation](./Reports/)

## Known limitations and validation boundaries

- The pfSense evidence validates system-log ingestion; it does not demonstrate parsed firewall filter `PASS` / `BLOCK` records.
- Suricata EVE ingestion and alert telemetry are demonstrated. Supplemental evidence files 101–105 document a specific custom DROP-rule test, an alert displayed with a drop indicator, a Blocked Hosts view, a failed TCP connectivity test, and Splunk events whose action field is `blocked`. These captures support a scoped test narrative; they do not establish broad IPS prevention coverage for arbitrary traffic.
- The Suricata Blocked Hosts page in evidence 103 explicitly states that its list shows blocked IPs from Legacy Mode interfaces; Inline IPS dropped IPs are highlighted on the Alerts tab. Therefore, the Blocked Hosts screenshot must not be used by itself as proof that the Inline IPS alert in evidence 102 caused that host-list entry.
- Evidence 104 shows `TcpTestSucceeded: False` for the tested destination and port, but the screenshot alone does not provide packet-level correlation proving that Suricata caused the failed connection.
- Evidence 105 shows Splunk events with `action.value=blocked`, but its displayed `source.ip` grouping includes non-IP values such as port numbers and text. Field extraction/normalization must be corrected before treating the full table as an authoritative blocked-IP inventory or event count.
- VMware `VMnet2` does not automatically mirror every east-west unicast flow to `MN-ZEEK01`. The 27 December DNS capture confirms visibility of selected DNS flows delivered to `ens33`, not full east-west visibility.
- A Finance write attempt was denied by effective NTFS permissions, but a corresponding Event ID 4656 denial was not observed during that test interval.
- Splunk is deployed as a single lab instance, not a clustered or high-availability architecture.

## Repository scope

The published chapter contains architecture documentation, validation screenshots, and generated HTML reports. It does not currently include all deployed Splunk, Universal Forwarder, Zeek, syslog-ng, or Suricata configuration files. The collection paths above are consistent with Splunk source metadata and the implementation records, but the repository is not yet a complete deployment bundle.

## Next chapter

**Chapter 03 — Hybrid Cloud Security Ecosystem:** extend the on-premises identity and telemetry foundation into a hybrid cloud/on-premises environment.

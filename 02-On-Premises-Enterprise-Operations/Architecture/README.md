# Chapter 02 — Architecture

This page describes how the five MedNova virtual machines fit together and how their telemetry reaches Splunk Enterprise on `MN-FS01`.

## Network and virtual machines

- **Hypervisor:** VMware Workstation
- **Network:** `VMnet2` · `10.10.10.0/24`
- **Gateway and DHCP:** `MN-FW01` · `10.10.10.1`
- **DNS and Active Directory:** `MN-DC01` · `10.10.10.10`
- **Splunk Enterprise:** `MN-FS01` · `10.10.10.20`
- **Domain:** `mednova.test`
- **DHCP pool:** `10.10.10.100–10.10.10.199`

![MedNova On-Premises SOC Architecture](./MedNova%20On-Premises%20SOC%20Architecture.svg)

| VM | Platform | Main roles | Address |
|---|---|---|---|
| `MN-DC01` | Windows Server 2025 | AD DS, DNS and Group Policy | `10.10.10.10` |
| `MN-FS01` | Windows Server 2025 | Splunk Enterprise 10.6.2.5, File Server, PostgreSQL 18 and IIS | `10.10.10.20` |
| `MN-FW01` | pfSense CE 2.9.2 | Gateway, DHCP, firewall, Suricata and syslog-ng | `10.10.10.1` |
| `MN-ZEEK01` | Ubuntu Server 24.04 | Zeek 9.0.2 on `ens33`, Splunk Universal Forwarder | `10.10.10.30` |
| `MN-CLIENT01` | Windows 11 Enterprise | Domain-joined workstation and endpoint telemetry | `10.10.10.100` (DHCP lease observed) |

## How telemetry reaches Splunk

The lab collects eight categories across seven indexes. File Server auditing shares the `windows` index.

| Source | Collection path | Index |
|---|---|---|
| Windows Security, PowerShell and Defender | Universal Forwarder → TCP 9997 | `windows` |
| Sysmon | Universal Forwarder → TCP 9997 | `sysmon` |
| File Server auditing | Local Splunk input on `MN-FS01` | `windows` |
| pfSense system and firewall filter logs | UDP syslog → port 5514, restricted to `10.10.10.1` | `pfsense` |
| Suricata EVE JSON | syslog-ng → Splunk HEC on TCP 8088 | `suricata` |
| Zeek protocol and operational logs | Universal Forwarder → TCP 9997 | `zeek` |
| PostgreSQL logs | Local file monitoring on `MN-FS01` | `postgresql` |
| IIS W3C logs | Local file monitoring and IIS add-on | `web` |

Splunk Enterprise is hosted on `MN-FS01`. Its main service ports are Web TCP 8000, Universal Forwarder receiver TCP 9997, HEC TCP 8088 and management API TCP 8089. Splunk Web is the management interface; it is not an ingestion endpoint.

## Zeek sensor

Zeek 9.0.2 runs in standalone mode on `MN-ZEEK01`, using `ens33`. ZeekControl manages the process. A root cron job runs `zeekctl cron` every minute; a controlled process-termination test showed that the service returned to running after the scheduled check. A full VM reboot test has not been recorded.

The Universal Forwarder monitors `/opt/zeek/logs/current/*.log`, follows the active-log symlink and forwards events with `index=zeek` and `sourcetype=zeek:tsv` to `10.10.10.20:9997`. Because the input uses a wildcard, operational files such as `loaded_scripts.log` and `stats.log` are indexed alongside protocol logs.

The sensor only sees packets delivered to `ens33`. VMnet2 is not configured as a full traffic mirror, so the diagram does not imply complete east-west visibility.

## SOC dashboard

The **MedNova SOC Operations Overview** dashboard has 13 panels covering event volume, index distribution, telemetry freshness, Suricata alerts, Windows authentication, Sysmon, File Server auditing, PostgreSQL, IIS and Zeek activity. It is hosted by Splunk on `MN-FS01`.

## Scope

Splunk is a single-instance lab deployment, not a clustered or high-availability design. pfSense system messages are shown in evidence 04, and parsed filter-log `BLOCK` events for `10.10.10.100` in evidence 105. `PASS` parsing and complete filter-log coverage are not demonstrated.

- [Chapter 02 overview](../README.md)
- [Evidence and test results](../Evidence/)
- [Reports](../Reports/)

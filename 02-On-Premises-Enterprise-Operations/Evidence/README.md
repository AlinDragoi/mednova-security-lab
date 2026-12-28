# Chapter 02 — Evidence

The 13 screenshots below were captured from the running MedNova lab. The first eight cover the main telemetry sources; the following five document a controlled Suricata Legacy Mode blocking test.

## Telemetry

| # | Evidence | What it shows |
|---:|---|---|
| 01 | [Windows Endpoint Telemetry](./01-Windows-Endpoint-Telemetry.png) | Windows Security, PowerShell and Defender events from MN-DC01 and MN-CLIENT01 |
| 02 | [Sysmon Endpoint Telemetry](./02-Sysmon-Endpoint-Telemetry.png) | Sysmon activity from both Windows systems |
| 03 | [File Server Auditing](./03-File-Server-Auditing.png) | MN-FS01 file and share events: 4660, 4663, 5140 and 5145 |
| 04 | [pfSense System Telemetry](./04-pfSense-System-Telemetry.png) | pfSense system messages received in the `pfsense` index |
| 05 | [Suricata Telemetry](./05-Suricata-EVE-Telemetry.png) | EVE JSON event types and IDS alerts |
| 06 | [Zeek Network Telemetry](./06-Zeek-Network-Telemetry.png) | Zeek protocol logs indexed in Splunk |
| 07 | [PostgreSQL Audit Telemetry](./07-PostgreSQL-Audit-Telemetry.png) | SQL activity, privilege changes and failed authentication |
| 08 | [IIS Web Telemetry](./08-IIS-Web-Server-Telemetry.png) | IIS requests and extracted HTTP response fields |

## Suricata Legacy Mode test

| # | Evidence | What it shows |
|---:|---|---|
| 101 | [Custom DROP rule](https://github.com/AlinDragoi/mednova-security-lab/blob/d6059f920fde5ad0c7d01475dd9a136950a24014/02-On-Premises-Enterprise-Operations/Evidence/101-Suricata-Custom-DROP-Rule.png) | The custom `drop http` rule for source `10.10.10.100` and destination port 80. The rule text is partly outside the captured view. |
| 102 | [Suricata DROP alert](https://github.com/AlinDragoi/mednova-security-lab/blob/d6059f920fde5ad0c7d01475dd9a136950a24014/02-On-Premises-Enterprise-Operations/Evidence/102-Suricata-DROP-Alert.png) | Alert `MEDNOVA IPS TEST - HTTP URI`, SID `1:9900001`, source `10.10.10.100`, destination `100.20.100.155:80`, with the drop indicator. |
| 103 | [Blocked host](https://github.com/AlinDragoi/mednova-security-lab/blob/d6059f920fde5ad0c7d01475dd9a136950a24014/02-On-Premises-Enterprise-Operations/Evidence/103-Suricata-Blocked-Host.png) | `10.10.10.100` listed in Blocked Hosts for the same test SID and timestamp as the alert. The page identifies this list as Legacy Mode blocking. |
| 104 | [Endpoint connectivity test](https://github.com/AlinDragoi/mednova-security-lab/blob/d6059f920fde5ad0c7d01475dd9a136950a24014/02-On-Premises-Enterprise-Operations/Evidence/104-Endpoint-Connectivity-Test.png) | `Test-NetConnection` to `100.20.100.155:80` returns `TcpTestSucceeded: False`. This is a TCP connectivity check, not an HTTP URI 
| 105 | [Splunk Firewall Block](https://github.com/AlinDragoi/mednova-security-lab/blob/main/02-On-Premises-Enterprise-Operations/Evidence/105-splunk-firewall-block-events.png) | Splunk evidence of blocking `10.10.10.100`' outbound traffic |

Together, these captures document the specific Legacy Mode test performed in the lab. They should not be read as a claim that every traffic type or network path is covered.

## Additional validation recorded on 27 December 2026

These results were recorded from command output and Splunk searches rather than separate screenshots:

- **Zeek DNS capture:** 413 packets captured on `ens33`, with zero packets dropped by the tcpdump capture path. Zeek generated `dns.log`, and Splunk returned 373 matching events in the 30-minute validation window.
- **Zeek recovery:** after a controlled process termination, the scheduled `zeekctl cron` check returned Zeek to running.
- **File Server permissions:** a Finance write attempt was denied by NTFS permissions; the corresponding Event ID 4656 denial was not observed in that test window.

The screenshots and command results show what was tested at the time. The [architecture notes](../Architecture/) describe the collection paths and the visibility boundaries of the lab.

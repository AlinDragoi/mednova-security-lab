# Evidence — Chapter 02

This directory contains **13 evidence images**: eight baseline telemetry screenshots and five supplementary Suricata/IPS test captures. The screenshots show observations from the lab; their scope and limitations are stated below so that configuration, alerting, blocking views, and connectivity tests are not conflated.

## Baseline telemetry evidence

| File name | Validation represented |
|---|---|
| [01-Windows-Endpoint-Telemetry.png](./01-Windows-Endpoint-Telemetry.png) | Windows Security, PowerShell, and Defender from MN-DC01 and MN-CLIENT01 |
| [02-Sysmon-Endpoint-Telemetry.png](./02-Sysmon-Endpoint-Telemetry.png) | Sysmon event distribution across both Windows systems |
| [03-File-Server-Auditing.png](./03-File-Server-Auditing.png) | MN-FS01 file/share audit events: 4660, 4663, 5140, 5145 |
| [04-pfSense-Firewall-Telemetry.png](./04-pfSense-Firewall-Telemetry.png) | pfSense system-log ingestion (`pfsense:syslog`) |
| [05-Suricata-IDS-Telemetry.png](./05-Suricata-IDS-Telemetry.png) | Suricata EVE JSON event categories, including alerts |
| [06-Zeek-Network-Telemetry.png](./06-Zeek-Network-Telemetry.png) | Zeek log-file ingestion into Splunk |
| [07-PostgreSQL-Audit-Telemetry.png](./07-PostgreSQL-Audit-Telemetry.png) | PostgreSQL SQL activity, role/privilege operations, and authentication-failure audit validation |
| [08-IIS-Web-Server-Telemetry.png](./08-IIS-Web-Server-Telemetry.png) | IIS W3C HTTP requests and extracted response fields |

## Supplementary Suricata / IPS test evidence

| File name | What the image shows | Evidence boundary |
|---|---|---|
| [101-custom-drop-rule.png](./101-custom-drop-rule.png) | pfSense Suricata custom-rule editor with a `drop http` rule scoped to source `10.10.10.100` and destination port 80. | Demonstrates that the custom rule is configured. The rule text is clipped in the screenshot, so the complete rule cannot be reviewed from this image alone. |
| [102-suricata-detection.png](./102-suricata-detection.png) | Suricata Alerts view showing `MEDNOVA IPS TEST - HTTP URI`, SID `1:9900001`, source `10.10.10.100`, destination `100.20.100.155:80`, with a red drop indicator. | This is the strongest published IPS-specific alert evidence. It is a specific controlled test, not proof of general prevention coverage. |
| [103-automated-host-blocking.png](./103-automated-host-blocking.png) | Suricata Blocked Hosts page showing `10.10.10.100` and entries for `MEDNOVA IPS TEST - HTTP URI` (SID `1:9900001`) and `MedNova LAB - Controlled DROP Test` (SID `1:9900002`). | The page itself states that this list shows blocked IPs from Legacy Mode interfaces; Inline IPS dropped IPs are highlighted on the Alerts tab. Do not treat this host-list entry by itself as proof that the Inline IPS alert in evidence 102 caused the entry. |
| [104-endpoint-connectivity-impact.png](./104-endpoint-connectivity-impact.png) | Windows PowerShell `Test-NetConnection 100.20.100.155 -Port 80` result with source `10.10.10.100`, next hop `10.10.10.1`, and `TcpTestSucceeded: False`. | Demonstrates a failed TCP connection test. The screenshot does not contain packet-level correlation proving that Suricata caused the failure. |
| [105-splunk-firewall-block-events.png](./105-splunk-firewall-block-events.png) | Splunk search results grouped by `source.ip` and `action.value`, with `blocked` values. The row for `10.10.10.100` shows 529 grouped events in the displayed result. | The same table contains non-IP values (for example `5353`, `5355`, `547`, and `RTALERT`) under `source.ip`. Validate field extraction/normalization before using the full result as an authoritative blocked-IP inventory or event count. |

The five supplementary captures support documentation of a specific test sequence. They do not establish that all traffic is inspected or blocked, and they do not replace packet-level correlation or validation of the firewall's separate filter `PASS` / `BLOCK` logs.

## Supplemental operational validation — 27 December 2026

The following checks were recorded as command/query results. They are separate from the eight baseline telemetry screenshots; the screenshots above should not be interpreted as visual proof of every check in this table.

| Check | Observed result |
|---|---|
| Zeek process | Zeek 9.0.2 standalone, running on MN-ZEEK01 interface `ens33` |
| Network capture | DNS traffic from MN-CLIENT01 and MN-FS01 to MN-DC01:53; 413 packets captured, 0 tcpdump kernel drops |
| Zeek log generation | Active `conn.log`, `dns.log`, `ssl.log`, `http.log`, `kerberos.log`, and additional protocol logs |
| Universal Forwarder | Monitors `/opt/zeek/logs/current/*.log`, follows symlinks, sets `index=zeek` and `sourcetype=zeek:tsv`, forwards to `10.10.10.20:9997` |
| Splunk DNS ingestion | 373 events from `/opt/zeek/logs/current/dns.log` in a 30-minute search window; latest event 2026-12-27 07:22:11 (Splunk display time) |
| Recovery mechanism | Root crontab runs `zeekctl cron` every minute; cron service active. A controlled process-termination test returned Zeek to running after the scheduled cron execution. A clean VM reboot/recovery test has not yet been recorded. |

The capture also showed some TCP/53 connection attempts from MN-ZEEK01 to MN-DC01 receiving resets. UDP DNS processing and Splunk ingestion were successful; TCP DNS behavior remains to be investigated.

## Evidence scope

- The pfSense capture demonstrates system/service messages. It does **not** prove parsed firewall filter `PASS` / `BLOCK` coverage.
- The Zeek capture demonstrates ingestion of logs generated by the sensor. It does **not** prove full east-west visibility across VMnet2.
- PostgreSQL evidence includes SQL activity, role/privilege operations, DDL/DML, and failed authentication (SQLSTATE `28P01`).

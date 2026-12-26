# Evidence — Chapter 02

The screenshots below were captured from the running MedNova Splunk instance. They demonstrate that the configured telemetry sources are searchable in their designated indexes.

| File | Evidence |
|---|---|
| [01-Windows-Endpoint-Telemetry.webp](./01-Windows-Endpoint-Telemetry.webp) | Windows Security, PowerShell, and Defender events from MN-DC01 and MN-CLIENT01 |
| [02-Sysmon-Endpoint-Telemetry.webp](./02-Sysmon-Endpoint-Telemetry.webp) | Sysmon event distribution across both Windows systems |
| [03-File-Server-Auditing.webp](./03-File-Server-Auditing.webp) | File/share auditing events from MN-FS01 |
| [04-pfSense-Firewall-Telemetry.webp](./04-pfSense-Firewall-Telemetry.webp) | pfSense system-log ingestion (`pfsense:syslog`) |
| [05-Suricata-IDS-Telemetry.webp](./05-Suricata-IDS-Telemetry.webp) | Suricata EVE JSON event categories, including alerts |
| [06-Zeek-Network-Telemetry.webp](./06-Zeek-Network-Telemetry.webp) | Zeek log-file ingestion into Splunk |
| [08-IIS-Web-Server-Telemetry.webp](./08-IIS-Web-Server-Telemetry.webp) | IIS W3C HTTP requests and extracted response fields |

**PostgreSQL:** SQL/audit and authentication tests were validated in Splunk, including failed authentication (SQLSTATE `28P01`), role/privilege operations, and DDL/DML activity. The dedicated image `07-PostgreSQL-Audit-Telemetry.webp` was not included in the latest evidence upload and remains to be added.

The pfSense screenshot shows system/service messages; it must not be interpreted as proof of firewall filter PASS/BLOCK event parsing. The Zeek screenshot proves ingestion of available sensor logs, not complete east-west traffic visibility.

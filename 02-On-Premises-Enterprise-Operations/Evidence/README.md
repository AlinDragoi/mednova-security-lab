# Evidence

## Chapter 02 — Splunk Ingestion Validation

This folder records validation evidence for the primary Chapter 02 objective: ingesting telemetry from all configured enterprise lab sources into Splunk.

[Open the ingestion validation register and SPL searches](./Splunk-Ingestion-Validation.md)

The register distinguishes between:
- Telemetry that was observed in the expected Splunk index.
- Controlled tests and event IDs that were validated.
- Known collection or visibility limitations.

Screenshots should be added here only when captured from the actual MedNova environment. No synthetic Splunk screenshots or fabricated event counts are presented as evidence.

Suggested screenshot set:
1. Splunk index/source overview showing Windows, Sysmon, pfSense, Suricata, Zeek and PostgreSQL data.
2. Windows Security, PowerShell and Defender event searches.
3. Sysmon event search on MN-DC01 and MN-CLIENT01.
4. Suricata EVE JSON events and pfSense system logs.
5. Zeek connection/DNS/SMB events with parsed TSV fields.
6. PostgreSQL SQL activity and failed-authentication events.
7. MedNova Network Monitoring dashboard.

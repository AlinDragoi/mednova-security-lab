# Chapter 02 — Technical Reports

This directory contains two generated HTML reports for **MedNova Chapter 02 — On-Premises Enterprise Operations**. They serve different purposes: an infrastructure/AD/Splunk state report and a point-in-time SOC dashboard snapshot.

## Snapshot freshness and provenance

- **Infrastructure report:** generated at **2026-12-27 08:40:56 +02:00** by collector `MN-DC01`, generator `2026-12-27.6`, querying Splunk management API `10.10.10.20:8089`. The saved HTML reports Splunk health `green`, license state `OK`, KV Store `ready`, and successful API checks `3/3`. It records the documented MN-ZEEK01 address as `10.10.10.30` and the inventory/telemetry metadata embedded at generation time. It is a point-in-time report, not a live page.
- **SOC dashboard snapshot:** generated at **2026-12-27 08:23:29**. It records **489,054 events**, 7 active indexes, 5 monitored hosts, and 8 telemetry categories. It predates the infrastructure report and later lab validation activity. Its counts must be treated as a historical snapshot, not reconciled with later infrastructure-report collection times.

Do not change embedded HTML metrics manually. Regenerate each report through its own collector/dashboard workflow when a refreshed snapshot is required.

## 01. Enterprise Infrastructure, Active Directory & Group Policy

**Report:** [MedNova-Enterprise-Infrastructure-Report.html](./MedNova-Enterprise-Infrastructure-Report.html)

Generated point-in-time snapshot. It collects Active Directory, GPO, DNS, and MN-DC01 details from the domain controller and queries the Splunk management API on MN-FS01.

It includes:
- Active Directory domain and forest information.
- Users, groups, computer accounts, and organizational units.
- Group Policy Object inventory.
- DNS zone inventory.
- Documented five-VM and network baseline.
- Splunk health/status, KV Store state, index inventory, and telemetry coverage.
- SOC dashboard panel inventory and collection status.

The report distinguishes information collected live from the documented infrastructure baseline. Opening the saved HTML does not refresh its data.

**Scope note:** the Chapter 01 [GPMC Resultant Set of Policy report](../../01-AD-Endpoint-Security/Reports/MedNova-GPO-Report.html) is a separate computer-policy report for `MN-CLIENT01`. It shows applied policy for that workstation; it is not a full domain-wide AD inventory. A refreshed Group Policy Results report for Chapter 02 has not yet been added to this directory.

## 02. SOC Operations Dashboard Snapshot

**Report:** [MedNova-Ch02-SOC-Operations-Dashboard-Snapshot.html](./MedNova-Ch02-SOC-Operations-Dashboard-Snapshot.html)

Standalone HTML snapshot of the MedNova SOC monitoring dashboard. It embeds its displayed data and can be opened in a modern browser without a Splunk account or a running lab.

### Monitoring coverage

| Monitoring area | Included data |
|---|---|
| Executive KPIs | Total events, active indexes, monitored hosts, telemetry categories |
| Security telemetry | Event activity, index distribution, telemetry freshness |
| Network security | Suricata IDS alert severity and frequently triggered signatures |
| Windows security | Authentication activity and Sysmon event activity |
| File Server auditing | File access and auditing activity |
| Infrastructure & applications | PostgreSQL, IIS, and Zeek telemetry |

The snapshot presents eight telemetry categories across seven Splunk indexes. File Server Auditing shares the `windows` index. Values reflect its collection time and are not live.

## Supporting prevention evidence

The [Evidence directory](../Evidence/README.md#controlled-suricata-prevention-test--legacy-mode) includes a separate five-image controlled Suricata test. It demonstrates automated source-host blocking in pfSense **Legacy Mode** and subsequent firewall enforcement. It must not be described as Inline IPS packet-level dropping.

## Viewing the Reports

Open either HTML file in a modern web browser. No additional software is required.

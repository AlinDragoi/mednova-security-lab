# Chapter 02 — Technical Reports

This directory contains two generated HTML reports for **MedNova Chapter 02 — On-Premises Enterprise Operations**.

## Snapshot freshness

Both HTML files are point-in-time snapshots, not live reports.

- **Infrastructure report:** the checked-in file was generated at 2026-12-27 04:38:10. It records Splunk KV Store status as failed. The KV Store was subsequently repaired during lab work, so that field is stale. Regenerate this report through its existing generator after the current environment checks; do not edit the embedded HTML status manually.
- **SOC dashboard snapshot:** the checked-in file was generated at 2026-12-27 04:48:21 and records 389,452 events, 7 active indexes, 5 monitored hosts, and 8 telemetry categories. It predates the Zeek recovery and the later DNS ingestion validation on 27 December. Regenerate it from the current dashboard before treating those figures as current.


## 01. Enterprise Infrastructure, Active Directory & Group Policy

**Report:** [MedNova-Ch02-Enterprise-Infrastructure-AD-GPO-Report.html](./MedNova-Ch02-Enterprise-Infrastructure-AD-GPO-Report.html)

This report is a generated point-in-time snapshot. At generation time, it collects live information from `MN-DC01` and queries the Splunk management API on `MN-FS01`.

It includes:
- Active Directory domain and forest information.
- Users, groups, computer accounts, and organizational units.
- Group Policy Object inventory.
- DNS zone inventory.
- Documented five-VM and network baseline.
- Splunk server health/status, index inventory, and telemetry coverage.
- Dashboard panel inventory and collection status.

The report distinguishes information collected live from the documented infrastructure baseline. Its data is not refreshed merely by opening the saved HTML file.

**Scope note:** the Chapter 01 [GPMC Resultant Set of Policy report](../../01-AD-Endpoint-Security/Reports/MedNova-GPO-Report.html) is a separate computer-policy report for `MN-CLIENT01`. It shows applied policy for that workstation; it is not a full domain-wide AD inventory.

## 02. SOC Operations Dashboard Snapshot

**Report:** [MedNova-Ch02-SOC-Operations-Dashboard-Snapshot.html](./MedNova-Ch02-SOC-Operations-Dashboard-Snapshot.html)

A standalone HTML snapshot of the MedNova SOC monitoring dashboard, bringing the main operational views into one report.

### Monitoring coverage

| Monitoring area | Included data |
|---|---|
| Executive KPIs | Total events, active indexes, monitored hosts, telemetry categories |
| Security telemetry | Event activity, index distribution, telemetry freshness |
| Network security | Suricata IDS alert severity and frequently triggered signatures |
| Windows security | Authentication activity and Sysmon event activity |
| File Server auditing | File access and auditing activity |
| Infrastructure & applications | PostgreSQL, IIS, and Zeek telemetry |

The snapshot presents eight telemetry categories across seven Splunk indexes. File Server Auditing shares the `windows` index.

### Standalone report

The HTML report is self-contained, with its displayed data embedded directly in the file. It can be opened in a modern web browser without a Splunk account or a running MedNova lab.

**Note:** this is a static dashboard snapshot, not a live Splunk dashboard. Event counts, timestamps, index coverage, and other collected values reflect the state of the environment when the report was generated.

## Viewing the Reports

Open either HTML file in a modern web browser. No additional software is required.

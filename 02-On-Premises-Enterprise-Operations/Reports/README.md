# Chapter 02 — Technical Reports

This directory contains two generated HTML reports for **MedNova Chapter 02 — On-Premises Enterprise Operations**.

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

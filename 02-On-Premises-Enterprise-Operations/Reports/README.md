# Chapter 02 — Technical Reports

This directory contains two generated HTML reports for **MedNova Chapter 02 — On-Premises Enterprise Operations**.

## Snapshot metadata and reconciliation

Both HTML files are point-in-time snapshots, not live reports. Their displayed values must be read with their generation timestamps.

- **Infrastructure report:** [MedNova-Enterprise-Infrastructure-Report.html](./MedNova-Enterprise-Infrastructure-Report.html), generated **2026-12-27 08:40:56 +02:00**. At that collection time, the Splunk API response showed health `green`, license state `OK`, and KV Store status `ready`. The older note describing a failed KV Store at 04:38:10 referred to a previous snapshot and is no longer accurate for the checked-in report.
- **SOC dashboard snapshot:** [MedNova-Ch02-SOC-Operations-Dashboard-Snapshot.html](./MedNova-Ch02-SOC-Operations-Dashboard-Snapshot.html), generated **2026-12-27 08:23:29**. Its embedded data records **489,054 events**, **7 active indexes**, **5 monitored hosts**, and **8 telemetry categories**. The seven index-distribution values sum to 489,054 within that snapshot.

The Infrastructure Report contains two independently collected Splunk event totals: its index-inventory counters sum to **493,418**, while its telemetry-coverage query sums to **494,009** (a difference of **591**). The report's 494,009 dashboard KPI matches the telemetry-coverage total. The repository does not establish the reason for the 591-event difference, so the two query results should not be described as fully reconciled.

The Infrastructure Report also displays a counter named **“MedNova telemetry groups”** with value **108**. The report and the chapter documentation do not define that unit. It is not the same documented metric as the **eight telemetry categories**; do not compare or substitute the two values.

**Generation-source boundary:** the repository contains the generated HTML outputs but no report collector/generator source. The Infrastructure Report's display-only punctuation encoding was corrected in the checked-in snapshot; the underlying generator cannot be corrected from this repository. A future regeneration should preserve UTF-8/HTML entity encoding and then refresh this metadata from the newly generated files.

## 01. Enterprise Infrastructure & Telemetry Report

**Report:** [MedNova-Enterprise-Infrastructure-Report.html](./MedNova-Enterprise-Infrastructure-Report.html)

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

**Note:** this is a static dashboard snapshot, not a live Splunk dashboard. Event counts, timestamps, index coverage, and other collected values reflect the state of the environment when the report was generated. The SOC snapshot and Infrastructure Report were generated at different times and should not be expected to show identical event totals.

## Viewing the Reports

Open either HTML file in a modern web browser. No additional software is required.

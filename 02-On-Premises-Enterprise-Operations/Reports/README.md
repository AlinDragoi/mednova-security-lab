# Chapter 02 — Technical Reports

This directory contains the two technical reports produced for **MedNova Chapter 02 — On-Premises Enterprise Operations**.

Together, they document the deployed infrastructure, Active Directory configuration, and security telemetry collected by the MedNova SOC lab.

---

## 01. Enterprise Infrastructure, Active Directory & Group Policy

**Report:** [MedNova-Ch02-Enterprise-Infrastructure-AD-GPO-Report.html](./MedNova-Ch02-Enterprise-Infrastructure-AD-GPO-Report.html)

A technical inventory of the MedNova on-premises environment, covering:

- **System inventory** — Windows Server and Windows endpoint roles.
- **Active Directory** — Domain and forest information, users, groups, computer accounts, and organizational units.
- **Group Policy** — Configured Group Policy Objects (GPOs) and DNS zone inventory.
- **Virtual infrastructure** — VMware networking and infrastructure configuration.
- **Splunk Enterprise** — Server health, version information, index inventory, and telemetry coverage.
- **Data collection** — Collection status and data provenance, distinguishing live-collected information from documented configuration.

The report is generated from **MN-DC01** and queries Splunk Enterprise on **MN-FS01**. Live-collected values represent a point-in-time snapshot, while documented infrastructure details are identified separately.

---

## 02. SOC Operations Dashboard Snapshot

**Report:** [MedNova-Ch02-SOC-Operations-Dashboard-Snapshot.html](./MedNova-Ch02-SOC-Operations-Dashboard-Snapshot.html)

A standalone HTML presentation of the MedNova SOC monitoring dashboard, bringing the main operational views into one report.

### Monitoring coverage

| Monitoring area | Included data |
|---|---|
| Executive KPIs | Total events, active indexes, monitored hosts, telemetry categories |
| Security telemetry | Event activity, index distribution, telemetry freshness |
| Network security | Suricata IDS alert severity and frequently triggered signatures |
| Windows security | Authentication activity and Sysmon event activity |
| File Server auditing | File access and auditing activity |
| Infrastructure & applications | PostgreSQL, IIS, and Zeek telemetry |

### Telemetry coverage

The snapshot presents **8 telemetry categories across 7 Splunk indexes**.

File Server Auditing shares the `windows` index. Therefore, the number of telemetry categories is higher than the number of indexes.

### Standalone report

The HTML report is self-contained, with its displayed data embedded directly in the file.

It can be opened in a modern web browser without:
- A Splunk account.
- A running MedNova lab.
- A connection to the internal environment.
- Additional applications or external resources.

**Note:** This is a static dashboard snapshot, not a live Splunk dashboard.

---

## Viewing the Reports

Download either HTML file and open it in a modern web browser. No additional software is required.

## Scope & Data Interpretation

MedNova Chapter 02 is a controlled, virtualized enterprise lab focused on on-premises infrastructure operations and centralized security telemetry ingestion.

Event counts, timestamps, index coverage, and other collected values reflect the state of the environment at the time each report was generated. These values may change when the reports are regenerated after additional lab activity.

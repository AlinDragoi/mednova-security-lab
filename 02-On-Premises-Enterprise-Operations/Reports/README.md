Chapter 02 — Reports
This directory contains the two technical reports produced for MedNova Chapter 02 — On-Premises Enterprise Operations. Together, they document the implemented infrastructure and present the security telemetry collected by the MedNova SOC lab.
Reports
1. Enterprise Infrastructure, Active Directory & Group Policy Report
File: [MedNova-Ch02-Enterprise-Infrastructure-AD-GPO-Report.html](./MedNova-Ch02-Enterprise-Infrastructure-AD-GPO-Report.html)

A technical inventory of the MedNova on-premises environment, including:
- Windows Server and Windows endpoint inventory, with the role of each lab system.
- Active Directory domain and forest information, users, groups, computer accounts, and organizational units.
- Group Policy Objects (GPOs) and DNS zone inventory.
- VMware network and infrastructure configuration baseline.
- Splunk Enterprise server health and version information, index inventory, and telemetry coverage.
- Collection status and data provenance, distinguishing information collected live from documented lab configuration.
This report is generated from MN-DC01 and queries Splunk Enterprise on MN-FS01. Its live sections represent a point-in-time collection; the infrastructure baseline is identified separately where it is documented rather than queried during the run.
2. SOC Operations Dashboard Snapshot
File: [MedNova-Ch02-SOC-Operations-Dashboard-Snapshot.html](./MedNova-Ch02-SOC-Operations-Dashboard-Snapshot.html)

A standalone HTML presentation of the MedNova SOC monitoring dashboard. It brings the main operational views into one report:
- Executive KPIs: total events, active indexes, monitored hosts, and telemetry categories.
- Security telemetry activity, index distribution, and telemetry freshness.
- Suricata IDS alert severity and frequently triggered signatures.
- Windows authentication activity and Sysmon event activity.
- File Server auditing and infrastructure/application telemetry from PostgreSQL, IIS, and Zeek.
The snapshot covers eight telemetry categories across seven Splunk indexes. File Server Auditing is collected into the windows index, which is why the category count and index count differ.

The HTML file is self-contained: its displayed data is embedded in the report, so it can be opened in a browser without a Splunk account, a running lab, or a connection to the MedNova environment. It is a static snapshot, not a live dashboard.
Viewing the reports
Download either HTML file and open it in a modern web browser. No additional application is required.
Scope and interpretation
MedNova Chapter 02 is a controlled, virtualized enterprise lab focused on on-premises infrastructure operations and centralized security telemetry ingestion. Event counts, timestamps, index coverage, and other collected values describe the environment at the time each report was generated; they can change when the reports are regenerated after further lab activity.

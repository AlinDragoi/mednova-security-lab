# Chapter 02 — Reports

This folder contains two read-only HTML snapshots from the MedNova lab.

## Enterprise Infrastructure & Telemetry Report

[Open the infrastructure report](./MedNova-Enterprise-Infrastructure-Report.html)

Generated on **27 December 2026 at 08:40:56 (+02:00)**. It combines information collected from `MN-DC01` with Splunk data queried from `MN-FS01`.

The report includes the Active Directory domain, users and groups, computer accounts, OUs, GPOs and DNS zones, followed by the VM inventory, Splunk health, index inventory and telemetry coverage.

The **108 indexed source combinations** are distinct groupings of index, sourcetype, host and source. They describe the streams observed by Splunk; they are not 108 telemetry categories. The lab has eight documented categories across seven indexes.

## SOC Operations Dashboard Snapshot

[Open the SOC dashboard snapshot](./MedNova-Ch02-SOC-Operations-Dashboard-Snapshot.html)

Generated on **27 December 2026 at 08:23:29 (+02:00)**. This snapshot contains 489,054 events across seven active indexes, five monitored hosts and eight telemetry categories. It includes the 13-panel SOC overview: event activity, index distribution, telemetry freshness, Suricata alerts, Windows authentication, Sysmon, File Server auditing, PostgreSQL, IIS and Zeek.

## Reading the numbers

Both files are static snapshots, not live dashboards. They were generated at different times, so their event totals are not expected to match exactly. The freshness table shows the last event observed for each source at collection time; a quiet source does not, by itself, mean its collector has failed.

The interactive Splunk dashboard is available from `MN-FS01` when the VM and Splunk service are running. The standalone HTML snapshot can be opened in a browser without connecting to the lab.

- [Chapter 02 overview](../README.md)
- [Architecture and collection paths](../Architecture/)
- [Evidence and test results](../Evidence/)

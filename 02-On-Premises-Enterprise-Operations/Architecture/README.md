# Architecture

## Chapter 02 — Enterprise Splunk Ingestion

The diagram shows the implemented on-premises environment and the data paths into Splunk Enterprise on MN-FS01.

[Open the architecture diagram](./MedNova-On-Premises-Architecture.svg)

Included telemetry sources:
- MN-DC01 and MN-CLIENT01: Windows Event Logs and Sysmon.
- MN-FS01: File Server auditing, PostgreSQL logs, and IIS W3C access logs.
- MN-FW01: pfSense system logs and Suricata EVE JSON.
- MN-ZEEK01: Zeek protocol logs.

Collection paths: Universal Forwarder (TCP 9997), HTTP Event Collector (TCP 8088), and local Splunk inputs. Splunk Web is available on TCP 8000.

The design represents a centralized, single-instance lab deployment; it does not imply a distributed or high-availability Splunk cluster.

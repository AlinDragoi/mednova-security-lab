# Architecture

## Chapter 02 — Enterprise Splunk Ingestion Architecture

The main architecture deliverable documents how every configured on-premises source sends telemetry to the central Splunk Enterprise instance on MN-FS01.

[Open the full architecture diagram](./MedNova-On-Premises-Architecture.svg)

The diagram includes:
- Windows and Active Directory telemetry from MN-DC01 and MN-CLIENT01.
- File Server Security auditing and PostgreSQL logs from MN-FS01.
- pfSense system logs and Suricata EVE JSON from MN-FW01.
- Zeek protocol logs from MN-ZEEK01.
- Collection paths through Universal Forwarder, HEC, and local inputs.
- Splunk indexes used for each telemetry family.

**Splunk endpoints:** Web 8000 · Universal Forwarder receiving 9997 · HEC 8088.

The design represents the current lab implementation. It does not imply a distributed or high-availability Splunk cluster.

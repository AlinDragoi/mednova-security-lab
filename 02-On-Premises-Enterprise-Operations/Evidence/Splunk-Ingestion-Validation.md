# Splunk Ingestion — Evidence Register

**Project:** MedNova Systems  
**Chapter:** 02 — On-Premises Enterprise Operations  
**Primary objective:** centralized ingestion from all configured sources.

This register records tests and observations that were actually performed in the lab. Event IDs below describe observed activity; they are not claims of a particular event volume.

## 1. Windows endpoint — MN-CLIENT01

**Index:** `windows`  
**Observed sources:** Windows Security, PowerShell Operational, Windows Defender Operational.

Validated event families:
- 4103 — PowerShell Module Logging.
- 4104 — PowerShell Script Block Logging.
- 4688 — Process Creation auditing with command-line capture.
- Windows Defender Operational events, including configuration and platform activity.

Example SPL:

```spl
index=windows host="MN-CLIENT01"
| stats count by source sourcetype
| sort - count
```

PowerShell validation:

```spl
index=windows host="MN-CLIENT01"
(EventCode=4103 OR EventCode=4104 OR EventCode=4688)
| stats count by EventCode
```

## 2. Domain Controller — MN-DC01

**Indexes:** `windows`, `sysmon`

Validated:
- AD object modification auditing through Event ID 5136.
- Account management and Kerberos-related Security events.
- PowerShell and Defender Operational telemetry.
- Sysmon events including IDs 1, 3, 5, 12, 17 and 22.

Example SPL:

```spl
index=windows host="MN-DC01" source="WinEventLog:Security"
| stats count by EventCode
| sort - count
```

Sysmon SPL:

```spl
index=sysmon host="MN-DC01"
| stats count by source sourcetype
```

The 5136 test used a controlled modification of the `description` attribute on a domain user object. The resulting events recorded the attribute change.

## 3. File Server — MN-FS01

**Index:** `windows`  
**Source:** Windows Security log.

Validated file-share and object-access events:
- 5140 — network share access.
- 5145 — detailed file-share access check.
- 4663 — object access.
- 4660 — object deletion.

Example SPL:

```spl
index=windows host="MN-FS01" source="WinEventLog:Security"
(EventCode=5140 OR EventCode=5145 OR EventCode=4663 OR EventCode=4660)
| table _time EventCode Account_Name Object_Name Share_Name Accesses
| sort - _time
```

A test user successfully created/read/deleted a test file in the IT share, and the related events were correlated. A separate write attempt against Finance was denied by effective NTFS permissions.

**Telemetry limitation:** Event 5145 showed a share-layer access check; this did not mean NTFS allowed the write. A corresponding denied NTFS handle-request event (4656) was not observed in the tested interval.

## 4. pfSense and Suricata — MN-FW01

**Indexes:** `pfsense`, `suricata`

Validated:
- pfSense system log events ingested into Splunk.
- Suricata EVE JSON events ingested through the syslog-ng/HEC path.
- HEC connectivity was tested successfully and Suricata events were observed in the target index.

Suricata SPL:

```spl
index=suricata sourcetype="suricata:json"
| stats count by event_type alert.signature
| sort - count
```

pfSense SPL:

```spl
index=pfsense
| stats count by source sourcetype
| sort - count
```

## 5. Zeek — MN-ZEEK01

**Index:** `zeek`  
**Sourcetype:** `zeek:tsv`  
**Transport:** Universal Forwarder to MN-FS01 receiving port 9997.

Validated:
- Zeek logs ingested from `/opt/zeek/logs/current/`.
- TSV field extraction configured and validated.
- Connection and DNS logs observed.
- Controlled DNS lookup appeared with parsed Zeek fields.
- SMB mapping and SMB file metadata were observed for a domain SYSVOL session.

Example SPL:

```spl
index=zeek sourcetype="zeek:tsv"
| stats count by source
| sort - count
```

DNS SPL:

```spl
index=zeek sourcetype="zeek:tsv" source="*dns.log"
| table _time id.orig_h query qtype_name rcode_name answers
| sort - _time
```

SMB SPL:

```spl
index=zeek sourcetype="zeek:tsv" (source="*smb_mapping.log" OR source="*smb_files.log")
| table _time id.orig_h id.resp_h name path action
| sort - _time
```

**Coverage limitation:** The current VMware Workstation VMnet2 design does not mirror all unicast traffic between other virtual machines to MN-ZEEK01. The validated events prove sensor ingestion and parsing, not complete east-west network visibility.

## 6. PostgreSQL — MN-FS01

**Index:** `postgresql`  
**Sourcetype:** `postgresql`

Validated:
- Connection and disconnection records.
- SQL statements and DDL/DML activity.
- Role creation, GRANT and REVOKE operations.
- Failed authentication events, including SQLSTATE `28P01`.

Example SPL:

```spl
index=postgresql sourcetype="postgresql"
| stats count by user database app
| sort - count
```

Failed authentication SPL:

```spl
index=postgresql sourcetype="postgresql" "password authentication failed"
| table _time user database client_addr sql_state message
| sort - _time
```

## 7. Cross-source ingestion overview

Use this search to inspect the currently available source and sourcetype distribution across configured indexes:

```spl
(index=windows OR index=sysmon OR index=pfsense OR index=suricata OR index=zeek OR index=postgresql)
| stats count by index source sourcetype
| sort index source
```

## Evidence handling

When adding screenshots:
- Capture them from the real Splunk instance.
- Keep the time range and search query visible where possible.
- Remove credentials, tokens, unrelated personal data, and sensitive identifiers.
- Use descriptive filenames, for example `01-windows-event-ingestion.png` or `05-zeek-dns-fields.png`.

Do not add generated or illustrative screenshots as if they were real telemetry evidence.

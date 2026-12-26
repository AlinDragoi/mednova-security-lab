# Chapter 02 — Backup & Recovery Report

**Date:** 26 December 2026  
**Scope:** MN-FS01 and MN-DC01  
**Overall status:** Partially validated; outstanding recovery gaps documented.

## 1. PostgreSQL — successful backup and restore validation

PostgreSQL backups were created on MN-FS01 under `C:\MedNova-Backups\PostgreSQL`.

The backup set included:
- `mednova_partner_management`
- `postgres`
- Global roles and privileges (`globals.sql`)

The custom database dump was inspected with `pg_restore --list` and restored into a temporary database named `mednova_restore_test`.

Restored row counts were checked:
| Table | Rows |
|---|---:|
| contacts | 4 |
| contract_services | 15 |
| contracts | 3 |
| organizations | 4 |
| services | 7 |
| support_cases | 5 |
| **Total** | **38** |

**Result:** PostgreSQL backup and restore validation succeeded.

## 2. File Server — backup copy completed

Source: `C:\CompanyData\Departments`  
Destination: `C:\MedNova-Backups\FileServer\Departments`

Command:
```powershell
robocopy "C:\CompanyData\Departments" "C:\MedNova-Backups\FileServer\Departments" /E /COPYALL /DCOPY:DAT /R:2 /W:2
```

Reported result:
- Directories: 7 copied
- Files: 2 copied
- Bytes: 50 copied
- Failed: 0

The copy used Robocopy's `/COPYALL` and `/DCOPY:DAT` options to preserve file data, attributes, timestamps, NTFS ACLs, ownership, and auditing information.

**Result:** Copy completed without Robocopy errors. A separate restoration test has not been performed.

## 3. Active Directory — System State backup unsuccessful

MN-DC01 has the Windows Server Backup feature installed.

The initial attempt used C: as the backup destination and was rejected because the destination volume was included in the backup.

A separate 5 GB virtual disk was subsequently attached and formatted as NTFS (E:). The command was then run:

```powershell
wbadmin start systemstatebackup -backuptarget:E: -quiet
```

The operation created a shadow copy and started processing System Writer files, but ultimately failed.

The Microsoft-Windows-Backup event data reported:
- Backup target: E:
- System State files enumerated: 250,033
- Reported System State size: 19,505,834,451 bytes
- System State result: failed
- HRESULT: `0x8078010E`
- Detailed HRESULT: `0x8078015E`

The 5 GB destination was insufficient for the reported System State dataset. No successful Active Directory System State backup was created, and no restore test was performed.

**Result:** Active Directory recovery remains unvalidated. This is a known limitation, not a completed backup.

## 4. Recovery posture at Chapter 02 close

| Workload | Backup result | Restore validation |
|---|---|---|
| PostgreSQL | Completed | Successful |
| File Server data | Copy completed, 0 Robocopy failures | Not performed |
| Active Directory System State | Failed | Not performed |

## 5. Follow-up

- Plan a supported Active Directory backup destination with sufficient capacity when recovery testing becomes a priority.
- Perform a File Server restore test to a separate test path.
- Maintain pfSense and Zeek configuration exports.
- Define retention and recovery objectives before production-like adversarial testing.

**Conclusion:** PostgreSQL recovery was validated. File Server data was copied successfully but not restored in a test. Active Directory System State backup failed and remains an explicit recovery gap.

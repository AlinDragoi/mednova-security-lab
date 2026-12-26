# Chapter 01 — Identity & Endpoint Security

**Status:** Completed  
**Domain:** `mednova.test`  
**Environment:** Windows Server 2025 · Windows 11 Enterprise · VMware Workstation

## Environment

| System | Role | Address |
|---|---|---|
| MN-DC01 | Active Directory Domain Services and DNS | 10.10.10.10 |
| MN-CLIENT01 | Domain-joined Windows 11 Enterprise workstation | DHCP |

The workstation is located in `mednova.test/MedNova/Workstations/Desktops`.

## Implemented Controls

- Active Directory domain, organizational units, users, and security groups.
- Domain password policy: minimum 13 characters, complexity enabled, history 24, maximum age 42 days.
- Account lockout policy: threshold 10 attempts, duration 15 minutes.
- `GPO-Workstations-Baseline` configures Windows Defender Firewall for Domain, Private, and Public profiles: firewall enabled, inbound connections blocked, outbound connections allowed, and dropped-packet logging enabled.

## Validation

The [GPMC report](./Reports/MedNova-GPO-Report.html) is a computer Resultant Set of Policy report for `MEDNOVA\\MN-CLIENT01`, generated on 10 December 2026. It records a successful policy refresh with no errors and shows `Default Domain Policy` and `GPO-Workstations-Baseline` as applied GPOs.

- [Architecture diagram](./Architecture/)
- [Firewall inbound-block evidence](./Evidence/)

**Report scope:** the GPMC HTML file documents the effective computer policy on MN-CLIENT01. It is not a full export of every GPO or every domain computer.

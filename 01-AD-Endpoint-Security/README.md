# Chapter 01 — Identity & Endpoint Security

**Status:** Complete  
**Domain:** `mednova.test`  
**Environment:** Windows Server 2025 · Windows 11 Enterprise · VMware Workstation

## Environment

| System | Role | Address |
|---|---|---|
| MN-DC01 | Active Directory Domain Services and DNS | 10.10.10.10 |
| MN-CLIENT01 | Domain-joined Windows 11 Enterprise workstation | DHCP |

The workstation is located in `mednova.test/MedNova/Workstations/Desktops`.

## What was configured

- Active Directory domain, organizational units, users and security groups.
- Domain password policy: minimum 13 characters, complexity enabled, history 24 and maximum age 42 days.
- Account lockout policy: 10 failed attempts, with a 15-minute lockout.
- `GPO-Workstations-Baseline` enables Windows Defender Firewall for Domain, Private and Public profiles, blocks inbound connections, allows outbound connections and enables dropped-packet logging.

## Validation

The [GPMC report](./Reports/MedNova-GPO-Report.html) is the computer Resultant Set of Policy report for `MEDNOVA\\MN-CLIENT01`, generated on 10 December 2026. It records a successful policy refresh and shows `Default Domain Policy` and `GPO-Workstations-Baseline` as applied.

The GPMC report and firewall screenshot date from 10 December 2026, before the lab moved from its earlier `192.168.177.x` network to the current `VMnet2` network. Addresses such as `192.168.177.10` and `192.168.177.130` in those older artifacts are historical, not the current configuration. The current addressing is shown in the [Chapter 02 architecture](../02-On-Premises-Enterprise-Operations/Architecture/).

- [Architecture diagram](./Architecture/)
- [Firewall evidence](./Evidence/)

The GPMC report describes the effective computer policy on MN-CLIENT01. It is not a domain-wide export of every GPO or every computer.

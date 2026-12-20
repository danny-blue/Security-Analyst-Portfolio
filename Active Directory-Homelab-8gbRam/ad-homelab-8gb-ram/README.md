# Active Directory Home Lab (8GB RAM Constraint)

A Windows Server 2025 Active Directory lab built entirely on an 8GB RAM laptop, redesigned around that hardware constraint instead of assuming unlimited resources.

## Architecture

| VM | Role | RAM | CPU |
|---|---|---|---|
| Windows Server 2025 Core (DC1) | Domain controller | 2048 MB | 1 |
| Windows 11 Pro | Domain-joined client | 3072 MB | 1 |

All VMs run on VirtualBox's Internal Network ("Active Directory Network"), keeping the lab isolated from the host network by default.

## Labs

1. [DC Build (Server Core)](./01-dc-build/)
2. [Windows 11 Domain Join](./02-domain-join/)
3. [GPO Logon Banner](./03-gpo-logon-banner/)
4. [RSAT and User Management](./04-rsat-user-management/)
5. [Lockout Policy and Log Investigation](./05-lockout-policy-investigation/)

## Skills Demonstrated

- Active Directory Domain Services deployment and administration
- Server Core (CLI-only) server management
- Group Policy configuration and enforcement
- Windows Security event log analysis (Event IDs 4625, 4740)
- Incident timeline reconstruction

## Full Report

See [Home Lab Report - AD Domain Controller Build](./Home%20Lab%20Report%20-%20AD%20Domain%20Controller%20Build.pdf) for the consolidated write-up with all evidence and the Statement of Purpose paragraph.

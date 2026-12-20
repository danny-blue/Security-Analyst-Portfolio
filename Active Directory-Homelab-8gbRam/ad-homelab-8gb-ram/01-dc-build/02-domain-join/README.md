# Lab 2: Windows 11 Domain Join

Joined a Windows 11 Pro VM to the `lab.local` domain to validate client-to-domain-controller connectivity and authentication.

## Steps Performed

1. Set the Windows 11 VM's network adapter to the same Internal Network as DC1, with 3072 MB RAM allocated.
2. Configured a static IP (`192.168.10.20/24`) and pointed its DNS at the domain controller (`192.168.10.10`).
3. Verified connectivity:

```powershell
ping 192.168.10.10
nslookup lab.local
```

4. Joined the domain through System Properties (`sysdm.cpl`), authenticating as `LAB\Administrator`.
5. Signed in as the domain user `LAB\tuser` and confirmed domain membership:

```powershell
Get-CimInstance Win32_ComputerSystem | Select Name, Domain, PartOfDomain
```

Confirmed `PartOfDomain: True` and `Domain: lab.local`. The machine also appeared under Computers in Active Directory Users and Computers on DC1.

## Outcome

A domain-joined client authenticating against the Core domain controller, demonstrating centralized identity management across machines.

## Evidence

Screenshots in `../screenshots/02-domain-join/` — ping/nslookup results, domain join confirmation, `PartOfDomain: True` output.

# Lab 3: Group Policy Logon Banner

Deployed a centrally-enforced security control (a legal logon banner) from the domain controller to every domain-joined machine, without touching the client directly.

## Steps Performed (PowerShell, on DC1)

```powershell
New-GPO -Name "Logon Banner"
Set-GPRegistryValue -Name "Logon Banner" -Key "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" -ValueName legalnoticecaption -Type String -Value "Authorized Use Only"
Set-GPRegistryValue -Name "Logon Banner" -Key "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" -ValueName legalnoticetext -Type String -Value "This system is for authorized users only. Activity may be monitored."
New-GPLink -Name "Logon Banner" -Target "DC=lab,DC=local"
```

On the Windows 11 client, `gpupdate /force` applied the policy immediately rather than waiting for the default refresh interval. After a restart, the banner displayed before the sign-in screen, confirming the policy had propagated from DC1 to the client with no configuration performed on the client itself.

## Why It Matters

This is the core principle behind Group Policy: a single setting, written once at the domain level, applies automatically to every joined machine. Security standards such as NIST, ISO 27001 and PCI DSS expect a logon banner of this kind, both as a legal notice and as a basis for monitoring consent.

## Outcome

Demonstrated centralized security policy enforcement at scale from a single domain controller.

## Evidence

Screenshots in `../screenshots/03-gpo-logon-banner/` — GPO creation output, the logon banner displayed on Windows 11.

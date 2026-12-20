# Lab 1: Server Core Domain Controller Build

Built a Windows Server 2025 domain controller using the Server Core (no GUI) installation option, administered entirely through SConfig and PowerShell.

## Steps Performed

1. Installed Windows Server 2025 Standard Evaluation, choosing the edition without Desktop Experience (Server Core).
2. Configured the server through SConfig and PowerShell: renamed it to `DC1`, set a static IP of `192.168.10.10/24` on the Internal Network adapter, and pointed its DNS at itself (`127.0.0.1`).
3. Installed the Active Directory Domain Services role:

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

4. Promoted the server to the first domain controller of a new forest:

```powershell
Install-ADDSForest -DomainName "lab.local"
```

5. Verified the domain:

```powershell
Get-ADDomain
```

Confirmed `DNSRoot: lab.local`, `NetBIOSName: LAB`, and `DomainMode: Windows2025Domain`.

6. Created an organizational unit and a test user to validate directory operations:

```powershell
New-ADOrganizationalUnit -Name "LabUsers" -Path "DC=lab,DC=local"
New-ADUser -Name "Test User" -SamAccountName tuser -UserPrincipalName tuser@lab.local -Path "OU=LabUsers,DC=lab,DC=local" -Enabled $true
```

## Outcome

A fully functional Active Directory domain controller running on 2GB of RAM, managed entirely through the command line, with no graphical shell installed.

## Evidence

Screenshots in `../screenshots/01-dc-build/` — SConfig setup, `Get-ADDomain` output, OU and user creation.

# Lab 5: Account Lockout Policy and Incident Investigation

Configured, deliberately triggered, and then investigated an account lockout control — covering policy configuration, detection, and log-based analysis in a single exercise.

## Policy Configuration (Default Domain Policy, Account Policies)

- Minimum password length: 12 characters
- Account lockout threshold: 5 invalid logon attempts

## Trigger and Detection

Signed in as `LAB\tuser` on Windows 11 with a deliberately wrong password 5 times. On the 5th attempt, Windows displayed an account-lockout message, confirming the policy was enforced.

## Log Investigation — Event Viewer, Windows 11 (client-side failures)

Filtered the Security log for Event ID 4625 (failed logon). Found 9 failed-logon events, five of which were clustered within a 20-second window (4:52:56 PM – 4:53:16 PM, about 5 seconds apart), matching the deliberate test and the lockout threshold.

## Log Investigation — PowerShell, DC1 (lockout event)

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4740} -MaxEvents 1 | fl TimeCreated,Message
```

Returned Event ID 4740 (account lockout) timestamped 4:53:16 PM — the same second as the fifth failed-logon event — naming `Account Name: tuser` and `Caller Computer Name: DESKTOP-19ANM4C` (the Windows 11 VM).

## Incident Timeline

| Time | Event | Source |
|---|---|---|
| 4:52:56 – 4:53:16 PM | 5 failed logons (Event ID 4625) for `tuser` | DESKTOP-19ANM4C |
| 4:53:16 PM | Account lockout (Event ID 4740) for `tuser` | DC1 |
| (following) | Administrator unlocked the account via Active Directory Users and Computers | DC1 |

## Analysis

The evenly spaced, rapid failures from a single source machine are consistent with password-guessing behavior; the lockout policy stopped further attempts at the fifth failure, exactly as configured. Event ID 4625 is logged on the machine where the logon was attempted, while Event ID 4740 is logged on the domain controller, so a complete investigation requires correlating both sources.

**Recommended improvements identified during the exercise:** alerting on repeated 4625 events rather than relying on manual log review, and periodic review of the lockout threshold and duration against organizational risk tolerance.

## Outcome

Built and tested a brute-force mitigation control, then reconstructed the attack-to-lockout timeline using Windows Security event logs — directly exercising detection, analysis, and incident investigation skills.

## Evidence

Screenshots in `../screenshots/05-lockout-policy-investigation/` — lockout policy settings, the lockout message, the filtered Event ID 4625 list, the Event ID 4740 detail.

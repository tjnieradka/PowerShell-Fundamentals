# Common Event IDs

> Status: Draft — lab exercises pending verification.

## 1. Overview

Recognize a small set of events relevant to workstation support and security auditing.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Use an elevated session for Security log access.

## 2. Key Concepts

| Channel | Provider | ID | Typical meaning |
|---|---|---|---|
| System | Microsoft-Windows-Kernel-Power | 41 | Restart without a clean shutdown |
| System | EventLog | 6008 | Previous shutdown was unexpected |
| System | Service Control Manager | 7000 | Service failed to start |
| System | Service Control Manager | 7036 | Service entered a new state |
| Application | Application Error | 1000 | Application fault |
| Security | Microsoft-Windows-Security-Auditing | 4624 | Successful logon |
| Security | Microsoft-Windows-Security-Auditing | 4625 | Failed logon |
| Security | Microsoft-Windows-Security-Auditing | 4740 | Account locked out (typically investigate on a DC for domain accounts) |

Event 41 indicates an unclean restart, not its root cause. Logon events can include service and network activity, not just interactive sign-ins.

## 3. Common Commands

| Command or component | Purpose |
|---|---|
| `Get-WinEvent` | Retrieve selected events |
| `Select-Object` | Choose diagnostic fields |

## 4. Hands-on Exercises

### 4.1 Review shutdown and service events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    Id = 41, 6008, 7000, 7036
    StartTime = (Get-Date).AddDays(-30)
} -MaxEvents 20 |
    Select-Object TimeCreated, Id, ProviderName, LevelDisplayName
```

**Output interpretation:** Verify the provider against the reference table. Inspect messages for the event relevant to the reported issue.

**Screenshot to capture:** `03-01-Common-System-Events.png` — show the command and relevant output.

<!-- Add after capture: ![Review shutdown and service events](../Images/04-Event-Logs-and-Troubleshooting/03-01-Common-System-Events.png) -->

### 4.2 Review authentication events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    ProviderName = 'Microsoft-Windows-Security-Auditing'
    Id = 4624, 4625
    StartTime = (Get-Date).AddDays(-7)
} -MaxEvents 15 |
    Select-Object TimeCreated, Id, LevelDisplayName, ProviderName
```

**Output interpretation:** Successful and failed logons depend on audit policy and retained history. Do not deliberately fail logons or lock accounts to populate the screenshot.

**Screenshot to capture:** `03-02-Authentication-Events.png` — show the command and relevant output.

<!-- Add after capture: ![Review authentication events](../Images/04-Event-Logs-and-Troubleshooting/03-02-Authentication-Events.png) -->

## 5. Command Anatomy

| Command or component | Purpose |
|---|---|
| `Id = 4624, 4625` | Match either event ID |
| `ProviderName` | Restrict to the security auditing provider |
| `-MaxEvents 15` | Return a small recent sample |

## 6. Practical Considerations

If no events match, extend the date range or document the absence. Security messages may reveal account names, SIDs and network details; keep them private. Domain account lockouts are best investigated later in the AD section.

## 7. Key Takeaways

Remember provider plus ID, and correlate events by time rather than treating an ID as a diagnosis.

## 8. References

- [Get-WinEvent](https://learn.microsoft.com/powershell/module/microsoft.powershell.diagnostics/get-winevent)
- [Event 4624](https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4624)
- [Event 4625](https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4625)

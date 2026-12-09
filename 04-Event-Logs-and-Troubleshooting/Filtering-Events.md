# Filtering Events

> Status: Draft — lab exercises pending verification.

## 1. Overview

Narrow large event logs to a relevant troubleshooting time window.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Use an elevated session for Security log access.

## 2. Key Concepts

FilterHashtable applies criteria at the event query source. Common levels are 1 (Critical), 2 (Error), 3 (Warning), 4 (Information), 5 (Verbose). Security audit success/failure is represented by audit keywords, not these severity levels.

## 3. Common Commands

| Command or component | Purpose |
|---|---|
| `-FilterHashtable` | Filter by channel, time, ID, provider or level |
| `Where-Object` | Apply additional object-based filtering |
| `Group-Object` | Summarize matching records |

## 4. Hands-on Exercises

### 4.1 Find recent system errors and warnings

```powershell
$filter = @{
    LogName = 'System'
    StartTime = (Get-Date).AddDays(-7)
    Level = 1, 2, 3
}
Get-WinEvent -FilterHashtable $filter -MaxEvents 20 |
    Select-Object TimeCreated, Id, LevelDisplayName, ProviderName |
    Format-Table -AutoSize
```

**Output interpretation:** Review recent critical, error and warning events. This is a capped sample, not a complete incident count.

**Screenshot to capture:** `02-01-Recent-System-Errors.png` — show the command and relevant output.

<!-- Add after capture: ![Find recent system errors and warnings](../Images/04-Event-Logs-and-Troubleshooting/02-01-Recent-System-Errors.png) -->

### 4.2 Summarize service-related events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Service Control Manager'
    StartTime = (Get-Date).AddDays(-7)
} | Group-Object Id | Sort-Object Count -Descending |
    Select-Object Count, Name
```

**Output interpretation:** Name contains the grouped event ID. Counts describe retained matching records within the time window, not necessarily distinct incidents.

**Screenshot to capture:** `02-02-Service-Event-Summary.png` — show the command and relevant output.

<!-- Add after capture: ![Summarize service-related events](../Images/04-Event-Logs-and-Troubleshooting/02-02-Service-Event-Summary.png) -->

## 5. Command Anatomy

| Command or component | Purpose |
|---|---|
| `@{ }` | Hashtable containing query criteria |
| `Level = 1, 2, 3` | Match any of the listed levels |
| `(Get-Date).AddDays(-7)` | Calculate a timestamp seven days ago |
| `Group-Object Id` | Group events sharing an ID |

## 6. Practical Considerations

If no records match, Get-WinEvent can report a no-matching-events error. Extend the time window or remove a filter; do not generate faults. Investigate access errors separately. Prefer source filtering over retrieving entire logs.

## 7. Key Takeaways

Filter early; group or select later. Read individual messages before drawing conclusions.

## 8. References

- [Get-WinEvent](https://learn.microsoft.com/powershell/module/microsoft.powershell.diagnostics/get-winevent)
- [Group-Object](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/group-object)

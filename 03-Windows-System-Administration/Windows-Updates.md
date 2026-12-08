# Windows Updates

> Status: Draft — lab exercises pending verification.

## 1. Overview

Review installed hotfixes and recent Windows Update activity when investigating patch-related problems.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 as the baseline. PowerShell 7 on Windows may also be used where the cmdlets are available. Start in `C:\PSLab`.

## 2. Key Concepts

Get-HotFix reports a subset of installed updates through Win32_QuickFixEngineering; it is not a complete update history. Windows Update operational events provide diagnostic context.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-HotFix` | List reported installed hotfixes |
| `Get-WinEvent` | Query update events |
| `Get-WindowsUpdateLog` | Convert update ETL traces to a readable log |

## 4. Hands-on Exercises

### 4.1 Review recently installed hotfixes

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending |
    Select-Object -First 10 HotFixID, Description, InstalledOn
```

**Output interpretation:** Review KB identifiers and installation dates. Missing or blank dates are possible. Compare with Settings > Windows Update > Update history.

**Screenshot to capture:** `04-01-Installed-Hotfixes.png` — show the command and relevant output.

<!-- Add after capture: ![Review recently installed hotfixes](../Images/03-Windows-System-Administration/04-01-Installed-Hotfixes.png) -->

### 4.2 Review recent Windows Update events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-WindowsUpdateClient/Operational'
    StartTime = (Get-Date).AddDays(-7)
} -MaxEvents 20 | Select-Object TimeCreated, Id, LevelDisplayName, Message
```

**Output interpretation:** Inspect event messages for installation success or failure. If no events match, extend the time range; no matches do not prove updates are healthy.

**Screenshot to capture:** `04-02-Windows-Update-Events.png` — show the command and relevant output.

<!-- Add after capture: ![Review recent Windows Update events](../Images/03-Windows-System-Administration/04-02-Windows-Update-Events.png) -->

### 4.3 Generate a readable update log (optional)

```powershell
Get-WindowsUpdateLog -LogPath C:\PSLab\WindowsUpdate.log
```

**Output interpretation:** Creates a diagnostic snapshot from ETL traces; it is not a live log. Use elevated Windows PowerShell 5.1 if needed.

## 5. Command Anatomy

| Component | Meaning |
|---|---|
| `-FilterHashtable` | Supply event query criteria at the source |
| `StartTime` | Limit events to a time window |
| `-MaxEvents 20` | Limit the number of returned events |

## 6. Practical Considerations

No updates are installed or removed by these exercises. Review logs for personal information before sharing. Use Windows PowerShell 5.1 for Windows-specific modules if unavailable in PowerShell 7.

## 7. Key Takeaways

Combine hotfix inventory with event history; neither alone proves full patch compliance.

## 8. References

- [Get-HotFix](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-hotfix)
- [Get-WinEvent](https://learn.microsoft.com/powershell/module/microsoft.powershell.diagnostics/get-winevent)
- [Get-WindowsUpdateLog](https://learn.microsoft.com/powershell/module/windowsupdate/get-windowsupdatelog)
- [Calculated Properties](../02-Objects-and-Pipelines/Calculated-Properties.md)

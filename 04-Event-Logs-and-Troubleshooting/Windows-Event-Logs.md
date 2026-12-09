# Windows Event Logs

> Status: Draft — lab exercises pending verification.

## 1. Overview

Discover event channels and inspect recent events during workstation troubleshooting.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Use an elevated session for Security log access.

## 2. Key Concepts

| Log | Typical content |
|---|---|
| System | Drivers, services, shutdowns and operating system activity |
| Application | Application errors and diagnostic messages |
| Security | Audited authentication and security activity |
| Applications and Services Logs | Component-specific operational and diagnostic channels |

Events contain a timestamp, provider, ID, severity and message. Event IDs are meaningful in the context of their provider and channel.

## 3. Common Commands

| Command or component | Purpose |
|---|---|
| `Get-WinEvent -ListLog` | Discover available channels |
| `Get-WinEvent -LogName` | Retrieve event records |
| `Format-List` | Inspect detailed event properties |

## 4. Hands-on Exercises

### 4.1 Discover core logs

```powershell
Get-WinEvent -ListLog System, Application, Security |
    Select-Object LogName, IsEnabled, RecordCount, LogMode
```

**Output interpretation:** RecordCount is the number of retained records, not the lifetime event count. LogMode describes retention behaviour.

![Discover core logs](../Images/04-Event-Logs-and-Troubleshooting/01-01-Event-Log-Inventory.png)

### 4.2 Inspect recent system events

```powershell
Get-WinEvent -LogName System -MaxEvents 10 |
    Select-Object TimeCreated, Id, LevelDisplayName, ProviderName |
    Format-Table -AutoSize

Get-WinEvent -LogName System -MaxEvents 1 |
    Format-List TimeCreated, Id, ProviderName, LevelDisplayName, Message
```

**Output interpretation:** The first query provides a summary; the second shows the full message of the newest event at query time.

**Observed lab results:**
The detailed event query returned DNS Client Event ID 8015, indicating that the workstation was unable to register its DNS resource records because the update request timed out. This example demonstrates how the Message property provides additional diagnostic information, including affected network interfaces, DNS server addresses, possible causes and suggested remediation steps. The event was captured from an isolated Windows 11 virtual machine used for administrative and troubleshooting exercises.

![Inspect recent system events](../Images/04-Event-Logs-and-Troubleshooting/01-02-System-Event-Details.png)

## 5. Command Anatomy

| Command or component | Purpose |
|---|---|
| `-LogName System` | Select the System channel |
| `-MaxEvents 10` | Limit the result to ten records; newest first by default |
| `ProviderName` | Identify the event source |
| `Format-List` | Display selected properties vertically |

## 6. Practical Considerations

Do not clear logs or change retention settings. Security events may contain account names and addresses. Review screenshots before publishing.

## 7. Key Takeaways

Start with the appropriate channel, then inspect provider, timestamp and message.

## 8. References

- [Get-WinEvent](https://learn.microsoft.com/powershell/module/microsoft.powershell.diagnostics/get-winevent)

# PowerShell Logging

> Status: Draft — lab exercises pending verification.

## 1. Overview

Record administrative activity and produce a simple timestamped diagnostic log.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Use an elevated session for Security log access.

## 2. Key Concepts

Transcription records session activity and console output. PowerShell operational events are separate from transcripts; script block logging (4104) and module logging (4103) depend on configuration and activity. A custom text log records only what the script explicitly writes.

## 3. Common Commands

| Command or component | Purpose |
|---|---|
| `Start-Transcript / Stop-Transcript` | Record a session |
| `Add-Content` | Append text to a file |
| `Get-WinEvent` | Inspect PowerShell operational events |

## 4. Hands-on Exercises

### 4.1 Capture a short diagnostic transcript

```powershell
$transcript = 'C:\PSLab\Support-Transcript.txt'
Start-Transcript -Path $transcript -Append
Get-Date
Get-Service -Name Spooler
Stop-Transcript
Get-Content -LiteralPath $transcript -Tail 15
```

**Output interpretation:** Review the recorded commands and output. Append preserves earlier transcript content. If a transcript is already active, use a separate session or finish it first.

**Screenshot to capture:** `05-01-Support-Transcript.png` — show the command and relevant output.

<!-- Add after capture: ![Capture a short diagnostic transcript](../Images/04-Event-Logs-and-Troubleshooting/05-01-Support-Transcript.png) -->

### 4.2 Write a timestamped support log

```powershell
$logPath = 'C:\PSLab\Support.log'
$service = Get-Service -Name Spooler
$message = '{0:yyyy-MM-dd HH:mm:ss} [INFO] {1}: {2}' -f (Get-Date), $service.Name, $service.Status
Add-Content -LiteralPath $logPath -Value $message -Encoding UTF8
Get-Content -LiteralPath $logPath -Tail 5
```

**Output interpretation:** Each successful run appends a timestamped service status entry. INFO is a label chosen by the script, not an event log severity.

**Screenshot to capture:** `05-02-Timestamped-Support-Log.png` — show the command and relevant output.

<!-- Add after capture: ![Write a timestamped support log](../Images/04-Event-Logs-and-Troubleshooting/05-02-Timestamped-Support-Log.png) -->

### 4.3 Inspect PowerShell operational events (optional)

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-PowerShell/Operational' -MaxEvents 10 |
    Select-Object TimeCreated, Id, LevelDisplayName, ProviderName
```

**Output interpretation:** Review available events. The absence of 4103 or 4104 does not establish that PowerShell was unused. No policy changes are required.

## 5. Command Anatomy

| Command or component | Purpose |
|---|---|
| `-Append` | Preserve existing transcript and append new activity |
| `-f` | Format operator: substitute values into numbered placeholders |
| `{0:yyyy-MM-dd HH:mm:ss}` | Format the first value as a timestamp |
| `$service.Status` | Read the current service status |
| `Add-Content` | Append the generated message to the file |

## 6. Practical Considerations

Transcripts may contain usernames, machine names, commands and secrets. Review before publishing; redact or crop screenshots. Do not enable logging policies or change the registry in this exercise. These examples create or append only lab files; they do not restart services.

## 7. Key Takeaways

Use transcripts for session evidence, operational events for configured auditing and custom logs for script-specific diagnostics.

## 8. References

- [Start-Transcript](https://learn.microsoft.com/powershell/module/microsoft.powershell.host/start-transcript)
- [Add-Content](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/add-content)
- [about_Logging_Windows](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_logging_windows)
- [Execution Policy and Transcripts](../01-PowerShell-Environment/Execution-Policy-and-Transcripts.md)

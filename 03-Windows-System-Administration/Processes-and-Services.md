# Processes and Services

> Status: Draft — lab exercises pending verification.

## 1. Overview

Investigate slow applications and Windows services without immediately terminating processes or restarting services.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 as the baseline. PowerShell 7 on Windows may also be used where the cmdlets are available. Start in `C:\PSLab`.

## 2. Key Concepts

A process is a running program instance; a service is managed by the Service Control Manager. CPU from Get-Process is cumulative processor time in seconds, not current CPU percentage. WorkingSet64 includes resident shared pages.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-Process` | Inspect running processes |
| `Get-Service` | Inspect service state |
| `Get-CimInstance` | Inspect service configuration |
| `Restart-Service` | Restart a service when authorized |

## 4. Hands-on Exercises

### 4.1 Identify processes with large working sets

```powershell
Get-Process | Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 Name, Id, CPU,
        @{Name='MemoryMiB'; Expression={[math]::Round($_.WorkingSet64 / 1MB, 2)}}
```

**Output interpretation:** Use the PID to distinguish instances. A large working set or cumulative CPU time is a clue, not proof of a fault.

**Screenshot to capture:** `02-01-Process-Resources.png` — show the command and relevant output.

<!-- Add after capture: ![Identify processes with large working sets](../Images/03-Windows-System-Administration/02-01-Process-Resources.png) -->

### 4.2 Investigate the Print Spooler

```powershell
Get-Service -Name Spooler | Select-Object Name, Status, StartType
Get-Service -Name Spooler -RequiredServices
Get-CimInstance Win32_Service -Filter "Name='Spooler'" |
    Select-Object Name, State, StartMode, ProcessId, ExitCode
```

**Output interpretation:** Compare current state, configured startup mode and dependencies. A stopped service may be intentional.

**Screenshot to capture:** `02-02-Service-Diagnostics.png` — show the command and relevant output.

<!-- Add after capture: ![Investigate the Print Spooler](../Images/03-Windows-System-Administration/02-02-Service-Diagnostics.png) -->

### 4.3 Preview a service restart (optional)

```powershell
Restart-Service -Name Spooler -WhatIf
```

**Output interpretation:** Preview only; no service restart occurs. An actual restart requires authorization and may interrupt printing.

## 5. Command Anatomy

| Component | Meaning |
|---|---|
| `-RequiredServices` | List services required by the selected service |
| `Win32_Service` | CIM class exposing service configuration |
| `-WhatIf` | Preview a supported state-changing operation |

## 6. Practical Considerations

Use Task Manager or sampled performance counters for current CPU utilization. Do not restart critical services or kill processes merely because they appear at the top of a report. Actual service changes require appropriate permissions.

## 7. Key Takeaways

Identify the process or service, inspect its state and dependencies, and verify symptoms before remediation.

## 8. References

- [Get-Process](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-process)
- [Get-Service](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-service)
- [Restart-Service](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/restart-service)
- [Calculated Properties](../02-Objects-and-Pipelines/Calculated-Properties.md)

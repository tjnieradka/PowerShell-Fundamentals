# One to Many Administration

## Overview

Invoke-Command runs a script block on multiple computers and returns results to the caller. Start with read-only inventory operations.

## Lab environment

Examples target Windows PowerShell 5.1 on Windows 11 or Windows Server 2022. Run from a local PowerShell session unless otherwise indicated. Use authorized lab systems only.

## 1. Collect inventory

```powershell
$computers = "VANEC1-W2022", "VANDC1-W2022"
Invoke-Command -ComputerName $computers -ScriptBlock {
    Get-CimInstance Win32_OperatingSystem |
        Select-Object Caption, LastBootUpTime
} | Select-Object PSComputerName, Caption, LastBootUpTime
```

PSComputerName identifies the source of each returned object. Both targets require working remoting.

## 2. Pass a local variable

```powershell
$service = "WinRM"
Invoke-Command -ComputerName $computers -ScriptBlock {
    Get-Service -Name $using:service
} -ThrottleLimit 2
```

Using scope passes a local value into the remote script block. ThrottleLimit limits concurrent connections.

## Practical exercise

Capture results from both servers. Explain that returned remote objects are generally deserialized and may lack original methods.

## Lab evidence

_Add your own screenshot and observations after running the exercise._

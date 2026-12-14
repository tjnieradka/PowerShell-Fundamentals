# Interactive Remote Sessions

## Overview

Interactive sessions allow commands to run on a remote computer as though entered locally.

## Lab environment

Examples target Windows PowerShell 5.1 on Windows 11 or Windows Server 2022. Run from a local PowerShell session unless otherwise indicated. Use authorized lab systems only.

## 1. Open a session

```powershell
Enter-PSSession -ComputerName VANEC1-W2022
```

Uses the current credentials by default. The prompt identifies the remote host.

## 2. Inspect the remote system

```powershell
hostname
Get-Service -Name WinRM
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, LastBootUpTime
```

These commands execute on the remote host.

## 3. Exit and manage persistent sessions

```powershell
Exit-PSSession
$s = New-PSSession -ComputerName VANEC1-W2022
Invoke-Command -Session $s -ScriptBlock { hostname }
Remove-PSSession -Session $s
```

A persistent session can be reused; remove it when finished.

## Practical exercise

Capture the remote prompt and hostname, then show the return to the local prompt.

## Lab evidence

_Add your own screenshot and observations after running the exercise._

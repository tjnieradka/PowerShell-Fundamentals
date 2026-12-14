# WinRM and Remoting Setup

## Overview

PowerShell remoting uses WS-Management (WinRM) on Windows. In a domain, Kerberos normally authenticates connections using hostnames. Run setup locally on the target in an elevated Windows PowerShell session.

## Lab environment

Examples target Windows PowerShell 5.1 on Windows 11 or Windows Server 2022. Run from a local PowerShell session unless otherwise indicated. Use authorized lab systems only.

## 1. Inspect the target configuration

```powershell
Get-Service WinRM
winrm enumerate winrm/config/listener
Get-NetConnectionProfile
```

Check the service, listeners and network profile before changing settings.

## 2. Enable remoting on the target

```powershell
Enable-PSRemoting -Force
```

Starts/configures WinRM, creates listeners and enables applicable firewall rules. Use only on authorized lab machines.

## 3. Test from the client

```powershell
Test-WSMan VANEC1-W2022
Test-NetConnection VANEC1-W2022 -Port 5985
```

TCP 5985 is the default HTTP listener. Kerberos-authenticated remoting encrypts message content even over HTTP; HTTPS uses 5986 when configured.

## Practical exercise

Capture successful Test-WSMan output from VANCL01-W11. Avoid broad TrustedHosts entries or disabling the firewall.

## Lab evidence

_Add your own screenshot and observations after running the exercise._

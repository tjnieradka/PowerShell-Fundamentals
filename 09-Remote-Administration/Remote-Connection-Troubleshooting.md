# Remote Connection Troubleshooting

## Overview

Troubleshoot name resolution, connectivity, WinRM and authentication in that order.

## Lab environment

Examples target Windows PowerShell 5.1 on Windows 11 or Windows Server 2022. Run from a local PowerShell session unless otherwise indicated. Use authorized lab systems only.

## 1. Check DNS and TCP

```powershell
Resolve-DnsName VANEC1-W2022
Test-NetConnection VANEC1-W2022 -Port 5985
Test-WSMan VANEC1-W2022
```

A successful ping alone does not establish that WinRM is reachable.

## 2. Inspect target locally

```powershell
Get-Service WinRM
winrm enumerate winrm/config/listener
Get-NetFirewallRule -Name "WINRM*" | Select-Object Name, Enabled, Profile
```

Check whether a listener and appropriate firewall rules exist.

## 3. Check domain authentication

```powershell
whoami
klist
Test-ComputerSecureChannel -Verbose
```

Run the secure-channel test on a domain member, not a domain controller. Use hostnames rather than IP addresses for normal Kerberos authentication.

## 4. Review event logs

```powershell
Get-WinEvent -LogName Microsoft-Windows-WinRM/Operational -MaxEvents 10
```

Inspect recent errors on the relevant machine. Access may require elevation.

## Practical exercise

Document a failed connection and the diagnostic sequence without deliberately weakening security. A second-hop access failure is distinct from an initial connection failure.

## Lab evidence

_Add your own screenshot and observations after running the exercise._

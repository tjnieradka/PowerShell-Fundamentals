# Windows Administration Cheatsheet

## 1. Overview

Task-oriented reference for Windows workstation and infrastructure support. Examples target Windows PowerShell 5.1.

## 2. System, Processes and Services

| Administrative task | Command | Notes |
| --- | --- | --- |
| System details | `Get-ComputerInfo` | Broad system inventory |
| OS version | `Get-CimInstance Win32_OperatingSystem \| Select-Object Caption, Version, LastBootUpTime` | OS and boot time |
| Inspect processes | `Get-Process \| Sort-Object CPU -Descending \| Select-Object -First 10` | CPU is cumulative time |
| Inspect service | `Get-Service -Name Spooler` | Current state |
| Restart print spooler | `Restart-Service -Name Spooler` | CHANGE: may interrupt printing; elevation required |
| Disk capacity | `Get-CimInstance Win32_LogicalDisk -Filter 'DriveType=3' \| Select-Object DeviceID, Size, FreeSpace` | Bytes |
| Installed updates | `Get-HotFix` | QFE inventory, not all updates |
| Local administrators | `Get-LocalGroupMember -SID 'S-1-5-32-544'` | Language-independent built-in group SID |

## 3. Events, Files and Registry

| Administrative task | Command | Notes |
| --- | --- | --- |
| Recent system errors | `Get-WinEvent -FilterHashtable @{LogName='System';Level=2} -MaxEvents 20` | Error level 2 |
| Recent application events | `Get-WinEvent -LogName Application -MaxEvents 20` | Newest first |
| Read log tail | `Get-Content -LiteralPath C:\PSLab\example.log -Tail 20` | Requires existing file |
| List files | `Get-ChildItem -Path C:\PSLab -File` | Current folder |
| Inspect permissions | `Get-Acl -Path C:\PSLab \| Format-List` | ACL and owner |
| Inspect registry | `Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion'` | Read-only OS information |
| Inspect SMB shares | `Get-SmbShare` | Local shares |
| Inspect SMB connections | `Get-SmbConnection` | Client connections and dialect |

## 4. Networking and Remote Administration

| Administrative task | Command | Notes |
| --- | --- | --- |
| IP configuration | `Get-NetIPConfiguration` | IP, gateway, DNS |
| Adapter status | `Get-NetAdapter` | Link state |
| DNS server addresses | `Get-DnsClientServerAddress -AddressFamily IPv4` | Configured DNS servers |
| Resolve domain controller | `Resolve-DnsName VANDC1-W2022.tntechdemo01.com` | DNS lookup |
| ICMP test | `Test-Connection VANEC1-W2022 -Count 2` | Failure does not prove offline |
| TCP port test | `Test-NetConnection VANEC1-W2022 -Port 5985` | WinRM HTTP port |
| Active TCP connections | `Get-NetTCPConnection -State Established` | Point-in-time view |
| Enabled firewall rules | `Get-NetFirewallRule -Enabled True` | Read-only |
| Test WinRM | `Test-WSMan VANEC1-W2022` | WS-Management response |
| Remote session | `Enter-PSSession -ComputerName VANEC1-W2022` | Use `Exit-PSSession` to leave |
| Remote query | `Invoke-Command -ComputerName VANEC1-W2022 -ScriptBlock { Get-Service WinRM }` | Remote execution |

## 5. Native Diagnostic Utilities

| Administrative task | Command | Notes |
| --- | --- | --- |
| Detailed IP configuration | `ipconfig /all` | Native executable |
| Trace route | `tracert VANEC1-W2022` | ICMP-based path discovery |
| Group Policy summary | `gpresult /r` | Applied policy summary |
| Current identity | `whoami /all` | User and token details |
| Time synchronization | `w32tm /query /status` | Time source and status |

## 6. Important Notes

- CHANGE identifies operations that modify state or interrupt services. Use authorized lab systems and confirm impact.
- Commands are local unless a remote target is specified. Some require elevation or optional modules.
- Avoid Win32_Product for general software inventory because querying it can trigger MSI consistency checks.

## 7. Related Documents

- [System Information](../03-Windows-System-Administration/System-Information.md)
- [Windows Event Logs](../04-Event-Logs-and-Troubleshooting/Windows-Event-Logs.md)
- [Network Configuration](../05-Network-Administration/Network-Configuration.md)
- [Remote Connection Troubleshooting](../09-Remote-Administration/Remote-Connection-Troubleshooting.md)

## 8. References

- [PowerShell documentation](https://learn.microsoft.com/en-us/powershell/)
- [Windows commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)

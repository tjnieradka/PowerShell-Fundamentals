# CIM Sessions

> Status: Draft — lab exercises pending verification.

## 1. Overview

Reuse a remote management connection to collect server information.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`.

## 2. Key Concepts

A CIM session represents a connection context, not an interactive PowerShell shell. Remote sessions default to WS-Man (normally TCP 5985 for HTTP or 5986 for HTTPS). Authentication, WinRM configuration, firewall rules and permissions must permit access. Domain Kerberos authentication normally uses a hostname rather than an IP address.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Test-WSMan` | Check WS-Man response |
| `New-CimSession` | Create a session |
| `Get-CimSession` | List sessions |
| `Get-CimInstance -CimSession` | Query remote instances |
| `Remove-CimSession` | Release session |

## 4. Hands-on Exercises

### 4.1 Check remote management and create a session

```powershell
$server = 'vanec1-w2022.tntechdemo01.com'
Test-NetConnection -ComputerName $server -Port 5985
Test-WSMan -ComputerName $server
$session = New-CimSession -ComputerName $server -ErrorAction Stop
Get-CimSession | Select-Object Id, ComputerName, Protocol
```

**Output interpretation:** Use the existing Entra sync server for read-only queries. Verify its FQDN first. A successful TCP test does not prove authorization; Test-WSMan checks the service response. If session creation fails, stop and document the error.

**Screenshot to capture:** `04-01-CIM-Session.png` — show commands and relevant output.

<!-- Add after capture: ![Check remote management and create a session](../Images/07-WMI-and-CIM/04-01-CIM-Session.png) -->

### 4.2 Query remote OS and disk capacity

```powershell
Get-CimInstance -ClassName Win32_OperatingSystem -CimSession $session |
    Select-Object PSComputerName, Caption, LastBootUpTime
Get-CimInstance -ClassName Win32_LogicalDisk -Filter "DriveType=3" -CimSession $session |
    Select-Object PSComputerName, DeviceID,
        @{Name='FreeGiB'; Expression={[math]::Round($_.FreeSpace / 1GB, 2)}}
```

**Output interpretation:** PSComputerName identifies the remote source. Reusing the session avoids creating a new connection context for each query. Capture output before cleanup.

**Screenshot to capture:** `04-02-Remote-CIM-Inventory.png` — show commands and relevant output.

<!-- Add after capture: ![Query remote OS and disk capacity](../Images/07-WMI-and-CIM/04-02-Remote-CIM-Inventory.png) -->

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `New-CimSession` | Create remote management context |
| `-ComputerName $server` | Specify the target hostname |
| `-CimSession $session` | Reuse the established session |
| `-Filter` | Restrict results on the remote provider |

## 6. Practical Considerations

Run the second exercise only if the first succeeds. Use your authorized domain account. Do not enable WinRM, change TrustedHosts, disable firewalls or modify the Entra server for this exercise. If remote access is unavailable, document the limitation. After successful session creation, clean up:

```powershell
Remove-CimSession -CimSession $session
Get-CimSession
```

No output from Get-CimSession is normal if no other sessions exist.

## 7. Key Takeaways

CIM sessions are useful for repeated remote inventory queries without interactive logon.

## 8. References

- [New-CimSession](https://learn.microsoft.com/powershell/module/cimcmdlets/new-cimsession)
- [Get-CimSession](https://learn.microsoft.com/powershell/module/cimcmdlets/get-cimsession)
- [Get-CimInstance](https://learn.microsoft.com/powershell/module/cimcmdlets/get-ciminstance)
- [Remove-CimSession](https://learn.microsoft.com/powershell/module/cimcmdlets/remove-cimsession)

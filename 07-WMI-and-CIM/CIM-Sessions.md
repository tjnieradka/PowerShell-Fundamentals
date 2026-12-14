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

**Output interpretation:**

- `RemoteAddress`: The server's hostname was successfully resolved to `192.168.10.11`.
- `RemotePort`: TCP port 5985 is the default port used by WinRM over HTTP.
- `InterfaceAlias`: Ethernet0 is the local network interface used for the connection.
- `SourceAddress`: The connection originates from the Windows 11 client at `192.168.10.100`.
- `TcpTestSucceeded: True`: Confirms that a TCP connection to the remote WinRM port can be established.
- `Test-WSMan`: Confirms that the remote WS-Management service is responding to requests.
- `ProductVendor` and `ProductVersion`: Identify the WS-Management implementation and stack version. The displayed OS version is not necessarily the actual remote operating system version.
- `Id`: Identifies the CIM session within the current PowerShell session.
- `ComputerName`: Identifies the remote computer associated with the CIM session.
- `Protocol: WSMAN`: Confirms that the CIM session uses the WS-Management protocol rather than DCOM.

The results confirm successful network connectivity, WS-Management service availability and establishment of a reusable CIM session with VANEC1-W2022.

![Check remote management and create a session](../Images/07-WMI-and-CIM/04-01-CIM-Session.png)

### 4.2 Query remote OS and disk capacity

```powershell
Get-CimInstance -ClassName Win32_OperatingSystem -CimSession $session |
    Select-Object PSComputerName, Caption, LastBootUpTime
Get-CimInstance -ClassName Win32_LogicalDisk -Filter "DriveType=3" -CimSession $session |
    Select-Object PSComputerName, DeviceID,
        @{Name='FreeGiB'; Expression={[math]::Round($_.FreeSpace / 1GB, 2)}}
```

**Output interpretation:**

- `PSComputerName`: Identifies the remote computer from which the CIM information was retrieved. This property is particularly useful when collecting inventory from multiple computers.
- `Caption`: Provides the operating system name and edition. In this lab, the remote computer runs Microsoft Windows Server 2022 Datacenter Evaluation.
- `LastBootUpTime`: Displays the most recent operating system boot time and can be used to calculate system uptime or investigate unexpected restarts.
- `DriveType=3`: Restricts the disk query to local fixed logical disks on the remote computer.
- `DeviceID`: Identifies the logical disk, in this case the C: drive.
- `FreeGiB`: A calculated property that converts available disk space from bytes to GiB and rounds the result to two decimal places.
- Both queries reuse the same CIM session stored in the `$session` variable.

The results confirm that the Windows 11 client can successfully retrieve operating system and storage information from VANEC1-W2022 without requiring an interactive logon to the remote server.

![Query remote OS and disk capacity](../Images/07-WMI-and-CIM/04-02-Remote-CIM-Inventory.png)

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

# Common Cmdlets

## 1. Overview

Quick reference for frequently used PowerShell cmdlets, organized by administrative task. Examples target Windows PowerShell 5.1 and the Windows administration lab. Parameter lists are selective, not exhaustive. Use `Get-Help` to confirm syntax, prerequisites and permissions.

## 2. Command Discovery and Help

| Cmdlet | Description | Common parameters / usage |
| --- | --- | --- |
| `Get-Command` | Discover commands and inspect syntax. | `-Name`, `-Module`, `-Syntax` |
| `Get-Help` | Retrieve command documentation. | `-Examples`, `-Detailed`, `-Full`, `-Parameter` |
| `Get-Member` | Inspect object types, properties and methods. | `-MemberType`, pipeline input |
| `Get-Module` | List loaded or available modules. | `-ListAvailable`, `-Name` |
| `Import-Module` | Load a module into the session. | `-Name`, `-Verbose` |

## 3. Objects and Pipelines

| Cmdlet | Description | Common parameters / usage |
| --- | --- | --- |
| `Where-Object` | Filter objects by a condition. | `-FilterScript`, `-eq`, `-like` |
| `Select-Object` | Select properties or a subset of objects. | `-Property`, `-First`, `-ExpandProperty`, `-Unique` |
| `Sort-Object` | Sort objects by property values. | `-Property`, `-Descending` |
| `Group-Object` | Group objects by property values. | `-Property`, `-NoElement` |
| `Measure-Object` | Count objects or calculate statistics. | `-Property`, `-Sum`, `-Average`, `-Minimum`, `-Maximum` |
| `ForEach-Object` | Perform an operation on each pipeline object. | `-Process`, `$_` |
| `Format-Table` | Display objects as a table. | `-Property`, `-AutoSize` |
| `Format-List` | Display object properties as a list. | `-Property` |

## 4. Windows Administration and Troubleshooting

| Cmdlet | Description | Common parameters / usage |
| --- | --- | --- |
| `Get-ComputerInfo` | Retrieve system and OS information. | `-Property` |
| `Get-Process` | Inspect running processes. | `-Name`, `-Id` |
| `Get-Service` | Inspect Windows services. | `-Name`, `-DisplayName` |
| `Get-CimInstance` | Query system management information. | `-ClassName`, `-Filter`, `-CimSession` |
| `Get-WinEvent` | Query Windows event logs. | `-LogName`, `-FilterHashtable`, `-MaxEvents` |
| `Get-LocalUser` | List local user accounts. | `-Name` |
| `Get-LocalGroupMember` | Inspect local group membership. | `-Group`, `-SID` |
| `Get-HotFix` | List updates exposed through the QFE inventory. | `-Id` |

## 5. Network Administration and Remoting

| Cmdlet | Description | Common parameters / usage |
| --- | --- | --- |
| `Get-NetAdapter` | Inspect network adapters. | `-Name` |
| `Get-NetIPConfiguration` | Inspect IP configuration. | `-InterfaceIndex`, `-Detailed` |
| `Resolve-DnsName` | Query DNS records. | `-Name`, `-Type`, `-Server` |
| `Test-Connection` | Test ICMP connectivity. | `-ComputerName`, `-Count`, `-Quiet` |
| `Test-NetConnection` | Test network or TCP port connectivity. | `-ComputerName`, `-Port`, `-InformationLevel` |
| `Get-NetTCPConnection` | Inspect TCP connections. | `-State`, `-LocalPort`, `-OwningProcess` |
| `Get-NetFirewallRule` | Inspect firewall rules. | `-DisplayName`, `-Enabled`, `-Direction` |
| `Test-WSMan` | Test availability of the WS-Management service. | `-ComputerName` |
| `Enter-PSSession` | Start an interactive remote session. | `-ComputerName`, `-Credential` |
| `Invoke-Command` | Execute commands on remote computers. | `-ComputerName`, `-ScriptBlock`, `-Session` |

## 6. Files, Registry and Reporting

| Cmdlet | Description | Common parameters / usage |
| --- | --- | --- |
| `Get-ChildItem` | Enumerate files, folders or registry keys. | `-Path`, `-Recurse`, `-Filter` |
| `Get-ItemProperty` | Retrieve item properties, including registry values. | `-Path`, `-Name` |
| `Get-Content` | Read file contents. | `-LiteralPath`, `-Tail`, `-Raw` |
| `Test-Path` | Check whether a path exists. | `-LiteralPath`, `-PathType` |
| `Get-Acl` | Inspect access control information. | `-Path` |
| `Export-Csv` | Export object properties to CSV. | `-Path`, `-NoTypeInformation`, `-Encoding UTF8` |
| `Import-Csv` | Import CSV rows as objects. | `-Path` |
| `ConvertTo-Html` | Convert object properties to HTML markup. | `-Title`, `-PreContent`, `-Property` |
| `ConvertTo-Json` | Serialize objects as JSON text. | `-Depth` |
| `ConvertFrom-Json` | Convert JSON text into objects. | Pipeline input |
| `Export-Clixml` / `Import-Clixml` | Save or reconstruct serialized PowerShell objects. | `-Path` |
| `Out-GridView` | Explore objects in a graphical table. | `-Title`, `-PassThru` |

## 7. Active Directory

Requires the ActiveDirectory module and appropriate directory access.

| Cmdlet | Description | Common parameters / usage |
| --- | --- | --- |
| `Get-ADUser` | Retrieve AD user accounts. | `-Identity`, `-Filter`, `-Properties`, `-SearchBase` |
| `Get-ADComputer` | Retrieve AD computer accounts. | `-Filter`, `-Properties`, `-SearchBase` |
| `Get-ADOrganizationalUnit` | Retrieve organizational units. | `-Identity`, `-Filter` |
| `Get-ADGroupMember` | Inspect group membership. | `-Identity`, `-Recursive` |
| `Search-ADAccount` | Find accounts matching a status. | `-LockedOut`, `-AccountDisabled`, `-PasswordExpired`, `-UsersOnly` |
| `Get-ADDefaultDomainPasswordPolicy` | Inspect default domain password and lockout settings. | `-Identity` |
| `Test-ComputerSecureChannel` | Test a domain member's computer secure channel. | `-Verbose`, `-Server` |

## 8. Selected Usage Examples

| Task | Example |
| --- | --- |
| Discover service cmdlet syntax | `Get-Command Get-Service -Syntax` |
| Find running services | `Get-Service \| Where-Object Status -eq 'Running'` |
| Check DNS resolution | `Resolve-DnsName VANDC1-W2022.tntechdemo01.com` |
| Test WinRM TCP connectivity | `Test-NetConnection VANEC1-W2022 -Port 5985` |
| Find locked-out domain users | `Search-ADAccount -LockedOut -UsersOnly` |
| Inspect an OU by distinguished name | `Get-ADOrganizationalUnit -Identity 'OU=PSLab,DC=tntechdemo01,DC=com'` |

## 9. Important Notes

- Parameter names and availability can differ between Windows PowerShell 5.1 and PowerShell 7.
- Operators and expressions such as `-eq` and `$_` are usage syntax, not cmdlet parameters.
- `Format-Table` and `Format-List` are display commands; export original objects instead of formatting records.
- Successful TCP connectivity does not establish successful application authentication.
- This reference emphasizes inspection. Commands that modify systems or directory objects belong in the detailed administration references, with their prerequisites and effects documented.

## 10. Related Documents and References

- [Command Discovery and Help](../01-PowerShell-Environment/Command-Discovery-and-Help.md)
- [Common Pipeline Patterns](../02-Objects-and-Pipelines/Common-Pipeline-Patterns.md)
- [Account Troubleshooting](../08-Active-Directory/Account-Troubleshooting.md)
- [Microsoft Learn — PowerShell documentation](https://learn.microsoft.com/powershell/)
- [Microsoft Learn — ActiveDirectory module](https://learn.microsoft.com/powershell/module/activedirectory/)

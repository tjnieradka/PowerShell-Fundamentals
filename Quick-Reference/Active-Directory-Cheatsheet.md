# Active Directory Cheatsheet

## 1. Overview

Task-oriented reference for AD DS queries, account troubleshooting and controlled lab administration. Requires RSAT ActiveDirectory module and appropriate permissions. Examples target Windows PowerShell 5.1.

## 2. Discovery and Inventory

| Administrative task | Command | Notes |
| --- | --- | --- |
| Load AD module | `Import-Module ActiveDirectory` | RSAT required |
| Inspect domain | `Get-ADDomain` | Domain details |
| Inspect forest | `Get-ADForest` | Forest details |
| Discover DC | `Get-ADDomainController -Discover` | Locate a DC |
| List users | `Get-ADUser -Filter * \| Select-Object Name, SamAccountName, Enabled` | Basic inventory |
| Inspect user | `Get-ADUser -Identity janedoe -Properties LockedOut, LastLogonDate` | Additional attributes |
| List computers | `Get-ADComputer -Filter * -Properties OperatingSystem, LastLogonDate \| Select-Object Name, Enabled, OperatingSystem, LastLogonDate` | Includes special computer accounts |
| List OUs | `Get-ADOrganizationalUnit -Filter * \| Select-Object Name, DistinguishedName` | Directory hierarchy |
| Find OU by name | `Get-ADOrganizationalUnit -Filter "Name -eq 'PSLab'"` | Names may not be unique |
| Find users in OU | `Get-ADUser -Filter * -SearchBase 'OU=PSLab,DC=tntechdemo01,DC=com'` | Subtree search by default |

## 3. Groups and Account Troubleshooting

| Administrative task | Command | Notes |
| --- | --- | --- |
| List groups | `Get-ADGroup -Filter *` | Group inventory |
| Direct group members | `Get-ADGroupMember -Identity 'Domain Admins'` | Direct membership |
| Nested group members | `Get-ADGroupMember -Identity 'Domain Admins' -Recursive` | Recursive leaf membership |
| User group membership | `Get-ADPrincipalGroupMembership -Identity janedoe` | Directory group membership |
| Find locked users | `Search-ADAccount -LockedOut -UsersOnly` | Lockout status |
| Find disabled users | `Search-ADAccount -AccountDisabled -UsersOnly` | Disabled accounts |
| Find expired passwords | `Search-ADAccount -PasswordExpired -UsersOnly` | Password expiration |
| Inspect lockout policy | `Get-ADDefaultDomainPasswordPolicy \| Select-Object LockoutThreshold, LockoutDuration, LockoutObservationWindow` | Default domain policy |
| Inspect resultant policy | `Get-ADUserResultantPasswordPolicy -Identity janedoe` | Fine-grained policy if applicable |
| Unlock test user | `Unlock-ADAccount -Identity janedoe` | CHANGE: clears lockout |

## 4. Controlled Account Administration

| Administrative task | Command | Notes |
| --- | --- | --- |
| Create disabled test user | `New-ADUser -Name 'PSLab AD User 01' -SamAccountName pslab-aduser01 -Path 'OU=PSLab,DC=tntechdemo01,DC=com' -Enabled $false` | CHANGE: verify OU, sync scope and account uniqueness first |
| Modify description | `Set-ADUser -Identity pslab-aduser01 -Description 'PowerShell lab account'` | CHANGE: test account only |
| Disable test user | `Disable-ADAccount -Identity pslab-aduser01` | CHANGE: prevents authentication |
| Reset test password | `Set-ADAccountPassword -Identity pslab-aduser01 -Reset -NewPassword (Read-Host 'New password' -AsSecureString)` | CHANGE: follow password policy |
| Enable test user | `Enable-ADAccount -Identity pslab-aduser01` | CHANGE: requires valid password where policy demands it |

## 5. Domain Authentication and Reporting

| Administrative task | Command | Notes |
| --- | --- | --- |
| Current identity | `whoami` | Native utility |
| Kerberos tickets | `klist` | Cached tickets |
| DC discovery | `nltest /dsgetdc:tntechdemo01.com` | Native utility |
| Secure channel status | `nltest /sc_query:tntechdemo01.com` | Last reported channel status |
| Test secure channel | `Test-ComputerSecureChannel -Verbose` | Run on domain member, not DC |
| Time source | `w32tm /query /status` | Check synchronization |
| Export computer inventory | `Get-ADComputer -Filter * -Properties OperatingSystem \| Select-Object Name, Enabled, OperatingSystem \| Export-Csv C:\PSLab\AD-Computers.csv -NoTypeInformation -Encoding UTF8` | May overwrite report |

## 6. Important Notes

- CHANGE operations require authorization and dedicated test accounts; verify Entra synchronization scope before creating or modifying objects.
- `LastLogonDate` is based on replicated lastLogonTimestamp and is approximate.
- `AZUREADSSOACC` is a special computer account for Seamless SSO, not a workstation. Do not disable it based on blank inventory attributes.
- Lockout and disablement are separate states. `BadPwdCount` is DC-specific.
- OU identity and account creation paths require supported identifiers; use the full distinguished name for `-Path`.

## 7. Related Documents

- [Account Troubleshooting](../08-Active-Directory/Account-Troubleshooting.md)
- [Creating and Modifying Accounts](../08-Active-Directory/Creating-and-Modifying-Accounts.md)
- [AD Reporting](../08-Active-Directory/AD-Reporting.md)
- [Remote Connection Troubleshooting](../09-Remote-Administration/Remote-Connection-Troubleshooting.md)

## 8. References

- [ActiveDirectory module](https://learn.microsoft.com/en-us/powershell/module/activedirectory/)
- [Test-ComputerSecureChannel](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/test-computersecurechannel?view=powershell-5.1)

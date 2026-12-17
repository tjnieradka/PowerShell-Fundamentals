# Common Parameters

## 1. Overview

Reference for PowerShell common parameters and frequently encountered command-specific parameters. Examples target Windows PowerShell 5.1.

## 2. PowerShell Common Parameters

| Parameter | Purpose | Values / usage | Example |
| --- | --- | --- | --- |
| `-Verbose` | Show verbose messages | Switch | `Import-Module ActiveDirectory -Verbose` |
| `-Debug` | Show debug messages | Switch | `Get-Command Get-Service -Debug` |
| `-ErrorAction` | Control nonterminating error handling | Stop, Continue, SilentlyContinue, Inquire, Ignore, Suspend (workflow only) | `Get-Service -Name WinRM -ErrorAction Stop` |
| `-ErrorVariable` | Store error records | Variable name without `$` | `Get-Service -Name MissingLabService -ErrorVariable errs` |
| `-WarningAction` | Control warning handling | Continue, Stop, SilentlyContinue, Inquire, Ignore | `Write-Warning 'Test' -WarningAction SilentlyContinue` |
| `-OutVariable` | Store output while passing it onward | Variable name without `$` | `Get-Service -OutVariable services` |
| `-InformationAction` | Control information stream | Continue, SilentlyContinue, Stop, Inquire, Ignore | `Write-Information 'Test' -InformationAction Continue` |

## 3. Change Preview and Confirmation

| Parameter | Purpose | Values / usage | Example |
| --- | --- | --- | --- |
| `-WhatIf` | Preview supported changes | Switch; requires SupportsShouldProcess | `Disable-ADAccount -Identity janedoe -WhatIf` |
| `-Confirm` | Request confirmation | Switch; `-Confirm:$false` suppresses supported confirmation | `Disable-ADAccount -Identity janedoe -Confirm` |

## 4. Frequently Used Command-Specific Parameters

| Parameter | Purpose | Values / usage | Example |
| --- | --- | --- | --- |
| `-Name` | Select named items | Command-dependent | `Get-Service -Name WinRM` |
| `-Identity` | Identify AD object | Supported identifiers vary | `Get-ADUser -Identity janedoe` |
| `-Filter` | Filter at source | Provider-specific syntax | `Get-ADUser -Filter 'Enabled -eq $true'` |
| `-Properties` | Request extra AD attributes | Attribute names | `Get-ADUser -Identity janedoe -Properties LockedOut` |
| `-SearchBase` | Limit AD search scope | Distinguished name | `Get-ADUser -Filter * -SearchBase 'OU=PSLab,DC=tntechdemo01,DC=com'` |
| `-ComputerName` | Target computer | Command-dependent | `Test-Connection -ComputerName VANEC1-W2022 -Count 1` |
| `-Credential` | Supply alternate credentials | PSCredential | `Enter-PSSession -ComputerName VANEC1-W2022 -Credential (Get-Credential)` |
| `-LiteralPath` | Treat path literally | Path string | `Get-Content -LiteralPath C:\PSLab\AD-Computers.csv` |
| `-Recurse` | Include descendants | Switch | `Get-ChildItem -Path C:\PSLab -Recurse` |
| `-Force` | Command-specific override | Switch | `Get-ChildItem -Force` |
| `-PassThru` | Return objects from supported operation | Switch | `Out-GridView -PassThru` |
| `-NoTypeInformation` | Omit CSV type header | Switch | `Export-Csv -Path services.csv -NoTypeInformation` |
| `-Encoding` | Choose text encoding | Cmdlet/version dependent | `Export-Csv -Path services.csv -Encoding UTF8` |

## 5. Important Notes

- Common parameters are supported by cmdlets and advanced functions; command-specific parameters are not universal.
- `-WhatIf` is not a substitute for checking permissions, dependencies or scope.
- `-ErrorAction Stop` makes nonterminating errors catchable by try/catch; it does not automatically handle native executable exit codes in Windows PowerShell 5.1.
- `-Force` does not bypass access control.

## 6. Related Documents

- [Common Cmdlets](Common-Cmdlets.md)
- [Error Handling](../10-Scripting-and-Automation/Error-Handling.md)

## 7. References

- [about_CommonParameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters?view=powershell-5.1)
- [about_Parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_parameters?view=powershell-5.1)

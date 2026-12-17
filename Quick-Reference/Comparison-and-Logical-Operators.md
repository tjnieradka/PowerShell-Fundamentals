# Comparison and Logical Operators

## 1. Overview

Reference for filtering, conditional statements and comparisons. Examples target Windows PowerShell 5.1.

## 2. Comparison Operators

| Operator | Meaning | Example | Result |
| --- | --- | --- | --- |
| `-eq` | Equal | `5 -eq 5` | True |
| `-ne` | Not equal | `5 -ne 3` | True |
| `-gt` | Greater than | `10 -gt 5` | True |
| `-ge` | Greater than or equal | `5 -ge 5` | True |
| `-lt` | Less than | `18 -lt 20` | True |
| `-le` | Less than or equal | `3 -le 2` | False |
| `-ceq` | Case-sensitive equality | `'Running' -ceq 'running'` | False |
| `-ieq` | Explicit case-insensitive equality | `'Running' -ieq 'running'` | True |

## 3. Pattern and Membership Operators

| Operator | Meaning | Example | Result |
| --- | --- | --- | --- |
| `-like` | Wildcard match | `'VANCL01' -like 'VAN*'` | True |
| `-notlike` | Wildcard nonmatch | `'WinRM' -notlike 'Win*'` | False |
| `-match` | Regular expression match | `'Error 105' -match '\d+'` | True |
| `-notmatch` | Regular expression nonmatch | `'OK' -notmatch 'Error'` | True |
| `-contains` | Collection contains value | `@('WinRM','Spooler') -contains 'WinRM'` | True |
| `-notcontains` | Collection excludes value | `@(1,2) -notcontains 3` | True |
| `-in` | Value belongs to collection | `'WinRM' -in @('WinRM','Spooler')` | True |
| `-notin` | Value absent from collection | `3 -notin @(1,2)` | True |

## 4. Logical Operators

| Operator | Meaning | Example | Result |
| --- | --- | --- | --- |
| `-and` | Both conditions true | `$true -and $false` | False |
| `-or` | At least one true | `$true -or $false` | True |
| `-not` / `!` | Negate condition | `-not $false` | True |
| `-xor` | Exactly one condition true | `$true -xor $true` | False |

## 5. Administrative Examples

| Task | Example | Purpose |
| --- | --- | --- |
| Running services | `Get-Service \| Where-Object Status -eq 'Running'` | Filter service objects |
| Multiple conditions | `Get-Service \| Where-Object { $_.Status -eq 'Running' -and $_.Name -like 'Win*' }` | Combine filters |
| Null check | `$null -eq $result` | Test for null without collection filtering |
| Disk threshold | `$freePercent -lt 20` | Illustrative low-space condition |

## 6. Important Notes

- String comparisons are case-insensitive by default.
- With a collection on the left, comparison operators such as `-eq` return matching elements rather than a Boolean. Membership operators return Boolean values.
- `-like` uses wildcards; `-match` uses regular expressions. AD `-Filter` has its own supported expression syntax.

## 7. Related Documents

- [Operators and Comparisons](../10-Scripting-and-Automation/Operators-and-Comparisons.md)
- [Conditional Statements and Loops](../10-Scripting-and-Automation/Conditional-Statements-and-Loops.md)

## 8. References

- [about_Comparison_Operators](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_comparison_operators?view=powershell-5.1)
- [about_Logical_Operators](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logical_operators?view=powershell-5.1)

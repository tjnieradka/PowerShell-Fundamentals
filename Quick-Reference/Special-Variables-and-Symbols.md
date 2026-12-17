# Special Variables and Symbols

## 1. Overview

Reference for automatic variables, expressions and common scripting syntax. Examples target Windows PowerShell 5.1.

## 2. Automatic Variables and Constants

| Variable | Purpose | Example |
| --- | --- | --- |
| `$_` / `$PSItem` | Current pipeline object (or error record in catch) | `$_.Name` |
| `$null` | Null value | `$null -eq $result` |
| `$true` / `$false` | Boolean constants | `-Enabled $false` |
| `$?` | Success status of preceding operation | `$?` |
| `$LASTEXITCODE` | Exit code of last native program or applicable script | `$LASTEXITCODE` |
| `$Error` | Recent error records | `$Error[0]` |
| `$PSVersionTable` | PowerShell version information | `$PSVersionTable.PSVersion` |
| `$PWD` | Current location | `$PWD.Path` |
| `$HOME` | User home directory | `$HOME` |
| `$env:COMPUTERNAME` | Computer name environment variable | `$env:COMPUTERNAME` |
| `$env:TEMP` | Temporary directory | `Join-Path $env:TEMP 'report.csv'` |
| `$Matches` | Captures from successful scalar regex match | `$Matches[0]` |

## 3. Expressions and Symbols

| Symbol | Purpose | Example |
| --- | --- | --- |
| `$name` | Variable reference | `$computer = 'VANCL01-W11'` |
| `=` | Assignment | `$threshold = 20` |
| `+=` | Add and assign | `$count += 1` |
| `++` | Increment | `$count++` |
| `@()` | Array expression | `@('WinRM','Spooler')` |
| `@{}` | Hash table | `@{Name='WinRM'}` |
| `[pscustomobject]@{}` | Custom object | `[pscustomobject]@{Name='WinRM'}` |
| `$()` | Subexpression | `"Name: $($user.Name)"` |
| `{}` | Script block or statement body | `Where-Object { $_.Status -eq 'Running' }` |
| `[]` | Type notation or indexing | `[int]$count = 5`; `$items[0]` |
| `.` | Member access | `$disk.FreeSpace` |
| `::` | Static .NET member access | `[math]::Round(3.14159,2)` |
| `\|` | Pipeline | `Get-Service \| Get-Member` |
| `&` | Call operator | `& $scriptPath` |
| `. ` | Dot-source script into current scope | `. C:\PSLab\Functions.ps1` |
| `@params` | Splat parameter collection | `Get-CimInstance @params` |
| `#` | Line comment | `# Inspect services` |
| `>` | Redirect success output to file (overwrites) | `Get-Service > services.txt` |

## 4. Strings and Types

| Syntax | Purpose | Example |
| --- | --- | --- |
| Double quotes | Expand variables | `"Computer: $computer"` |
| Single quotes | Literal string | `'Computer: $computer'` |
| `[int]` | Integer conversion or constraint | `[int]'20'` |
| `[string]` | String conversion or constraint | `[string]$count` |
| `[xml]` | Parse XML text | `[xml]'<inventory />'` |
| `1GB` | Binary size multiplier (GiB) | `$disk.FreeSpace / 1GB` |

## 5. Important Notes

- Arrays use zero-based indexing.
- Prefer parentheses or natural pipeline continuation over fragile backtick line continuation.
- Dot-sourcing executes the script in the current scope; only use trusted scripts.
- `$Matches` can retain an earlier match after a failed match.

## 6. Related Documents

- [Variables and Data Types](../10-Scripting-and-Automation/Variables-and-Data-Types.md)
- [Arrays and Hash Tables](../10-Scripting-and-Automation/Arrays-and-Hash-Tables.md)
- [Splatting](../10-Scripting-and-Automation/Splatting.md)

## 7. References

- [about_Automatic_Variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables?view=powershell-5.1)
- [about_Operators](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_operators?view=powershell-5.1)

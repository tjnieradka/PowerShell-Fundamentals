# Pipeline Patterns

## 1. Overview

Reusable object pipeline patterns for administrative queries and reporting. Examples target Windows PowerShell 5.1.

## 2. Object Discovery and Filtering

| Objective | Command pattern | Explanation |
| --- | --- | --- |
| Inspect properties | `Get-Service \| Get-Member` | Discover object members |
| Filter by property | `Get-Service \| Where-Object Status -eq 'Running'` | Keep matching objects |
| Filter with script block | `Get-Process \| Where-Object { $_.CPU -gt 10 }` | CPU is accumulated processor time, not current percentage |
| Select properties | `Get-Service \| Select-Object Name, Status` | Return selected properties |
| Expand property | `Get-Service \| Select-Object -ExpandProperty Name` | Return property values |
| Limit output | `Get-Process \| Select-Object -First 5` | Return first five objects |

## 3. Sorting, Grouping and Measurement

| Objective | Command pattern | Explanation |
| --- | --- | --- |
| Sort results | `Get-Service \| Sort-Object Status, Name` | Sort by two properties |
| Top CPU time | `Get-Process \| Sort-Object CPU -Descending \| Select-Object -First 5 Name, CPU` | Highest accumulated CPU time |
| Group results | `Get-Service \| Group-Object Status` | Group by service state |
| Count results | `Get-Service \| Measure-Object` | Return count |
| Calculate totals | `Get-ChildItem -File \| Measure-Object Length -Sum` | Sum file sizes in current folder |
| Calculated property | `Get-CimInstance Win32_LogicalDisk -Filter 'DriveType=3' \| Select-Object DeviceID, @{Name='FreeGiB';Expression={[math]::Round($_.FreeSpace/1GB,2)}}` | Convert bytes to GiB |

## 4. Reporting and Display

| Objective | Command pattern | Explanation |
| --- | --- | --- |
| Display table | `Get-Service \| Format-Table Name, Status -AutoSize` | Display only |
| Export CSV | `Get-Service \| Select-Object Name, Status \| Export-Csv services.csv -NoTypeInformation -Encoding UTF8` | Write selected properties |
| Import and filter | `Import-Csv services.csv \| Where-Object Status -eq 'Running'` | Filter imported string properties |
| Interactive view | `Get-Service \| Out-GridView -Title 'Services'` | Explore in graphical session |
| JSON conversion | `Get-Service \| Select-Object Name, Status \| ConvertTo-Json -Depth 3` | Serialize selected objects |
| HTML report | `Get-Service \| Select-Object Name, Status \| ConvertTo-Html \| Set-Content services.html -Encoding UTF8` | Write HTML report |

## 5. Administrative Patterns

| Objective | Command pattern | Explanation |
| --- | --- | --- |
| AD user inventory | `Get-ADUser -Filter * \| Select-Object Name, Enabled` | Select directory attributes |
| Group membership | `Get-ADGroupMember -Identity 'Domain Admins' \| Select-Object Name, ObjectClass` | Inspect direct membership |
| Remote services | `Invoke-Command -ComputerName VANEC1-W2022 -ScriptBlock { Get-Service WinRM } \| Select-Object PSComputerName, Name, Status` | Query remote service |
| Process each item | `'WinRM','Spooler' \| ForEach-Object { Get-Service -Name $_ }` | Execute once per input value |

## 6. Important Notes

- Keep formatting commands at the end of display pipelines; export objects, not formatting records.
- Prefer source-side filtering when available, especially for large AD or CIM queries.
- Relative output paths refer to the current location; export commands may overwrite files.
- Remote commands require working remoting and appropriate permissions.

## 7. Related Documents

- [Filtering Sorting and Selecting](../02-Objects-and-Pipelines/Filtering-Sorting-and-Selecting.md)
- [Calculated Properties](../02-Objects-and-Pipelines/Calculated-Properties.md)
- [CSV Import and Export](../11-Reporting-and-Data-Export/CSV-Import-and-Export.md)

## 8. References

- [about_Pipelines](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pipelines?view=powershell-5.1)

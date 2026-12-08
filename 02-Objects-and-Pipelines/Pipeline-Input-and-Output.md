# Pipeline Input and Output

> Status: Draft — lab exercises pending verification.

## 1. Overview

Understand how commands exchange objects and distinguish structured data from display output.

Lab: VANCL01-W11; Windows PowerShell 5.1 or PowerShell 7 on Windows.

## 2. Key Concepts

The pipeline passes success-stream output to downstream commands. Parameter binding can occur by value or by property name when supported. Formatting commands produce display instructions rather than the original data.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-Member` | Inspect pipeline output |
| `Get-Help -Full` | Check pipeline input support |
| `Export-Csv` | Export structured objects |

## 4. Hands-on Exercises

### 4.1 Inspect pipeline binding

```powershell
Get-Help Get-Service -Parameter Name
'Spooler', 'EventLog' | Get-Service | Select-Object Name, Status
```

**Output interpretation:** Service names are strings accepted by the Name parameter through pipeline binding.

![Inspect pipeline binding](../Images/02-Objects-and-Pipelines/05-01-Pipeline-Input.png)

### 4.2 Reuse data for display and export

```powershell
New-Item -Path C:\PSLab -ItemType Directory -Force | Out-Null
$report = Get-Service | Select-Object Name, Status
$report | Format-Table -AutoSize
$report | Export-Csv C:\PSLab\Pipeline-Services.csv -NoTypeInformation
Import-Csv C:\PSLab\Pipeline-Services.csv | Select-Object -First 5
```

**Output interpretation:** The CSV retains named columns; imported values are strings. Formatting does not modify the saved report variable.

`New-Item -Path C:\PSLab -ItemType Directory -Force | Out-Null` ensures that the C:\PSLab directory exists without displaying the resulting directory object in the console.  If it exists, the command preserves the directory and the contents.  If it does not exist, it created the directory `PSLab` under C:.

![Reuse data for display and export](../Images/02-Objects-and-Pipelines/05-02-Pipeline-CSV.png) 

![Reuse data for display and export](../Images/02-Objects-and-Pipelines/05-03-Pipeline-CSV.png) 

![Reuse data for display and export](../Images/02-Objects-and-Pipelines/05-04-Pipeline-CSV.png) 

## 5. Command Anatomy

| Component | Meaning |
|---|---|
| `$report` | Stores selected objects |
| `Format-Table` | Display only |
| `Export-Csv` | Serialize properties to CSV |
| `-NoTypeInformation` | Suppress type header in Windows PowerShell 5.1 |

## 6. Practical Considerations

Do not pipe Format-Table into Export-Csv. CSV export overwrites the named lab file by default. Native executables generally return text rather than rich PowerShell objects.

## 7. Key Takeaways

Keep objects intact until final display or export.

## 8. References

[about_pipelines](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_pipelines) · [export-csv](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/export-csv)

# HTML Reports

> Status: Draft — lab exercises pending verification.

## 1. Overview

Generate a browser-readable disk inventory report from CIM objects.

Lab: VANCL01-W11; Windows PowerShell 5.1 from `C:\PSLab` (if available). Run locally in the same session for each document. Use authorized lab systems only.

## 2. Key Concepts

ConvertTo-Html converts selected object properties into static HTML. Calculated properties can transform byte counts into GiB before conversion.

## 3. Common Commands

| Component | Purpose |
|---|---|
| `Get-CimInstance` | Retrieve disk inventory |
| `Select-Object` | Select and calculate report properties |
| `ConvertTo-Html` | Generate HTML markup |
| `Set-Content` | Save HTML to a file |
| `Invoke-Item` | Open the report |

## 4. Hands-on Exercises

### 4.1 Generate Disk Report

```powershell
$path = Join-Path $env:TEMP "Lab-Disks.html"
$disks = Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
    Select-Object DeviceID,
        @{Name="FreeGiB";Expression={[math]::Round($_.FreeSpace/1GB,2)}},
        @{Name="SizeGiB";Expression={[math]::Round($_.Size/1GB,2)}}
$disks | ConvertTo-Html -Title "Disk Inventory" -PreContent "<h1>Disk Inventory</h1>" |
    Set-Content -Path $path -Encoding UTF8
$disks
Get-Item -LiteralPath $path
```

**Output interpretation:** The console shows fixed logical disks and their free and total capacity rounded to two decimal places. The file contains HTML markup.

**Screenshot to capture:** `02-01-Generate-Disk-Report.png` — show relevant commands and results.

<!-- Add after capture: ![Generate Disk Report](../Images/11-Reporting-and-Data-Export/02-01-Generate-Disk-Report.png) -->

### 4.2 View HTML Report

```powershell
Invoke-Item -LiteralPath $path
```

**Output interpretation:** The default associated browser or application displays a Disk Inventory heading and a table. Compare the values with $disks from the previous exercise.

**Screenshot to capture:** `02-02-View-HTML-Report.png` — show relevant commands and results.

<!-- Add after capture: ![View HTML Report](../Images/11-Reporting-and-Data-Export/02-02-View-HTML-Report.png) -->

**Independent practice:** Change the report title and add a calculated percentage of free space (check that Size is greater than zero). Save to a separate filename.

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `Win32_LogicalDisk` | CIM class representing logical disks |
| `-Filter "DriveType=3"` | Restrict results to fixed disks |
| `@{Name="FreeGiB";Expression={...}}` | Create a calculated property |
| `[math]::Round($_.FreeSpace/1GB,2)` | Convert bytes to GiB and round to two decimals |
| `-Title` | Set HTML document title |
| `-PreContent` | Insert markup before the table |

## 6. Practical Considerations

PowerShell 1GB equals 1,073,741,824 bytes (one GiB); the report uses GiB labels for accuracy. Set-Content replaces existing content. HTML reports are static snapshots. Use trusted markup for PreContent and review inventory before sharing.

## 7. Key Takeaways

- ConvertTo-Html creates markup; Set-Content saves it.
- Calculated properties make reports easier to interpret.

## 8. References

- [ConvertTo-Html](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/convertto-html?view=powershell-5.1)
- [Select-Object](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/select-object?view=powershell-5.1)
- [Set-Content](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/set-content?view=powershell-5.1)

# CSV Import and Export

> Status: Draft — lab exercises pending verification.

## 1. Overview

Export Windows service inventory to CSV for spreadsheet analysis and import it for further filtering.

Lab: VANCL01-W11; Windows PowerShell 5.1 from `C:\PSLab` (if available). Run locally in the same session for each document. Use authorized lab systems only.

## 2. Key Concepts

CSV stores tabular records with column headers. Exported objects become text fields; imported values are normally strings rather than original service objects.

## 3. Common Commands

| Component | Purpose |
|---|---|
| `Export-Csv` | Write object properties to a CSV file |
| `Import-Csv` | Read CSV rows as objects |
| `Select-Object` | Choose report columns |
| `Where-Object` | Filter imported rows |

## 4. Hands-on Exercises

### 4.1 Export Service Inventory

```powershell
$path = Join-Path $env:TEMP "Lab-Services.csv"
Get-Service | Select-Object Name, DisplayName, Status |
    Export-Csv -Path $path -NoTypeInformation -Encoding UTF8
Get-Item -LiteralPath $path
Get-Content -LiteralPath $path -TotalCount 5
```

**Output interpretation:** Export-Csv normally produces no console output. Get-Item confirms the file exists; Get-Content shows the header and first four data rows (if present).

**Screenshot to capture:** `01-01-Export-Service-Inventory.png` — show relevant commands and results.

<!-- Add after capture: ![Export Service Inventory](../Images/11-Reporting-and-Data-Export/01-01-Export-Service-Inventory.png) -->

### 4.2 Import and Filter Services

```powershell
$services = Import-Csv -Path $path
$services | Where-Object Status -eq "Running" |
    Select-Object Name, Status
$services[0].Status.GetType().FullName
```

**Output interpretation:** Only rows recorded as Running appear in the filtered output. The type inspection returns System.String, assuming at least one row exists.

**Screenshot to capture:** `01-02-Import-and-Filter-Services.png` — show relevant commands and results.

<!-- Add after capture: ![Import and Filter Services](../Images/11-Reporting-and-Data-Export/01-02-Import-and-Filter-Services.png) -->

### 4.3 Open CSV Report

```powershell
Invoke-Item -LiteralPath $path
```

**Output interpretation:** Opens the associated application, such as Excel. If no suitable association exists, use Notepad or another text editor. Compare column names and values with the imported records.

**Screenshot to capture:** `01-03-Open-CSV-Report.png` — show relevant commands and results.

<!-- Add after capture: ![Open CSV Report](../Images/11-Reporting-and-Data-Export/01-03-Open-CSV-Report.png) -->

**Independent practice:** Export only stopped services to a different filename and import the result.

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `Select-Object Name, DisplayName, Status` | Select three properties before export |
| `-Path $path` | Specify destination or source file |
| `-NoTypeInformation` | Omit the type-information header in Windows PowerShell 5.1 |
| `-Encoding UTF8` | Write UTF-8 with BOM in Windows PowerShell 5.1 |
| `Where-Object Status -eq "Running"` | Filter on the imported Status property |

## 6. Practical Considerations

The example replaces an existing file of the same name; choose another filename if needed. Close Excel before overwriting an open CSV. Do not pipe Format-Table into Export-Csv. CSV captures a snapshot, not live service state. Review exported data before publishing.

## 7. Key Takeaways

- CSV is suitable for flat inventory data and Excel.
- Select properties before export; imported fields normally contain strings.

## 8. References

- [Export-Csv](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/export-csv?view=powershell-5.1)
- [Import-Csv](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/import-csv?view=powershell-5.1)
- [Select-Object](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/select-object?view=powershell-5.1)

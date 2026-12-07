# Calculated Properties

> Status: Draft — lab exercises pending verification.

## 1. Overview

Create readable inventory reports by renaming columns and converting units.

Lab: VANCL01-W11; Windows PowerShell 5.1 or PowerShell 7 on Windows.

## 2. Key Concepts

A calculated property uses a hashtable with Name and Expression keys. The expression runs for each object. Preserve numeric values for sorting and export.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Select-Object` | Create calculated columns |
| `[math]::Round()` | Round numeric values |

## 4. Hands-on Exercises

### 4.1 Convert process memory to MiB

```powershell
Get-Process | Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 Name, Id,
        @{Name="MemoryMiB"; Expression={[math]::Round($_.WorkingSet64 / 1MB, 1)}}
```

**Output interpretation:** MemoryMiB is a new numeric property rounded to one decimal place.

**Screenshot to capture:** `07-01-Calculated-Memory.png` — show the command and relevant output.

<!-- Add after capture: ![Convert process memory to MiB](../Images/02-Objects-and-Pipelines/07-01-Calculated-Memory.png) -->

### 4.2 Create a disk capacity report

```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
    Where-Object {$_.Size -gt 0} |
    Select-Object DeviceID,
        @{Name="SizeGiB"; Expression={[math]::Round($_.Size / 1GB, 1)}},
        @{Name="FreeGiB"; Expression={[math]::Round($_.FreeSpace / 1GB, 1)}},
        @{Name="FreePercent"; Expression={[math]::Round(100 * $_.FreeSpace / $_.Size, 1)}}
```

**Output interpretation:** Shows total capacity, free capacity and percentage free. The filter avoids division by zero.

**Screenshot to capture:** `07-02-Calculated-Disk-Capacity.png` — show the command and relevant output.

<!-- Add after capture: ![Create a disk capacity report](../Images/02-Objects-and-Pipelines/07-02-Calculated-Disk-Capacity.png) -->

## 5. Command Anatomy

| Component | Meaning |
|---|---|
| `@{...}` | Hashtable defining a calculated property |
| `Name` | Output column name |
| `Expression` | Script block evaluated per object |
| `1GB` | PowerShell binary multiplier: 1 GiB |
| `[math]::Round(..., 1)` | Round to one decimal place |

## 6. Practical Considerations

PowerShell MB and GB multipliers are binary, so label columns MiB and GiB. Keep numeric results rather than appending unit strings.

## 7. Key Takeaways

Calculated properties make raw inventory data useful for reporting.

## 8. References

[about_calculated_properties](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_calculated_properties) · [select-object](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/select-object)

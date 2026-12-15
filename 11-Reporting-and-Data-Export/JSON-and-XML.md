# JSON and XML

> Status: Draft — lab exercises pending verification.

## 1. Overview

Export structured inventory to JSON and PowerShell CLIXML, and inspect ordinary XML.

Lab: VANCL01-W11; Windows PowerShell 5.1 from `C:\PSLab` (if available). Run locally in the same session for each document. Use authorized lab systems only.

## 2. Key Concepts

JSON supports nested objects and arrays and is common in APIs. CLIXML is PowerShell-specific serialization that retains more type information than CSV. Ordinary XML uses elements and attributes and is distinct from CLIXML.

## 3. Common Commands

| Component | Purpose |
|---|---|
| `ConvertTo-Json` | Serialize objects to JSON |
| `ConvertFrom-Json` | Parse JSON text |
| `Export-Clixml` | Serialize objects to CLIXML file |
| `Import-Clixml` | Import CLIXML objects |
| `[xml]` | Parse ordinary XML into a document |

## 4. Hands-on Exercises

### 4.1 Export JSON Inventory

```powershell
$data = [pscustomobject]@{
    Computer = $env:COMPUTERNAME
    Services = @(Get-Service | Select-Object -First 3 Name, Status)
}
$jsonPath = Join-Path $env:TEMP "Lab-Inventory.json"
$data | ConvertTo-Json -Depth 5 | Set-Content $jsonPath -Encoding UTF8
Get-Content -LiteralPath $jsonPath
```

**Output interpretation:** JSON contains the computer name and a nested Services array. In Windows PowerShell 5.1 service status enum values may appear as numbers.

**Screenshot to capture:** `03-01-Export-JSON-Inventory.png` — show relevant commands and results.

<!-- Add after capture: ![Export JSON Inventory](../Images/11-Reporting-and-Data-Export/03-01-Export-JSON-Inventory.png) -->

### 4.2 Import JSON Inventory

```powershell
$imported = Get-Content -LiteralPath $jsonPath -Raw | ConvertFrom-Json
$imported.Computer
$imported.Services | Format-Table -AutoSize
```

**Output interpretation:** The computer name and nested service records are accessible as properties. The imported records are not live service objects.

**Screenshot to capture:** `03-02-Import-JSON-Inventory.png` — show relevant commands and results.

<!-- Add after capture: ![Import JSON Inventory](../Images/11-Reporting-and-Data-Export/03-02-Import-JSON-Inventory.png) -->

### 4.3 Export and Import CLIXML

```powershell
$xmlPath = Join-Path $env:TEMP "Lab-Inventory.xml"
$data | Export-Clixml -Path $xmlPath
Get-Content -LiteralPath $xmlPath -TotalCount 15
$restored = Import-Clixml -Path $xmlPath
$restored.Computer
$restored.Services | Format-Table -AutoSize
```

**Output interpretation:** The file contains PowerShell serialization markup. Import-Clixml reconstructs the inventory structure; many imported objects are deserialized and lack original methods.

**Screenshot to capture:** `03-03-Export-and-Import-CLIXML.png` — show relevant commands and results.

<!-- Add after capture: ![Export and Import CLIXML](../Images/11-Reporting-and-Data-Export/03-03-Export-and-Import-CLIXML.png) -->

### 4.4 Read Ordinary XML

```powershell
[xml]$xml = "<inventory><computer>VANCL01-W11</computer></inventory>"
$xml.inventory.computer
```

**Output interpretation:** Returns VANCL01-W11 by navigating the XML element hierarchy.

**Screenshot to capture:** `03-04-Read-Ordinary-XML.png` — show relevant commands and results.

<!-- Add after capture: ![Read Ordinary XML](../Images/11-Reporting-and-Data-Export/03-04-Read-Ordinary-XML.png) -->

**Independent practice:** Compare the JSON and CLIXML files in a text editor. Inspect the nested Services properties after importing each format.

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `[pscustomobject]@{...}` | Build a structured inventory object |
| `@(...)` | Ensure Services is an array |
| `-Depth 5` | Allow nested JSON serialization to the specified depth |
| `-Raw` | Read the complete file as one string |
| `[xml]$xml` | Parse XML into an XML document |

## 6. Practical Considerations

The example filenames may be overwritten. JSON does not preserve original PowerShell types and methods; CLIXML does not recreate all live objects either. For readable JSON service status, optionally convert Status to a string using a calculated property before export. Do not publish credentials or sensitive inventory.

## 7. Key Takeaways

- JSON is useful for exchanging nested data.
- CLIXML is useful for PowerShell object snapshots.
- Ordinary XML and CLIXML are not interchangeable formats.

## 8. References

- [ConvertTo-Json](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/convertto-json?view=powershell-5.1)
- [ConvertFrom-Json](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/convertfrom-json?view=powershell-5.1)
- [Export-Clixml](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/export-clixml?view=powershell-5.1)
- [Import-Clixml](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/import-clixml?view=powershell-5.1)

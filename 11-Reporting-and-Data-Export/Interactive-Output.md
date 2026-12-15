# Interactive Output

> Status: Draft — lab exercises pending verification.

## 1. Overview

Explore service inventory interactively before exporting or taking administrative action.

Lab: VANCL01-W11; Windows PowerShell 5.1 from `C:\PSLab` (if available). Run locally in the same session for each document. Use authorized lab systems only.

## 2. Key Concepts

Out-GridView displays objects in a graphical window for sorting and filtering. With PassThru, selected objects are returned to the pipeline. Format-Table is a console display alternative, not an export format.

## 3. Common Commands

| Component | Purpose |
|---|---|
| `Out-GridView` | Display interactive grid |
| `Out-GridView -PassThru` | Return selected objects |
| `Sort-Object` | Sort records |
| `Format-Table` | Display selected columns in console |

## 4. Hands-on Exercises

### 4.1 Explore Service Inventory

```powershell
Get-Service | Select-Object Name, DisplayName, Status |
    Out-GridView -Title "Service Inventory"
```

**Output interpretation:** A graphical grid opens. Filter for Running services or a service name, then sort a column. Close the grid before proceeding.

**Screenshot to capture:** `04-01-Explore-Service-Inventory.png` — show relevant commands and results.

<!-- Add after capture: ![Explore Service Inventory](../Images/11-Reporting-and-Data-Export/04-01-Explore-Service-Inventory.png) -->

### 4.2 Return Selected Objects

```powershell
$selected = Get-Service | Select-Object Name, Status |
    Out-GridView -Title "Select services" -PassThru
$selected | Format-Table -AutoSize
```

**Output interpretation:** Select one or more rows and click OK. The selected records appear in the console. Cancelling may return no objects. No services are changed.

**Screenshot to capture:** `04-02-Return-Selected-Objects.png` — show relevant commands and results.

<!-- Add after capture: ![Return Selected Objects](../Images/11-Reporting-and-Data-Export/04-02-Return-Selected-Objects.png) -->

### 4.3 Use Console Alternative

```powershell
Get-Service | Sort-Object Status, Name | Format-Table Name, Status -AutoSize
```

**Output interpretation:** Services appear in a table sorted by status and then name. This works without a graphical grid.

**Screenshot to capture:** `04-03-Use-Console-Alternative.png` — show relevant commands and results.

<!-- Add after capture: ![Use Console Alternative](../Images/11-Reporting-and-Data-Export/04-03-Use-Console-Alternative.png) -->

**Independent practice:** Select two services in the grid and inspect $selected. If desired, export the selected objects to CSV without passing them through Format-Table.

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `Select-Object Name, Status` | Choose properties for display and selection |
| `-Title` | Set grid window title |
| `-PassThru` | Return selected rows as objects |
| `Sort-Object Status, Name` | Sort by two properties |
| `-AutoSize` | Adjust table column widths |

## 6. Practical Considerations

Run Out-GridView locally in a supported graphical Windows session, not a headless or noninteractive remote session. If unavailable, use the console alternative. Keep original objects for export; Format-Table produces formatting records. Selection alone does not modify services.

## 7. Key Takeaways

- Out-GridView supports interactive exploration and selection.
- Format-Table is for display only.

## 8. References

- [Out-GridView](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/out-gridview?view=powershell-5.1)
- [Sort-Object](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/sort-object?view=powershell-5.1)
- [Format-Table](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/format-table?view=powershell-5.1)

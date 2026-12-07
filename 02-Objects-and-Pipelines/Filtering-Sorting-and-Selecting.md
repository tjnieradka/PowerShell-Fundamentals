# Filtering Sorting and Selecting

> Status: Draft — lab exercises pending verification.

## 1. Overview

Reduce large administrative outputs to relevant records and columns.

Lab: VANCL01-W11; Windows PowerShell 5.1 or PowerShell 7 on Windows.

## 2. Key Concepts

Where-Object filters rows; Sort-Object orders objects; Select-Object selects properties or limits results. Common comparisons: -eq, -ne, -gt, -lt and -like (wildcards). $_ represents the current pipeline object.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Where-Object` | Filter objects |
| `Sort-Object -Descending` | Sort largest first |
| `Select-Object -First 10` | Limit results |

## 4. Hands-on Exercises

### 4.1 Find stopped services

```powershell
Get-Service | Where-Object Status -eq Stopped |
    Sort-Object DisplayName | Select-Object -First 10 Name, DisplayName, Status
```

**Output interpretation:** Shows up to ten stopped services in alphabetical display-name order. Stopped does not necessarily mean faulty.

**Screenshot to capture:** `04-01-Stopped-Services.png` — show the command and relevant output.

<!-- Add after capture: ![Find stopped services](../Images/02-Objects-and-Pipelines/04-01-Stopped-Services.png) -->

### 4.2 Identify largest processes by working set

```powershell
Get-Process | Where-Object {$_.WorkingSet64 -gt 100MB} |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 Name, Id, WorkingSet64
```

**Output interpretation:** Only processes above 100 MiB are included, ordered by resident working set.

**Screenshot to capture:** `04-02-Process-Filtering.png` — show the command and relevant output.

<!-- Add after capture: ![Identify largest processes by working set](../Images/02-Objects-and-Pipelines/04-02-Process-Filtering.png) -->

## 5. Command Anatomy

| Component | Meaning |
|---|---|
| `$_` | Current process |
| `-gt 100MB` | Compare bytes against 100 MiB |
| `-Descending` | Largest first |
| `-First 10` | Return at most ten objects |

## 6. Practical Considerations

Filter at the source when a cmdlet supports it. Sort before selecting the top N. Working set includes shared pages and is not private memory.

## 7. Key Takeaways

Filter rows, sort results, then select columns and limit output.

## 8. References

[where-object](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/where-object) · [sort-object](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/sort-object) · [select-object](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/select-object)

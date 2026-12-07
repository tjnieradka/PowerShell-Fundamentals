# Common Pipeline Patterns

> Status: Draft — lab exercises pending verification.

## 1. Overview

Combine common commands into reusable troubleshooting and inventory workflows.

Lab: VANCL01-W11; Windows PowerShell 5.1 or PowerShell 7 on Windows.

## 2. Key Concepts

Typical patterns include retrieve/filter/select, group/count, and retrieve/transform/export. ForEach-Object performs an operation on each incoming object.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Group-Object` | Group by property and count |
| `Measure-Object` | Count or summarize values |
| `ForEach-Object` | Process each object |

## 4. Hands-on Exercises

### 4.1 Summarize service states

```powershell
Get-Service | Group-Object Status | Select-Object Name, Count
Get-Service | Where-Object Status -eq Running | Measure-Object
```

**Output interpretation:** Group counts show service states; Measure-Object counts running services.

**Screenshot to capture:** `06-01-Service-Summary.png` — show the command and relevant output.

<!-- Add after capture: ![Summarize service states](../Images/02-Objects-and-Pipelines/06-01-Service-Summary.png) -->

### 4.2 Inventory logical disks

```powershell
Get-CimInstance -ClassName Win32_LogicalDisk -Filter "DriveType=3" |
    Select-Object DeviceID, Size, FreeSpace
```

**Output interpretation:** Lists fixed logical disks and capacity in bytes.

**Screenshot to capture:** `06-02-Disk-Inventory.png` — show the command and relevant output.

<!-- Add after capture: ![Inventory logical disks](../Images/02-Objects-and-Pipelines/06-02-Disk-Inventory.png) -->

### 4.3 Transform service names

```powershell
Get-Service -Name Spooler, EventLog | ForEach-Object {$_.Name.ToUpper()}
```

**Output interpretation:** Returns uppercase strings, not service objects.

## 5. Command Anatomy

| Component | Meaning |
|---|---|
| `Group-Object Status` | Group by service status |
| `Name, Count` | Group label and number of objects |
| `-Filter "DriveType=3"` | Filter fixed disks at source |
| `ForEach-Object` | Run script block for each item |

## 6. Practical Considerations

These exercises are read-only. Group-Object returns group objects rather than the original services. Use ForEach-Object only when a simpler property selection is insufficient.

## 7. Key Takeaways

Build reusable inventory and summary pipelines from a few common patterns.

## 8. References

[group-object](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/group-object) · [measure-object](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/measure-object) · [foreach-object](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/foreach-object)

# Operators and Comparisons

> Status: Draft — lab exercises pending verification.

## 1. Overview

PowerShell uses named comparison operators rather than symbols such as > for numeric comparisons.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab` (if available). Run locally in the same session for each document. Use authorized lab systems only.

## 2. Key Concepts

Comparison operators return Boolean results for scalar operands. Logical operators combine conditions; arithmetic operators calculate numeric results.

## 3. Common Syntax and Commands

| Component | Purpose |
|---|---|
| `-eq`, `-ne` | Equal or not equal |
| `-lt`, `-le`, `-gt`, `-ge` | Numeric comparisons |
| `-ceq` | Case-sensitive equality |
| `-like` | Wildcard matching |
| `-and`, `-or`, `-not` | Logical operations |

## 4. Hands-on Exercises

### 4.1 Compare values

```powershell
20 -lt 25
"Running" -eq "running"
"Running" -ceq "running"
"VANEC1-W2022" -like "VAN*"
```

**Output interpretation:** Expected results: True, True, False, True. Default string comparisons are case-insensitive.

**Screenshot to capture:** `03-01-Compare-Values.png` — show commands and relevant output.

<!-- Add after capture: ![Compare values](../Images/10-Scripting-and-Automation/03-01-Compare-Values.png) -->

### 4.2 Combine conditions

```powershell
Get-Service | Where-Object {
    $_.Status -eq "Running" -and $_.Name -like "Win*"
}
```

**Output interpretation:** Only running services whose internal names start with Win are returned. No matches is a valid result.

**Screenshot to capture:** `03-02-Combine-Conditions.png` — show commands and relevant output.

<!-- Add after capture: ![Combine conditions](../Images/10-Scripting-and-Automation/03-02-Combine-Conditions.png) -->

### 4.3 Calculate disk percentage

```powershell
$disk = Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'"
[math]::Round(100 * $disk.FreeSpace / $disk.Size, 2)
```

**Output interpretation:** The result is the percentage of C: capacity that is free, rounded to two decimal places. It varies by machine.

**Screenshot to capture:** `03-03-Calculate-Disk-Percentage.png` — show commands and relevant output.

<!-- Add after capture: ![Calculate disk percentage](../Images/10-Scripting-and-Automation/03-03-Calculate-Disk-Percentage.png) -->

**Independent practice:** Filter running services and calculate the free percentage of C:.

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `$_.Status` | Property of current pipeline object |
| `-and` | Require both conditions |
| `[math]::Round(..., 2)` | Round numeric result to two decimal places |

## 6. Practical Considerations

Check that the disk exists and Size is nonzero before division. Wildcards are not regular expressions. Review screenshots before publishing.

## 7. Key Takeaways

Comparison operators return Boolean results for scalar operands. Logical operators combine conditions; arithmetic operators calculate numeric results.

## 8. References

- [Comparison Operators](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Comparison_Operators?view=powershell-5.1)
- [Logical Operators](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Logical_Operators?view=powershell-5.1)
- [Arithmetic Operators](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Arithmetic_Operators?view=powershell-5.1)

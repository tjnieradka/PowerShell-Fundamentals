# Variables and Data Types

> Status: Draft — lab exercises pending verification.

## 1. Overview

Variables store values and objects. PowerShell infers types unless a type constraint is supplied.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab` (if available). Run locally in the same session for each document. Use authorized lab systems only.

## 2. Key Concepts

Variables store values and objects; type constraints enforce conversion to a specified type. Strings can contain literal text or expanded expressions.

## 3. Common Syntax and Commands

| Component | Purpose |
|---|---|
| `$name` | Variable reference |
| `[int]` | Integer type constraint |
| `$true`, `$false` | Boolean values |
| `GetType()` | Inspect runtime type |
| `$(...)` | Evaluate a subexpression |

## 4. Hands-on Exercises

### 4.1 Assign and inspect

```powershell
$computer = "VANEC1-W2022"
[int]$threshold = 20
$enabled = $true
$threshold.GetType().FullName
$computer.GetType().FullName
$enabled.GetType().FullName
```

**Output interpretation:** The threshold type is `System.Int32`. The computer name is a string and enabled is a Boolean. Assignment normally produces no output.

**Screenshot to capture:** `01-01-Assign-And-Inspect.png` — show commands and relevant output.

<!-- Add after capture: ![Assign and inspect](../Images/10-Scripting-and-Automation/01-01-Assign-And-Inspect.png) -->

### 4.2 Expand strings

```powershell
"Computer: $computer"
'Computer: $computer'
"Free threshold: $($threshold)%"
```

**Output interpretation:** The first line expands the computer name; the second prints `$computer` literally; the third displays `Free threshold: 20%`.

**Screenshot to capture:** `01-02-Expand-Strings.png` — show commands and relevant output.

<!-- Add after capture: ![Expand strings](../Images/10-Scripting-and-Automation/01-02-Expand-Strings.png) -->

**Independent practice:** Create variables for a computer name and disk threshold; inspect their types.

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `[int]$threshold = 20` | Constrain and assign an integer |
| `$threshold.GetType().FullName` | Retrieve the full .NET type name |
| `$($threshold)` | Evaluate the variable inside an expandable string |

## 6. Practical Considerations

Type constraints can reject incompatible values. A computer name stored in a variable does not initiate a connection. Review screenshots before publishing.

## 7. Key Takeaways

Variables store values and objects; type constraints enforce conversion to a specified type. Strings can contain literal text or expanded expressions.

## 8. References

- [Variables](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Variables?view=powershell-5.1)
- [Quoting Rules](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Quoting_Rules?view=powershell-5.1)
- [Type Conversion](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Type_Conversion?view=powershell-5.1)

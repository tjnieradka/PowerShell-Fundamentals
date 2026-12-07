# Objects Properties and Methods

> Status: Draft — lab exercises pending verification.

## 1. Overview

Inspect returned objects and retrieve information not shown in default output.

Lab: VANCL01-W11; Windows PowerShell 5.1 or PowerShell 7 on Windows.

## 2. Key Concepts

Objects have a type, properties (data) and methods (actions). Get-Member discovers members; dot notation accesses them. Default display is only a subset of available properties.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-Member` | Discover type and members |
| `Select-Object -Property *` | Inspect all properties |
| `GetType()` | Identify the .NET type |

## 4. Hands-on Exercises

### 4.1 Inspect a process

```powershell
$process = Get-Process -Id $PID
$process | Get-Member -MemberType Property
$process | Select-Object Name, Id, CPU, WorkingSet64
```

**Output interpretation:** The current PowerShell process has numeric and text properties. CPU is cumulative processor time in seconds, not current utilization.

**Screenshot to capture:** `02-01-Process-Properties.png` — show the command and relevant output.

<!-- Add after capture: ![Inspect a process](../Images/02-Objects-and-Pipelines/02-01-Process-Properties.png) -->

### 4.2 Access properties and call a read-only method

```powershell
$process.Name
$process.WorkingSet64
$process.GetType().FullName
$process | Get-Member -MemberType Method
```

**Output interpretation:** Dot notation returns individual values; GetType() returns type information.

**Screenshot to capture:** `02-02-Object-Methods.png` — show the command and relevant output.

<!-- Add after capture: ![Access properties and call a read-only method](../Images/02-Objects-and-Pipelines/02-02-Object-Methods.png) -->

## 5. Command Anatomy

| Component | Meaning |
|---|---|
| `$process` | Variable holding a process object |
| `.WorkingSet64` | Working set in bytes |
| `.GetType()` | Method invocation |
| `.FullName` | Property of the returned type |

## 6. Practical Considerations

Do not invoke methods merely to experiment: some terminate processes or change system state. Process values change over time.

## 7. Key Takeaways

Inspect objects before choosing properties or methods.

## 8. References

[get-member](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/get-member) · [about_objects](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_objects)

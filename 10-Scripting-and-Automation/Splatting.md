# Splatting

> Status: Draft — lab exercises pending verification.

## 1. Overview

Splatting passes a collection of parameters to a command, improving readability and reuse.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab` (if available). Run locally in the same session for each document. Use authorized lab systems only.

## 2. Key Concepts

Splatting passes a collection of arguments to a command. Hash table keys represent named parameters; values represent their arguments.

## 3. Common Syntax and Commands

| Component | Purpose |
|---|---|
| `@{...}` | Build parameter hash table |
| `$params` | Access hash table |
| `@params` | Splat parameters into a command |
| `$params.Filter` | Access or modify a key |

## 4. Hands-on Exercises

### 4.1 Use named parameters

```powershell
$params = @{
    ClassName = "Win32_LogicalDisk"
    Filter = "DriveType=3"
    ErrorAction = "Stop"
}
Get-CimInstance @params | Select-Object DeviceID, FreeSpace, Size

Get-CimInstance -ClassName Win32_LogicalDisk -Filter "DriveType=3" -ErrorAction Stop |
    Select-Object DeviceID, FreeSpace, Size
```

**Output interpretation:** The query returns fixed logical disks with capacity and free space in bytes. The splatted command is equivalent to the explicit named-parameter command.

**Screenshot to capture:** `08-01-Use-Named-Parameters.png` — show commands and relevant output.

<!-- Add after capture: ![Use named parameters](../Images/10-Scripting-and-Automation/08-01-Use-Named-Parameters.png) -->

### 4.2 Reuse and modify parameters

```powershell
$params.Filter = "DeviceID='C:'"
Get-CimInstance @params
```

**Output interpretation:** Changing Filter restricts the subsequent query to C:. The hash table change does not modify the disk.

**Screenshot to capture:** `08-02-Reuse-And-Modify-Parameters.png` — show commands and relevant output.

<!-- Add after capture: ![Reuse and modify parameters](../Images/10-Scripting-and-Automation/08-02-Reuse-And-Modify-Parameters.png) -->

**Independent practice:** Compare the splatted command with an equivalent single-line command.

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `ClassName = "Win32_LogicalDisk"` | Supply class name |
| `Filter = "DriveType=3"` | Select fixed disks |
| `@params` | Bind hash table entries to named parameters |

## 6. Practical Considerations

Keys must match supported parameter names. Avoid supplying the same parameter explicitly and through splatting in Windows PowerShell 5.1. Review screenshots before publishing.

## 7. Key Takeaways

Splatting passes a collection of arguments to a command. Hash table keys represent named parameters; values represent their arguments.

## 8. References

- [Splatting](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Splatting?view=powershell-5.1)
- [Hash Tables](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Hash_Tables?view=powershell-5.1)

# Parameters and Arguments

> Status: Draft — lab exercises pending verification.

## 1. Overview

Use named parameters confidently and discover valid command syntax.

Lab: VANCL01-W11; Windows PowerShell 5.1 or PowerShell 7 on Windows.

## 2. Key Concepts

Parameters define inputs; arguments are supplied values. Positional parameters allow the name to be omitted. Switches normally need no argument. Parameter sets define valid combinations.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-Command -Syntax` | Show parameter sets |
| `Get-Help -Parameter` | Inspect parameter details |
| `Get-ChildItem -File` | Use a switch |

## 4. Hands-on Exercises

### 4.1 Compare named and positional arguments

```powershell
Get-Service -Name Spooler
Get-Service Spooler
Get-Service -Name Spooler, EventLog
```

**Output interpretation:** The first two commands are equivalent; the third passes two service names.

**Screenshot to capture:** `03-01-Parameter-Arguments.png` — show the command and relevant output.

<!-- Add after capture: ![Compare named and positional arguments](../Images/02-Objects-and-Pipelines/03-01-Parameter-Arguments.png) -->

### 4.2 Discover syntax and use switches

```powershell
Get-Command Get-ChildItem -Syntax
Get-Help Get-ChildItem -Parameter File
Get-ChildItem -Path C:\Windows -Filter *.exe -File
```

**Output interpretation:** Only matching files are returned, not directories. Syntax shows available parameter combinations.

**Screenshot to capture:** `03-02-Parameter-Syntax.png` — show the command and relevant output.

<!-- Add after capture: ![Discover syntax and use switches](../Images/02-Objects-and-Pipelines/03-02-Parameter-Syntax.png) -->

## 5. Command Anatomy

| Component | Meaning |
|---|---|
| `-Path` | Named parameter |
| `C:\Windows` | Path argument |
| `-Filter *.exe` | Provider-side wildcard filter |
| `-File` | Switch parameter |

## 6. Practical Considerations

Prefer named parameters in documentation. Quote paths containing spaces. Not all parameters can be combined; local help may be incomplete.

## 7. Key Takeaways

Use syntax and help rather than guessing parameter names.

## 8. References

[about_parameters](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_parameters) · [get-childitem](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-childitem)

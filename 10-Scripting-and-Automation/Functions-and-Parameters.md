# Functions and Parameters

> Status: Draft — lab exercises pending verification.

## 1. Overview

Functions encapsulate reusable operations. Advanced functions support parameter binding and common parameters.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab` (if available). Run locally in the same session for each document. Use authorized lab systems only.

## 2. Key Concepts

Functions encapsulate reusable operations. Advanced functions support parameter binding, validation and common parameters such as Verbose.

## 3. Common Syntax and Commands

| Component | Purpose |
|---|---|
| `function` | Define reusable code |
| `[CmdletBinding()]` | Enable advanced function behaviour |
| `param()` | Declare parameters |
| `[Parameter(Mandatory)]` | Require a value |
| `[ValidateNotNullOrEmpty()]` | Reject null or empty input |

## 4. Hands-on Exercises

### 4.1 Define a reusable function

```powershell
function Get-LabServiceStatus {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [ValidateNotNullOrEmpty()]
        [string]$Name
    )
    Write-Verbose "Checking $Name"
    Get-Service -Name $Name -ErrorAction Stop
}
Get-LabServiceStatus -Name WinRM -Verbose
```

**Output interpretation:** Verbose output identifies the service being queried; the success stream contains a service object. Status depends on the local machine.

**Screenshot to capture:** `05-01-Define-A-Reusable-Function.png` — show commands and relevant output.

<!-- Add after capture: ![Define a reusable function](../Images/10-Scripting-and-Automation/05-01-Define-A-Reusable-Function.png) -->

### 4.2 Inspect the function

```powershell
Get-Command Get-LabServiceStatus -Syntax
Get-LabServiceStatus -Name Spooler | Select-Object Name, Status
```

**Output interpretation:** Get-Command displays the accepted syntax; the second command selects the Spooler name and status from the returned object.

**Screenshot to capture:** `05-02-Inspect-The-Function.png` — show commands and relevant output.

<!-- Add after capture: ![Inspect the function](../Images/10-Scripting-and-Automation/05-02-Inspect-The-Function.png) -->

**Independent practice:** Optionally save only the function definition in a new .ps1 file and dot-source it using `. C:\PSLab\Get-LabServiceStatus.ps1` if that is its actual path. Test both service names.

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `[string]$Name` | Declare a string parameter |
| `Write-Verbose` | Emit optional diagnostic text |
| `Get-Service -Name $Name` | Pass the supplied value to the cmdlet |

## 6. Practical Considerations

Keep objects on the success stream rather than formatting them inside the function. Functions defined interactively last for the session. Dot-source only reviewed scripts. Review screenshots before publishing.

## 7. Key Takeaways

Functions encapsulate reusable operations. Advanced functions support parameter binding, validation and common parameters such as Verbose.

## 8. References

- [Functions](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Functions?view=powershell-5.1)
- [Functions Advanced](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Functions_Advanced?view=powershell-5.1)
- [Functions Advanced Parameters](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Functions_Advanced_Parameters?view=powershell-5.1)

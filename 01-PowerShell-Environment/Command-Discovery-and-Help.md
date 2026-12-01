# Command Discovery and Help

> Status: Draft — lab exercises pending verification unless explicitly noted.

## 1. Overview

Find commands and learn their syntax without memorizing every parameter.

## 2. Key Concepts

Cmdlets normally use Verb-Noun names. Aliases are shortcuts; native executables are a separate command type. Help describes syntax, parameters and examples.

## 3. Common Commands

| Command                                | Purpose               |
|----------------------------------------|-----------------------|
| `Get-Command -Verb Get -Noun Service`  | Find a cmdlet         |
| `Get-Help Get-Service -Examples`       | Show examples         |
| `Get-Help Get-Service -Parameter Name` | Inspect one parameter |
| `Get-Alias gsv`                        | Resolve an alias      |
| `Get-Command Get-Service -Syntax`      | Show parameter sets   |

## 4. Hands-on Exercises

### 4.1 Discover a command

``` powershell
Get-Command *Service* -CommandType Cmdlet
Get-Command Get-Service -Syntax
```

**Output interpretation:** Identify the command and its supported parameter sets.

**Screenshot to capture:** `02-01-Command-Discovery.png` — show the command and relevant output.

<!-- Add after capture: ![Discover a command](../Images/01-PowerShell-Environment/02-01-Command-Discovery.png) -->

### 4.2 Inspect help and aliases

``` powershell
Get-Help Get-Service -Examples
Get-Help Get-Service -Parameter Name
Get-Alias gsv
```

**Output interpretation:** Help may be incomplete locally; use Get-Help Get-Service -Online if necessary. The alias resolves to Get-Service.

**Screenshot to capture:** `02-02-Help-and-Alias.png` — show the command and relevant output.

<!-- Add after capture: ![Inspect help and aliases](../Images/01-PowerShell-Environment/02-02-Help-and-Alias.png) -->

## 5. Command Anatomy

`Get-Command -Verb Get -Noun Service`: the cmdlet retrieves command metadata; `-Verb` and `-Noun` constrain the search. In help syntax, square brackets denote optional syntax; inspect parameter details to distinguish optional parameters from optional parameter names.

## 6. Practical Considerations

Prefer full cmdlet names in documentation and scripts. Update-Help is optional and may require network access or elevation for system modules.

## 7. Key Takeaways

Use Get-Command to find a command, Get-Help to learn it and Get-Member to inspect returned objects.

## 8. References

[Get-Help](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/get-help) · [Get-Command](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/get-command)

[Return to repository README](../README.md)

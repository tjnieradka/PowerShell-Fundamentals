# Modules and Profiles

> Status: Draft — lab exercises pending verification unless explicitly noted.

## 1. Overview

Understand how commands are packaged and how startup configuration works.

## 2. Key Concepts

Modules provide related commands. Installed modules are not necessarily loaded. Profiles are optional scripts executed at startup; paths differ by user, host and PowerShell edition.

## 3. Common Commands

| Command                      | Purpose                                  |
|------------------------------|------------------------------------------|
| `Get-Module`                 | List loaded modules                      |
| `Get-Module -ListAvailable`  | List discoverable modules                |
| `Import-Module`              | Load a module                            |
| `$PROFILE | Select-Object *` | Inspect profile paths                    |
| `Test-Path $PROFILE`         | Check whether the current profile exists |

## 4. Hands-on Exercises

### 4.1 Inspect and load a built-in module

``` powershell
Get-Module
Get-Module -ListAvailable | Select-Object Name, Version
Import-Module Microsoft.PowerShell.Management
Get-Command -Module Microsoft.PowerShell.Management | Select-Object -First 10
```

**Output interpretation:** Compare loaded and available modules. Importing makes the module commands available.

**Screenshot to capture:** `03-01-Modules.png` — show the command and relevant output.

<!-- Add after capture: ![Inspect and load a built-in module](../Images/01-PowerShell-Environment/03-01-Modules.png) -->

### 4.2 Inspect profile locations

``` powershell
$PROFILE | Select-Object *
Test-Path $PROFILE
```

**Output interpretation:** False is normal if a profile has not been created. No profile changes are required.

**Screenshot to capture:** `03-02-Profiles.png` — show the command and relevant output.

<!-- Add after capture: ![Inspect profile locations](../Images/01-PowerShell-Environment/03-02-Profiles.png) -->

## 5. Command Anatomy

`Get-Module -ListAvailable | Select-Object Name, Version`: the switch changes discovery scope; the pipe passes module objects; Select-Object retains two properties.

## 6. Practical Considerations

Do not install unknown Gallery modules or mark repositories trusted merely to suppress prompts. Avoid modifying profiles on VANEC1-W2022. AD module and RSAT installation will be covered in the AD section.

## 7. Key Takeaways

Distinguish installed and loaded modules; know where startup customization resides.

## 8. References

[about_Modules](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_modules) · [about_Profiles](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_profiles)

[Return to repository README](../README.md)

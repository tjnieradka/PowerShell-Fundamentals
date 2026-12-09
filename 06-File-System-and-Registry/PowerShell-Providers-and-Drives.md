# PowerShell Providers and Drives

> Status: Draft — lab exercises pending verification.

## 1. Overview

Understand how PowerShell exposes different data stores through a consistent set of commands.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`.

## 2. Key Concepts

A provider exposes a data store; a PSDrive is a named entry point into it. FileSystem, Registry, Environment and Certificate are examples. HKLM: and HKCU: are registry drives, not disk volumes.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-PSProvider` | List available providers |
| `Get-PSDrive` | List PowerShell drives |
| `Get-ChildItem` | Enumerate child items |
| `Set-Location` | Change current location |

## 4. Hands-on Exercises

### 4.1 Discover providers and drives

```powershell
Get-PSProvider | Select-Object Name, Drives
Get-PSDrive | Select-Object Name, Provider, Root
```

**Output interpretation:** Compare provider names and drive roots. A PowerShell drive need not represent a physical disk.

**Screenshot to capture:** `01-01-Providers-and-Drives.png` — show commands and relevant output.

<!-- Add after capture: ![Discover providers and drives](../Images/06-File-System-and-Registry/01-01-Providers-and-Drives.png) -->

### 4.2 Navigate different data stores

```powershell
Get-ChildItem -Path HKLM:\SOFTWARE | Select-Object -First 8 Name
Get-ChildItem -Path Env: | Select-Object -First 8 Name
Set-Location HKLM:\SOFTWARE
Get-Location
Set-Location C:\PSLab
```

**Output interpretation:** The same item commands work across providers. Only environment variable names are displayed to avoid exposing values.

**Screenshot to capture:** `01-02-Provider-Navigation.png` — show commands and relevant output.

<!-- Add after capture: ![Navigate different data stores](../Images/06-File-System-and-Registry/01-02-Provider-Navigation.png) -->

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `HKLM:\SOFTWARE` | Registry provider path |
| `Get-ChildItem` | Enumerate children of the specified container |
| `-First 8` | Limit displayed objects |

## 6. Practical Considerations

Provider capabilities differ; not every cmdlet or parameter works with every provider. Avoid publishing environment variable values.

## 7. Key Takeaways

Recognize provider paths and use Get-PSDrive to discover available locations.

## 8. References

- [about_Providers](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_providers)
- [Get-PSDrive](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-psdrive)

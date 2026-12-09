# Registry Queries

> Status: Draft — lab exercises pending verification.

## 1. Overview

Read Windows configuration for support and inventory without changing registry settings.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`.

## 2. Key Concepts

Registry keys are containers; values are properties of keys. HKLM contains machine-wide configuration; HKCU represents the current user. A 64-bit console avoids unintended registry view differences.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-Item` | Inspect a key |
| `Get-ChildItem` | Enumerate subkeys |
| `Get-ItemProperty` | Read key values |
| `Get-ItemPropertyValue` | Read a specific value |
| `Test-Path` | Check key existence |

## 4. Hands-on Exercises

### 4.1 Read Windows version information

```powershell
$key = 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion'
Get-ItemProperty -LiteralPath $key |
    Select-Object DisplayVersion, CurrentBuild, UBR, EditionID
Get-ItemPropertyValue -LiteralPath $key -Name CurrentBuild
```

**Output interpretation:** CurrentBuild and UBR identify the build and revision. DisplayVersion is the release label.

**Screenshot to capture:** `04-01-Windows-Registry-Version.png` — show commands and relevant output.

<!-- Add after capture: ![Read Windows version information](../Images/06-File-System-and-Registry/04-01-Windows-Registry-Version.png) -->

### 4.2 Inspect Remote Desktop configuration

```powershell
$key = 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server'
Test-Path -LiteralPath $key
Get-ItemPropertyValue -LiteralPath $key -Name fDenyTSConnections
Get-ChildItem -LiteralPath $key | Select-Object -First 8 PSChildName
```

**Output interpretation:** fDenyTSConnections is normally 1 when incoming RDP is disabled and 0 when enabled. This alone does not prove RDP connectivity; policy, firewall and service state also matter.

**Screenshot to capture:** `04-02-RDP-Registry-Query.png` — show commands and relevant output.

<!-- Add after capture: ![Inspect Remote Desktop configuration](../Images/06-File-System-and-Registry/04-02-RDP-Registry-Query.png) -->

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `Get-ItemPropertyValue` | Retrieve the value data directly |
| `-LiteralPath $key` | Use the stored registry key path |
| `-Name fDenyTSConnections` | Specify the value name |

## 6. Practical Considerations

Read only. Do not change registry values or permissions. Avoid exporting entire keys, which may include sensitive data.

## 7. Key Takeaways

Use registry queries to verify targeted configuration values, not to assume complete service health.

## 8. References

- [Get-ItemProperty](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-itemproperty)
- [Get-ItemPropertyValue](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-itempropertyvalue)

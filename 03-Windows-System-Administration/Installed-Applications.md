# Installed Applications

> Status: Draft — lab exercises pending verification.

## 1. Overview

Build a practical software inventory for support and asset management.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 as the baseline. PowerShell 7 on Windows may also be used where the cmdlets are available. Start in `C:\PSLab`.

## 2. Key Concepts

Traditional desktop applications often register uninstall information in the registry. Machine-wide 64-bit and 32-bit registrations and current-user registrations may differ. Store applications use a separate package inventory.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-ItemProperty` | Read registry properties |
| `Get-AppxPackage` | List current-user packaged apps |
| `Export-Csv` | Export inventory |

## 4. Hands-on Exercises

### 4.1 Inventory registered desktop applications

```powershell
$paths = @(
    'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*'
    'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
    'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*'
)
$apps = Get-ItemProperty -Path $paths -ErrorAction SilentlyContinue |
    Where-Object {$_.DisplayName} |
    Select-Object DisplayName, DisplayVersion, Publisher |
    Sort-Object DisplayName
$apps | Select-Object -First 15 | Format-Table -AutoSize
```

**Output interpretation:** DisplayName identifies registered software; versions and publishers may be missing. HKCU refers to the account running PowerShell, not necessarily the affected user.

**Screenshot to capture:** `06-01-Application-Inventory.png` — show the command and relevant output.

<!-- Add after capture: ![Inventory registered desktop applications](../Images/03-Windows-System-Administration/06-01-Application-Inventory.png) -->

### 4.2 Export the inventory and inspect packaged apps

```powershell
$apps | Export-Csv C:\PSLab\InstalledApplications.csv -NoTypeInformation
Import-Csv C:\PSLab\InstalledApplications.csv | Select-Object -First 5
Get-AppxPackage | Select-Object -First 10 Name, Version
```

**Output interpretation:** CSV retains structured desktop application records. Appx output covers packages registered for the current user and is separate from the CSV.

**Screenshot to capture:** `06-02-Application-Export.png` — show the command and relevant output.

<!-- Add after capture: ![Export the inventory and inspect packaged apps](../Images/03-Windows-System-Administration/06-02-Application-Export.png) -->

## 5. Command Anatomy

| Component | Meaning |
|---|---|
| `$paths` | Array of registry paths |
| `Uninstall\*` | Enumerate registered uninstall subkeys |
| `$_.DisplayName` | Keep entries with a display name |
| `-NoTypeInformation` | Omit type metadata in CSV |

## 6. Practical Considerations

Use 64-bit Windows PowerShell 5.1. The optional missing registry paths are suppressed in this simple exercise; remove SilentlyContinue when diagnosing access errors. Avoid Win32_Product because queries can trigger MSI consistency checks. Registry inventory is not exhaustive and can include duplicates, components or stale entries. No registry values are changed.

## 7. Key Takeaways

Use registry queries for lightweight desktop software inventory and distinguish packaged apps from traditional installations.

## 8. References

- [Get-ItemProperty](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-itemproperty)
- [Get-AppxPackage](https://learn.microsoft.com/powershell/module/appx/get-appxpackage)
- [Export-Csv](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/export-csv)
- [Calculated Properties](../02-Objects-and-Pipelines/Calculated-Properties.md)

# System Information

> Status: Draft — lab exercises pending verification.

## 1. Overview

Collect a concise workstation inventory and establish a baseline before troubleshooting.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 as the baseline. PowerShell 7 on Windows may also be used where the cmdlets are available. Start in `C:\PSLab`.

## 2. Key Concepts

OS version, hardware configuration and uptime help determine compatibility and whether a restart may be relevant. Installed RAM and currently available RAM are different measurements.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-ComputerInfo` | Collect OS and system details |
| `Get-CimInstance` | Query structured management information |
| `New-TimeSpan` | Calculate elapsed time |

## 4. Hands-on Exercises

### 4.1 Identify the operating system and hardware

```powershell
Get-ComputerInfo | Select-Object CsName, WindowsProductName,
    OsDisplayVersion, OsBuildNumber, CsManufacturer, CsModel,
    @{Name='RAMGiB'; Expression={[math]::Round($_.CsTotalPhysicalMemory / 1GB, 2)}}
```

**Output interpretation:** Identify the computer, Windows release, build and installed RAM. WindowsProductName may report Windows 10 on some Windows 11 systems; use the build and display version as additional evidence.

**Screenshot to capture:** `01-01-System-Inventory.png` — show the command and relevant output.

<!-- Add after capture: ![Identify the operating system and hardware](../Images/03-Windows-System-Administration/01-01-System-Inventory.png) -->

### 4.2 Check uptime and available memory

```powershell
$os = Get-CimInstance -ClassName Win32_OperatingSystem
$os | Select-Object Caption, LastBootUpTime,
    @{Name='AvailableMiB'; Expression={[math]::Round($_.FreePhysicalMemory / 1KB, 2)}}
New-TimeSpan -Start $os.LastBootUpTime -End (Get-Date)
```

**Output interpretation:** FreePhysicalMemory is reported in KiB, not bytes; dividing by 1024 gives MiB. Uptime is elapsed time since the reported boot time.

**Screenshot to capture:** `01-02-Uptime-and-Memory.png` — show the command and relevant output.

<!-- Add after capture: ![Check uptime and available memory](../Images/03-Windows-System-Administration/01-02-Uptime-and-Memory.png) -->

## 5. Command Anatomy

| Component | Meaning |
|---|---|
| `Win32_OperatingSystem` | CIM class describing the running OS |
| `$os.LastBootUpTime` | Boot timestamp property |
| `New-TimeSpan -Start ... -End ...` | Calculate the interval between timestamps |

## 6. Practical Considerations

Read-only; repeat on VANEC1-W2022 if useful. Fast Startup can affect interpretation of boot time. Avoid publishing full Get-ComputerInfo output because it may include identifiers.

## 7. Key Takeaways

Use selected properties to build a concise inventory and distinguish installed memory from available memory.

## 8. References

- [Get-ComputerInfo](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-computerinfo)
- [Get-CimInstance](https://learn.microsoft.com/powershell/module/cimcmdlets/get-ciminstance)
- [Calculated Properties](../02-Objects-and-Pipelines/Calculated-Properties.md)

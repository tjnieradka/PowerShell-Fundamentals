# Hardware and OS Inventory

> Status: Draft — lab exercises pending verification.

## 1. Overview

Collect useful hardware and OS information for support and asset inventory.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`.

## 2. Key Concepts

Win32_ComputerSystem describes the computer; Win32_Processor describes CPU instances; Win32_BIOS describes firmware; Win32_OperatingSystem describes the OS. Virtual machines report virtual hardware. Capacity properties may use different units; check the class documentation.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Win32_ComputerSystem` | Manufacturer, model and RAM |
| `Win32_Processor` | CPU and core counts |
| `Win32_BIOS` | Firmware version |
| `Win32_OperatingSystem` | OS and memory information |

## 4. Hands-on Exercises

### 4.1 Collect hardware inventory

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Manufacturer, Model,
        @{Name='RAMGiB'; Expression={[math]::Round($_.TotalPhysicalMemory / 1GB, 2)}}
Get-CimInstance Win32_Processor |
    Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
Get-CimInstance Win32_BIOS |
    Select-Object Manufacturer, SMBIOSBIOSVersion
```

**Output interpretation:** RAM is reported in bytes and converted to GiB. Core and logical processor counts describe the CPU resources visible to the guest.

**Screenshot to capture:** `03-01-Hardware-Inventory.png` — show commands and relevant output.

<!-- Add after capture: ![Collect hardware inventory](../Images/07-WMI-and-CIM/03-01-Hardware-Inventory.png) -->

### 4.2 Combine OS and computer information

```powershell
$cs = Get-CimInstance Win32_ComputerSystem
$os = Get-CimInstance Win32_OperatingSystem
[pscustomobject]@{
    ComputerName = $cs.Name
    Model = $cs.Model
    OS = $os.Caption
    Build = $os.BuildNumber
    RAMGiB = [math]::Round($cs.TotalPhysicalMemory / 1GB, 2)
    FreeRAMGiB = [math]::Round($os.FreePhysicalMemory / 1MB, 2)
    LastBoot = $os.LastBootUpTime
} | Format-List
```

**Output interpretation:** The custom object combines two sources into one report. FreePhysicalMemory is in KiB, so dividing its numeric value by 1MB (1048576) converts KiB to GiB. It is not necessarily identical to Task Manager available memory.

**Screenshot to capture:** `03-02-Combined-System-Inventory.png` — show commands and relevant output.

<!-- Add after capture: ![Combine OS and computer information](../Images/07-WMI-and-CIM/03-02-Combined-System-Inventory.png) -->

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `[pscustomobject]` | Construct a report object |
| `@{ }` | Define named properties |
| `$cs.Model` | Read the computer system model |
| `$os.Caption` | Read the OS name |
| `Format-List` | Display the report vertically |

## 6. Practical Considerations

Read-only queries. Avoid publishing serial numbers, UUIDs or product identifiers. Do not use Win32_Product for software inventory.

## 7. Key Takeaways

Combine selected properties from multiple classes into a reusable inventory object.

## 8. References

- [Get-CimInstance](https://learn.microsoft.com/powershell/module/cimcmdlets/get-ciminstance)

# WMI and CIM Fundamentals

> Status: Draft — lab exercises pending verification.

## 1. Overview

Retrieve management information from Windows without changing configuration.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`.

## 2. Key Concepts

CIM (Common Information Model) defines a standard model for management data. WMI (Windows Management Instrumentation) is Windows infrastructure implementing management classes and providers. A namespace organizes classes; a class describes properties and methods; an instance represents a managed resource. The default namespace for Get-CimInstance is root/cimv2. Local CIM queries normally use local WMI infrastructure; remote CIM sessions use WS-Man by default. Get-WmiObject uses legacy WMI/DCOM for remote access and is not available in PowerShell 7.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-CimInstance` | Retrieve instances |
| `Get-CimClass` | Inspect class definitions |
| `Get-WmiObject` | Legacy Windows PowerShell query |

## 4. Hands-on Exercises

### 4.1 Compare modern and legacy queries

```powershell
Get-CimInstance -ClassName Win32_OperatingSystem |
    Select-Object Caption, Version, BuildNumber
Get-WmiObject -Class Win32_OperatingSystem |
    Select-Object Caption, Version, BuildNumber
```

**Output interpretation:** Both queries should describe the same operating system. Run the legacy example only in Windows PowerShell 5.1.

**Screenshot to capture:** `01-01-CIM-and-WMI-Comparison.png` — show commands and relevant output.

<!-- Add after capture: ![Compare modern and legacy queries](../Images/07-WMI-and-CIM/01-01-CIM-and-WMI-Comparison.png) -->

### 4.2 Inspect a CIM instance

```powershell
$os = Get-CimInstance -ClassName Win32_OperatingSystem
$os.GetType().FullName
$os.CimSystemProperties | Format-List
$os | Get-Member -MemberType Property | Select-Object -First 10 Name, Definition
```

**Output interpretation:** The object is a CimInstance. System properties identify its class and namespace; Get-Member exposes available properties.

**Screenshot to capture:** `01-02-CIM-Instance-Properties.png` — show commands and relevant output.

<!-- Add after capture: ![Inspect a CIM instance](../Images/07-WMI-and-CIM/01-02-CIM-Instance-Properties.png) -->

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `Get-CimInstance` | Retrieve management instances |
| `-ClassName` | Specify the class to query |
| `Win32_OperatingSystem` | Windows operating system class |
| `Select-Object` | Choose useful output properties |

## 6. Practical Considerations

Use CIM for new scripts. Legacy WMI is included for recognition only. Do not invoke management methods that change system state.

## 7. Key Takeaways

A class defines the data; an instance supplies actual values.

## 8. References

- [Get-CimInstance](https://learn.microsoft.com/powershell/module/cimcmdlets/get-ciminstance)
- [Get-CimClass](https://learn.microsoft.com/powershell/module/cimcmdlets/get-cimclass)

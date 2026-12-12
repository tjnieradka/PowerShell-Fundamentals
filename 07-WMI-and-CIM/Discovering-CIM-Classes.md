# Discovering CIM Classes

> Status: Draft — lab exercises pending verification.

## 1. Overview

Discover relevant management classes and retrieve only useful records.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`.

## 2. Key Concepts

Class names often start with Win32_. WQL (WMI Query Language) resembles SQL but queries management data, not a relational database. -Filter accepts a WQL WHERE expression without the WHERE keyword. -Query accepts a complete WQL query. Filtering at the provider reduces returned data.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-CimClass` | Discover classes and metadata |
| `Get-CimInstance -Filter` | Filter instances at source |
| `Get-CimInstance -Query` | Execute WQL query |

## 4. Hands-on Exercises

### 4.1 Discover classes and properties

```powershell
Get-CimClass -Namespace root/cimv2 -ClassName 'Win32_*Disk*' |
    Select-Object CimClassName
$class = Get-CimClass -ClassName Win32_LogicalDisk
$class.CimClassProperties | Select-Object Name, CimType
```

**Output interpretation:** The first query discovers disk-related classes; the second shows available properties and types, not actual disk values.

**Screenshot to capture:** `02-01-CIM-Class-Discovery.png` — show commands and relevant output.

<!-- Add after capture: ![Discover classes and properties](../Images/07-WMI-and-CIM/02-01-CIM-Class-Discovery.png) -->

### 4.2 Compare WQL filtering approaches

```powershell
Get-CimInstance -ClassName Win32_LogicalDisk -Filter "DriveType=3" |
    Select-Object DeviceID, Size, FreeSpace
Get-CimInstance -Query "SELECT DeviceID, Size, FreeSpace FROM Win32_LogicalDisk WHERE DriveType=3" |
    Select-Object DeviceID, Size, FreeSpace
Get-CimInstance -ClassName Win32_Service -Filter "Name LIKE '%audio%'" |
    Select-Object Name, State, StartMode
```

**Output interpretation:** DriveType 3 means local fixed disk. Both disk queries should return comparable results. WQL LIKE uses % as a wildcard, unlike PowerShell -like which uses *.

**Screenshot to capture:** `02-02-WQL-Filtering.png` — show commands and relevant output.

<!-- Add after capture: ![Compare WQL filtering approaches](../Images/07-WMI-and-CIM/02-02-WQL-Filtering.png) -->

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `-Query` | Accept a complete WQL statement |
| `SELECT` | Choose properties |
| `FROM Win32_LogicalDisk` | Identify the class |
| `WHERE DriveType=3` | Restrict returned instances |

## 6. Practical Considerations

Avoid enumerating every namespace unnecessarily. Class availability depends on Windows version and installed providers.

## 7. Key Takeaways

Discover classes and properties before constructing queries; filter at source when possible.

## 8. References

- [Get-CimClass](https://learn.microsoft.com/powershell/module/cimcmdlets/get-cimclass)
- [Get-CimInstance](https://learn.microsoft.com/powershell/module/cimcmdlets/get-ciminstance)

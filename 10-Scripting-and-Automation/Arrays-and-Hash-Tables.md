# Arrays and Hash Tables

> Status: Draft — lab exercises pending verification.

## 1. Overview

Arrays hold ordered collections. Hash tables store key-value pairs.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab` (if available). Run locally in the same session for each document. Use authorized lab systems only.

## 2. Key Concepts

Arrays are ordered collections with zero-based indexes. Hash tables associate unique keys with values; ordinary hash tables do not guarantee enumeration order. Custom objects expose named properties.

## 3. Common Syntax and Commands

| Component | Purpose |
|---|---|
| `@(...)` | Create an array |
| `[0]` | First array element |
| `-contains` | Test membership |
| `@{...}` | Create a hash table |
| `[pscustomobject]` | Create a structured object |

## 4. Hands-on Exercises

### 4.1 Work with arrays

```powershell
$computers = @("VANCL01-W11", "VANEC1-W2022")
$computers[0]
$computers.Count
$computers -contains "VANCL01-W11"
```

**Output interpretation:** Expect `VANCL01-W11`, `2` and `True` in that order.

**Screenshot to capture:** `02-01-Work-With-Arrays.png` — show commands and relevant output.

<!-- Add after capture: ![Work with arrays](../Images/10-Scripting-and-Automation/02-01-Work-With-Arrays.png) -->

### 4.2 Use a hash table

```powershell
$config = @{ Computer = "VANEC1-W2022"; Port = 5985 }
$config["Port"]
$config["Port"] = 5986
$config.GetEnumerator()
```

**Output interpretation:** The initial port is 5985; enumeration then shows Port 5986 and Computer. This changes only the in-memory hash table.

**Screenshot to capture:** `02-02-Use-A-Hash-Table.png` — show commands and relevant output.

<!-- Add after capture: ![Use a hash table](../Images/10-Scripting-and-Automation/02-02-Use-A-Hash-Table.png) -->

### 4.3 Build a reporting object

```powershell
[pscustomobject]@{ Computer = $env:COMPUTERNAME; Status = "Checked" }
```

**Output interpretation:** The object displays the local computer name and the literal status Checked; it does not perform a health check.

**Screenshot to capture:** `02-03-Build-A-Reporting-Object.png` — show commands and relevant output.

<!-- Add after capture: ![Build a reporting object](../Images/10-Scripting-and-Automation/02-03-Build-A-Reporting-Object.png) -->

**Independent practice:** Create a two-computer array and a custom inventory object.

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `$computers[0]` | Access first element |
| `$config["Port"]` | Access value by key |
| `[pscustomobject]@{...}` | Create named output properties |

## 6. Practical Considerations

Use arrays for lists of targets, hash tables for settings and custom objects for report rows. Review screenshots before publishing.

## 7. Key Takeaways

Arrays are ordered collections with zero-based indexes. Hash tables associate unique keys with values; ordinary hash tables do not guarantee enumeration order. Custom objects expose named properties.

## 8. References

- [Arrays](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Arrays?view=powershell-5.1)
- [Hash Tables](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Hash_Tables?view=powershell-5.1)
- [PSCustomObject](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_PSCustomObject?view=powershell-5.1)

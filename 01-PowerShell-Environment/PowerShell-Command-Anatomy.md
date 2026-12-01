# PowerShell Command Anatomy

> Status: Draft — lab exercises pending verification unless explicitly noted.

## 1. Overview

Read and construct commands as structured sentences, then combine them into object pipelines.

## 2. Key Concepts

A cmdlet name is typically Verb-Noun. Named parameters specify options and arguments supply values. Switches generally need no explicit value. A pipeline passes objects to compatible downstream commands; `$_` refers to the current object inside a pipeline script block.

## 3. Common Commands

| Command                     | Purpose                         |
|-----------------------------|---------------------------------|
| `Get-Service -Name Spooler` | Retrieve one service            |
| `Get-Service | Get-Member`  | Inspect object type and members |
| `Where-Object`              | Filter objects                  |
| `Sort-Object`               | Sort objects                    |
| `Select-Object`             | Select properties               |
| `Format-Table`              | Format for display              |
| `Export-Csv`                | Write structured data           |

## 4. Hands-on Exercises

### 4.1 Inspect a service object

``` powershell
Get-Service -Name Spooler
Get-Service -Name Spooler | Get-Member
```

**Output interpretation:** Identify the object type and properties such as Name and Status.

**Screenshot to capture:** `05-01-Service-Object.png` — show the command and relevant output.

<!-- Add after capture: ![Inspect a service object](../Images/01-PowerShell-Environment/05-01-Service-Object.png) -->

### 4.2 Build a pipeline incrementally

``` powershell
Get-Service | Where-Object {$_.Status -eq 'Running'}
Get-Service | Where-Object {$_.Status -eq 'Running'} |
    Sort-Object DisplayName |
    Select-Object Name, DisplayName, Status |
    Format-Table -AutoSize
```

**Output interpretation:** Only running services remain; rows are sorted by display name and show three properties.

**Screenshot to capture:** `05-02-Service-Pipeline.png` — show the command and relevant output.

<!-- Add after capture: ![Build a pipeline incrementally](../Images/01-PowerShell-Environment/05-02-Service-Pipeline.png) -->

### 4.3 Reuse objects for different outputs

``` powershell
$services = Get-Service | Where-Object Status -eq 'Running' |
    Select-Object Name, DisplayName, Status
$services | Format-Table -AutoSize
$services | Measure-Object
$services | Export-Csv -Path C:\PSLab\Services.csv -NoTypeInformation
```

**Output interpretation:** Compare display, count and structured CSV output. Open the CSV to verify the columns.

**Screenshot to capture:** `05-03-Service-Output.png` — show the command and relevant output.

<!-- Add after capture: ![Reuse objects for different outputs](../Images/01-PowerShell-Environment/05-03-Service-Output.png) -->

## 5. Command Anatomy

| Component                                 | Role                | Meaning                                       |
|-------------------------------------------|---------------------|-----------------------------------------------|
| `Get-Service`                             | Verb-Noun           | Retrieve service objects                      |
| `\|`                                      | Pipeline            | Pass objects onward                           |
| `Where-Object`                            | Filter              | Retain matching objects                       |
| `{$_.Status -eq 'Running'}`               | Script block        | Test each service                             |
| `$_`                                      | Automatic variable  | Current object                                |
| `.Status`                                 | Property access     | Read service status                           |
| `-eq`                                     | Comparison operator | Test equality                                 |
| `Sort-Object DisplayName`                 | Sort                | DisplayName is a positional property argument |
| `Select-Object Name, DisplayName, Status` | Projection          | Select three properties                       |
| `Format-Table -AutoSize`                  | Formatting          | Size display columns automatically            |

**Plain English:** Retrieve services, keep running ones, sort by display name, select three properties and display a table.

## 6. Practical Considerations

Filter at the source when supported. Keep formatting at the end of display pipelines; do not pipe Format-Table into Export-Csv. Not every command accepts pipeline input: consult Get-Help. The language analogy is a learning aid, not a formal grammar.

## 7. Key Takeaways

Retrieve → inspect → filter → sort → select → display or export. Understand the objects rather than memorizing complete pipelines.

## 8. References

[about_Pipelines](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_pipelines) · [about_Parameters](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_parameters)

[Return to repository README](../README.md)

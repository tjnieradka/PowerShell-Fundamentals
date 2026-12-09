# File and Folder Operations

> Status: Draft — lab exercises pending verification.

## 1. Overview

Practise routine file handling and finding diagnostic files.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`.

## 2. Key Concepts

File and directory objects expose properties such as Name, Length and LastWriteTime. -Path supports wildcards; -LiteralPath treats the path exactly as written.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `New-Item` | Create a directory |
| `Get-ChildItem` | List and search files |
| `Copy-Item / Move-Item` | Copy or relocate items |
| `Test-Path` | Check existence |
| `Remove-Item` | Remove an item |

## 4. Hands-on Exercises

### 4.1 Create and manipulate practice files

```powershell
$work = Join-Path C:\PSLab ('FilePractice-' + (Get-Date -Format 'yyyyMMdd-HHmmss-fff'))
New-Item -Path $work -ItemType Directory | Out-Null
Set-Content -LiteralPath "$work\sample.log" -Value 'Lab diagnostic entry'
Copy-Item -LiteralPath "$work\sample.log" -Destination "$work\copy.log"
Move-Item -LiteralPath "$work\copy.log" -Destination "$work\archive.log"
Get-ChildItem -LiteralPath $work
Test-Path -LiteralPath "$work\archive.log"
```

**Output interpretation:** The original and renamed copy should exist. The timestamped folder isolates each run. Keep the same session for exercise 4.2.

**Screenshot to capture:** `02-01-File-Operations.png` — show commands and relevant output.

<!-- Add after capture: ![Create and manipulate practice files](../Images/06-File-System-and-Registry/02-01-File-Operations.png) -->

### 4.2 Find logs and preview deletion

```powershell
Get-ChildItem -LiteralPath $work -Filter '*.log' -File -Recurse |
    Sort-Object LastWriteTime -Descending |
    Select-Object Name, Length, LastWriteTime
Remove-Item -LiteralPath "$work\archive.log" -WhatIf
```

**Output interpretation:** Length is in bytes. WhatIf previews removal without deleting the file.

**Screenshot to capture:** `02-02-File-Search-and-WhatIf.png` — show commands and relevant output.

<!-- Add after capture: ![Find logs and preview deletion](../Images/06-File-System-and-Registry/02-02-File-Search-and-WhatIf.png) -->

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `-LiteralPath` | Use the exact directory path |
| `-Filter *.log` | Filter by filename at the provider |
| `-File -Recurse` | Return files including those in subdirectories |
| `-WhatIf` | Preview the proposed action |

## 6. Practical Considerations

Do not remove files outside the practice directory. Avoid broad recursive deletion and unnecessary -Force. The exercise leaves the sample files intact.

## 7. Key Takeaways

Use provider-side filtering and verify paths before modifying files.

## 8. References

- [Get-ChildItem](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-childitem)
- [Copy-Item](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/copy-item)
- [Remove-Item](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/remove-item)

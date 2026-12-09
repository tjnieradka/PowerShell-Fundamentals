# Text Log Analysis

> Status: Draft — lab exercises pending verification.

## 1. Overview

Search the WindowsUpdate.log generated in section 03 without manually scrolling through the entire file.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Use an elevated session for Security log access.

## 2. Key Concepts

Text logs contain lines rather than structured event objects. Select-String returns MatchInfo objects with properties such as LineNumber, Line and Path. Keyword matches are clues, not confirmed failures.

## 3. Common Commands

| Command or component | Purpose |
|---|---|
| `Get-Content` | Read file contents or tail |
| `Select-String` | Search text using patterns |
| `Select-Object` | Select matching lines and metadata |

## 4. Hands-on Exercises

### 4.1 Inspect the end of the update log

```powershell
$log = 'C:\PSLab\WindowsUpdate.log'
Test-Path -LiteralPath $log -PathType Leaf
# Continue only if True; otherwise generate the log as in section 03.
Get-Content -LiteralPath $log -Tail 10
```

**Output interpretation:** Shows the final ten lines of the saved snapshot. These are not guaranteed to be the latest events by timestamp.

**Screenshot to capture:** `04-01-Update-Log-Tail.png` — show the command and relevant output.

<!-- Add after capture: ![Inspect the end of the update log](../Images/04-Event-Logs-and-Troubleshooting/04-01-Update-Log-Tail.png) -->

### 4.2 Search for possible errors

```powershell
Select-String -LiteralPath $log -Pattern 'error', 'failed' -SimpleMatch |
    Select-Object -Last 10 LineNumber, Line |
    Format-List
```

**Output interpretation:** Inspect the matching lines. Words such as error can appear in benign messages. No matches does not establish update health.

**Screenshot to capture:** `04-02-Update-Log-Search.png` — show the command and relevant output.

<!-- Add after capture: ![Search for possible errors](../Images/04-Event-Logs-and-Troubleshooting/04-02-Update-Log-Search.png) -->

### 4.3 Read surrounding context (optional)

```powershell
Select-String -LiteralPath $log -Pattern 'failed' -SimpleMatch -Context 2,2 |
    Select-Object -Last 3
```

**Output interpretation:** Displays matching lines with up to two preceding and two following lines. If no matches exist, use a keyword present in your log.

## 5. Command Anatomy

| Command or component | Purpose |
|---|---|
| `-LiteralPath` | Use the exact file path without wildcard interpretation |
| `-SimpleMatch` | Search literal strings rather than regular expressions |
| `-Last 10` | Keep the last ten matching objects |
| `-Context 2,2` | Include surrounding lines |

## 6. Practical Considerations

If the file is missing, run `Get-WindowsUpdateLog -LogPath C:\PSLab\WindowsUpdate.log` as in section 03. The file is a snapshot; Get-Content -Wait is more useful for actively appended logs. Do not publish the full log. Review screenshots for identifiers and internal URLs.

## 7. Key Takeaways

Use tail for a quick view, search for clues and inspect context before interpreting a match.

## 8. References

- [Get-Content](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-content)
- [Select-String](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/select-string)
- [Windows Updates](../03-Windows-System-Administration/Windows-Updates.md)

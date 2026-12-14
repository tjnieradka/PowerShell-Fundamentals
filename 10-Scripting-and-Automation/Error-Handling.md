# Error Handling

> Status: Draft — lab exercises pending verification.

## 1. Overview

Try/catch handles terminating errors. Many cmdlets produce nonterminating errors unless ErrorAction Stop is specified.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab` (if available). Run locally in the same session for each document. Use authorized lab systems only.

## 2. Key Concepts

Try/catch handles terminating errors. ErrorAction Stop promotes nonterminating cmdlet errors to terminating errors for that invocation. Finally runs when control leaves the try/catch construct in normal execution.

## 3. Common Syntax and Commands

| Component | Purpose |
|---|---|
| `try` | Run protected operation |
| `catch` | Handle terminating error |
| `finally` | Run finalization code |
| `-ErrorAction Stop` | Promote nonterminating errors |
| `Write-Warning` | Emit warning message |

## 4. Hands-on Exercises

### 4.1 Handle a missing service

```powershell
try {
    Get-Service -Name "NonexistentLabService" -ErrorAction Stop
} catch {
    Write-Warning $_.Exception.Message
} finally {
    Write-Verbose "Check finished" -Verbose
}
```

**Output interpretation:** The deliberately nonexistent service produces a warning rather than an unhandled error. The verbose completion message follows.

**Screenshot to capture:** `06-01-Handle-A-Missing-Service.png` — show commands and relevant output.

<!-- Add after capture: ![Handle a missing service](../Images/10-Scripting-and-Automation/06-01-Handle-A-Missing-Service.png) -->

### 4.2 Continue processing after failure

```powershell
foreach ($name in "WinRM", "NonexistentLabService", "Spooler") {
    try {
        Get-Service -Name $name -ErrorAction Stop
    } catch {
        Write-Warning "Unable to query $name : $($_.Exception.Message)"
    }
}
```

**Output interpretation:** WinRM and Spooler return service objects if present; the missing service produces a warning and the loop continues.

**Screenshot to capture:** `06-02-Continue-Processing-After-Failure.png` — show commands and relevant output.

<!-- Add after capture: ![Continue processing after failure](../Images/10-Scripting-and-Automation/06-02-Continue-Processing-After-Failure.png) -->

**Independent practice:** Capture the warning and successful results. Do not silently suppress unexpected errors.

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `-ErrorAction Stop` | Make a cmdlet error catchable |
| `$_.Exception.Message` | Read error message from current error record |
| `catch` inside `foreach` | Handle each item separately |

## 6. Practical Considerations

Do not silently suppress unexpected errors. A handled error is not evidence that the underlying operation succeeded. Review screenshots before publishing.

## 7. Key Takeaways

Try/catch handles terminating errors. ErrorAction Stop promotes nonterminating cmdlet errors to terminating errors for that invocation. Finally runs when control leaves the try/catch construct in normal execution.

## 8. References

- [Try Catch Finally](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Try_Catch_Finally?view=powershell-5.1)
- [CommonParameters](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_CommonParameters?view=powershell-5.1)

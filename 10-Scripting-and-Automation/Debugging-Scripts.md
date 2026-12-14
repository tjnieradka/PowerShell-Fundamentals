# Debugging Scripts

> Status: Draft — lab exercises pending verification.

## 1. Overview

Debugging helps inspect execution flow and variable values without guessing.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab` (if available). Run locally in the same session for each document. Use authorized lab systems only.

## 2. Key Concepts

Breakpoints pause script execution so variables and execution flow can be inspected. Stepping executes code incrementally.

## 3. Common Syntax and Commands

| Component | Purpose |
|---|---|
| `Set-PSBreakpoint` | Set breakpoint |
| `&` | Invoke script path |
| `s` | Step into |
| `c` | Continue |
| `Remove-PSBreakpoint` | Remove breakpoint |

## 4. Hands-on Exercises

### 4.1 Create a small test script

```powershell
$path = Join-Path $env:TEMP ("Lab-Debug-{0}.ps1" -f [guid]::NewGuid())
@'
$threshold = 20
$free = 18
$free -lt $threshold
'@ | Set-Content -Path $path
$path
Get-Content -LiteralPath $path
```

**Output interpretation:** A three-line test script is created at a unique temporary path. Display the path and content to verify it.

**Screenshot to capture:** `07-01-Create-A-Small-Test-Script.png` — show commands and relevant output.

<!-- Add after capture: ![Create a small test script](../Images/10-Scripting-and-Automation/07-01-Create-A-Small-Test-Script.png) -->

### 4.2 Set a breakpoint and run

```powershell
$bp = Set-PSBreakpoint -Script $path -Line 3
& $path
```

**Output interpretation:** At the debugger prompt enter `$free` and `$threshold` separately; expect 18 and 20. Enter `c` to continue; the script returns True.

**Screenshot to capture:** `07-02-Set-A-Breakpoint-And-Run.png` — show commands and relevant output.

<!-- Add after capture: ![Set a breakpoint and run](../Images/10-Scripting-and-Automation/07-02-Set-A-Breakpoint-And-Run.png) -->

### 4.3 Clean up

```powershell
Remove-PSBreakpoint -Breakpoint $bp
Remove-Item -LiteralPath $path
```

**Output interpretation:** The specific breakpoint and temporary script are removed; successful cleanup normally produces no output.

**Screenshot to capture:** `07-03-Clean-Up.png` — show commands and relevant output.

<!-- Add after capture: ![Clean up](../Images/10-Scripting-and-Automation/07-03-Clean-Up.png) -->

**Independent practice:** Capture the debugger prompt and variable inspection. Use a unique filename if the example path already exists.

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `-Script $path -Line 3` | Pause before the comparison |
| `& $path` | Execute the script |
| `$bp` | Store the breakpoint object for cleanup |

## 6. Practical Considerations

Run in the same local session. Follow the existing execution policy; do not bypass it to run the exercise. Remove only the generated file and breakpoint. Review screenshots before publishing.

## 7. Key Takeaways

Breakpoints pause script execution so variables and execution flow can be inspected. Stepping executes code incrementally.

## 8. References

- [Debuggers](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Debuggers?view=powershell-5.1)
- [Operators](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Operators?view=powershell-5.1)

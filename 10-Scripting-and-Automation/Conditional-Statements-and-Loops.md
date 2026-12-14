# Conditional Statements and Loops

> Status: Draft — lab exercises pending verification.

## 1. Overview

Conditions select a code path; loops repeat operations over collections or while a condition holds.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab` (if available). Run locally in the same session for each document. Use authorized lab systems only.

## 2. Key Concepts

Conditions choose a branch; loops repeat operations. The foreach statement iterates a collection, whereas ForEach-Object processes pipeline input.

## 3. Common Syntax and Commands

| Component | Purpose |
|---|---|
| `if`, `else` | Choose a branch |
| `elseif` | Test an additional condition |
| `foreach` | Iterate a collection |
| `ForEach-Object` | Process pipeline input |
| `while` | Repeat while condition is true |
| `++` | Increment a variable |

## 4. Hands-on Exercises

### 4.1 Use if and else

```powershell
$freePercent = 18
if ($freePercent -lt 20) {
    "Low disk space"
} else {
    "Disk space OK"
}
```

**Output interpretation:** At 18 percent the low-space branch runs. Change the value to 25 and rerun to observe the other branch.

**Screenshot to capture:** `04-01-Use-If-And-Else.png` — show commands and relevant output.

<!-- Add after capture: ![Use if and else](../Images/10-Scripting-and-Automation/04-01-Use-If-And-Else.png) -->

### 4.2 Loop through computers

```powershell
$computers = "VANCL01-W11", "VANEC1-W2022"
foreach ($computer in $computers) {
    Test-Connection -ComputerName $computer -Count 1 -Quiet |
        ForEach-Object { [pscustomobject]@{ Computer = $computer; Ping = $_ } }
}
```

**Output interpretation:** Each computer produces a row with its name and a Boolean ping result. False does not prove the computer is offline.

**Screenshot to capture:** `04-02-Loop-Through-Computers.png` — show commands and relevant output.

<!-- Add after capture: ![Loop through computers](../Images/10-Scripting-and-Automation/04-02-Loop-Through-Computers.png) -->

### 4.3 Use a bounded while loop

```powershell
$attempt = 1
while ($attempt -le 3) {
    "Attempt $attempt"
    $attempt++
}
```

**Output interpretation:** Expect Attempt 1, Attempt 2 and Attempt 3; the loop stops when the counter reaches 4.

**Screenshot to capture:** `04-03-Use-A-Bounded-While-Loop.png` — show commands and relevant output.

<!-- Add after capture: ![Use a bounded while loop](../Images/10-Scripting-and-Automation/04-03-Use-A-Bounded-While-Loop.png) -->

**Independent practice:** Change the threshold and test both branches; capture the computer connectivity results.

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `foreach ($computer in $computers)` | Bind each element to a loop variable |
| `-Quiet` | Return Boolean ping result |
| `$_` | Current pipeline result |
| `$attempt++` | Advance the counter |

## 6. Practical Considerations

Use bounded loops and test both branches. The 20 percent threshold is illustrative, not an operational standard. Review screenshots before publishing.

## 7. Key Takeaways

Conditions choose a branch; loops repeat operations. The foreach statement iterates a collection, whereas ForEach-Object processes pipeline input.

## 8. References

- [If](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_If?view=powershell-5.1)
- [Foreach](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_Foreach?view=powershell-5.1)
- [While](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_While?view=powershell-5.1)

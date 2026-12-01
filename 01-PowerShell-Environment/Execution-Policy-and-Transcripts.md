# Execution Policy and Transcripts

> Status: Draft — lab exercises pending verification unless explicitly noted.

## 1. Overview

Inspect script execution settings and record a reproducible lab session.

## 2. Key Concepts

Execution policy is a safety feature, not a security boundary. Scope precedence is MachinePolicy, UserPolicy, Process, CurrentUser, LocalMachine. A transcript records session activity and can contain sensitive data.

## 3. Common Commands

| Command                     | Purpose                  |
|-----------------------------|--------------------------|
| `Get-ExecutionPolicy -List` | Display all scopes       |
| `Get-ExecutionPolicy`       | Display effective policy |
| `Start-Transcript`          | Begin recording          |
| `Stop-Transcript`           | End recording            |

## 4. Hands-on Exercises

### 4.1 Inspect execution policy

``` powershell
Get-ExecutionPolicy -List
Get-ExecutionPolicy
```

**Output interpretation:** Compare effective policy with configured scopes. Undefined means no policy is configured at that scope.

**Screenshot to capture:** `04-01-Execution-Policy.png` — show the command and relevant output.

<!-- Add after capture: ![Inspect execution policy](../Images/01-PowerShell-Environment/04-01-Execution-Policy.png) -->

### 4.2 Record a short session

``` powershell
Set-Location C:\PSLab
Start-Transcript -Path .\Lab-Transcript.txt
Get-Date
Get-Service -Name Spooler
Stop-Transcript
Get-Content .\Lab-Transcript.txt -Tail 15
```

**Output interpretation:** Inspect the recorded command output and transcript end marker. Use a new filename if retaining an earlier session.

**Screenshot to capture:** `04-02-Transcript.png` — show the command and relevant output.

<!-- Add after capture: ![Record a short session](../Images/01-PowerShell-Environment/04-02-Transcript.png) -->

## 5. Command Anatomy

`Start-Transcript -Path .\Lab-Transcript.txt`: Start is the verb; Transcript is the noun; Path identifies the output file relative to the current directory.

## 6. Practical Considerations

Do not change policy merely to run these exercises. If scripts are blocked later, inspect policy and organizational requirements first. Never publish raw transcripts without review.

## 7. Key Takeaways

Check effective policy before running scripts; stop transcripts when finished; sanitize captured output.

## 8. References

[about_Execution_Policies](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_execution_policies) · [Start-Transcript](https://learn.microsoft.com/powershell/module/microsoft.powershell.host/start-transcript)

[Return to repository README](../README.md)

# Interactive Remote Sessions

> Status: Draft — lab exercises pending verification.

## 1. Overview

Use an interactive remote shell to inspect a server and practise reusable sessions.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Remote target: VANEC1-W2022; VANDC1-W2022 only where specified. Use an authorized domain account.

## 2. Key Concepts

Enter-PSSession changes the interactive context to the remote host. New-PSSession creates a reusable connection without changing the local prompt. Invoke-Command executes a script block through that connection.

## 3. Common Commands

| Command or component | Purpose |
|---|---|
| `Enter-PSSession` | Enter remote shell |
| `Exit-PSSession` | Return to local shell |
| `New-PSSession` | Create reusable session |
| `Invoke-Command` | Execute remote commands |
| `Remove-PSSession` | Close session |

## 4. Hands-on Exercises

### 4.1 Open a remote session

Run on VANCL01-W11; continue only if connection succeeds.

```powershell
Enter-PSSession -ComputerName VANEC1-W2022
```

**Output interpretation:** The prompt should include VANEC1-W2022. Current credentials are used by default; local elevation alone does not grant remote access.

**Screenshot to capture:** `02-01-Enter-PSSession.png` — show commands and relevant output.

<!-- Add after capture: ![Open a remote session](../Images/09-Remote-Administration/02-01-Enter-PSSession.png) -->

### 4.2 Inspect the remote system

Run inside the remote session.

```powershell
hostname
Get-Service -Name WinRM
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, LastBootUpTime
```

**Output interpretation:** hostname confirms the execution host. WinRM status, OS caption and last boot time describe the remote server, not the client.

**Screenshot to capture:** `02-02-Remote-System-Inspection.png` — show commands and relevant output.

<!-- Add after capture: ![Inspect the remote system](../Images/09-Remote-Administration/02-02-Remote-System-Inspection.png) -->

### 4.3 Exit and manage persistent sessions

Exit the interactive session first; remaining commands run on VANCL01-W11.

```powershell
Exit-PSSession
$s = New-PSSession -ComputerName VANEC1-W2022
Invoke-Command -Session $s -ScriptBlock { hostname }
Remove-PSSession -Session $s
```

**Output interpretation:** Exit-PSSession restores the local prompt. The hostname returned by Invoke-Command identifies the remote host. Remove-PSSession closes the reusable session.

**Screenshot to capture:** `02-03-Persistent-Session.png` — show commands and relevant output.

<!-- Add after capture: ![Exit and manage persistent sessions](../Images/09-Remote-Administration/02-03-Persistent-Session.png) -->

## 5. Command Anatomy

| Command or component | Purpose |
|---|---|
| `-ComputerName` | Specify remote target |
| `-Session $s` | Reuse the session stored in a variable |
| `-ScriptBlock { hostname }` | Define the command executed remotely |

## 6. Practical Considerations

Use authorized domain credentials and hostnames. If connection fails, use Remote-Connection-Troubleshooting.md. Close sessions when finished; do not perform configuration changes in the remote shell for this exercise.

## 7. Key Takeaways

Always verify the execution host before running administrative commands.

## 8. References

- [Enter-PSSession](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/enter-pssession)
- [New-PSSession](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/new-pssession)
- [Invoke-Command](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/invoke-command)
- [Remove-PSSession](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/remove-pssession)

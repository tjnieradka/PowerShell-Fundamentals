# WinRM and Remoting Setup

> Status: Draft — lab exercises pending verification.

## 1. Overview

Inspect and verify Windows PowerShell remoting before making configuration changes.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Remote target: VANEC1-W2022; VANDC1-W2022 only where specified. Use an authorized domain account.

## 2. Key Concepts

WinRM implements WS-Management. Windows PowerShell remoting uses WinRM listeners and session configurations. In a domain, Kerberos normally authenticates connections using hostnames. TCP 5985 is HTTP; 5986 is HTTPS when configured. Kerberos protects message content even over HTTP.

## 3. Common Commands

| Command or component | Purpose |
|---|---|
| `Get-Service` | Inspect service status |
| `winrm enumerate` | List listeners |
| `Get-NetConnectionProfile` | Inspect network category |
| `Enable-PSRemoting` | Configure remoting |
| `Test-WSMan` | Test WS-Management |
| `Test-NetConnection` | Test TCP connectivity |

## 4. Hands-on Exercises

### 4.1 Inspect target configuration

Run locally on VANEC1-W2022 in an elevated session.

```powershell
Get-Service WinRM
winrm enumerate winrm/config/listener
Get-NetConnectionProfile
```

**Output interpretation:** Running indicates WinRM is active. Listener output identifies transport, port and listening addresses. DomainAuthenticated indicates a domain network profile; it does not prove remoting authorization.

**Screenshot to capture:** `01-01-WinRM-Configuration.png` — show commands and relevant output.

<!-- Add after capture: ![Inspect target configuration](../Images/09-Remote-Administration/01-01-WinRM-Configuration.png) -->

### 4.2 Enable remoting if required (optional)

Run locally on VANEC1-W2022 elevated, only if remoting is not already configured. Otherwise skip this change.

```powershell
Enable-PSRemoting -Force
```

**Output interpretation:** The command configures WinRM, listeners, firewall exceptions and PowerShell endpoints. Successful completion is not proof that the client can connect; verify in the next exercise.

**Screenshot to capture:** `01-02-Enable-Remoting.png` — show commands and relevant output.

<!-- Add after capture: ![Enable remoting if required (optional)](../Images/09-Remote-Administration/01-02-Enable-Remoting.png) -->

### 4.3 Test from the client

Run on VANCL01-W11.

```powershell
Test-WSMan VANEC1-W2022
Test-NetConnection VANEC1-W2022 -Port 5985
```

**Output interpretation:** Test-WSMan returns service identity information if the endpoint responds. TcpTestSucceeded True confirms TCP 5985 reachability, not authorization to execute commands.

**Screenshot to capture:** `01-03-WinRM-Connectivity.png` — show commands and relevant output.

<!-- Add after capture: ![Test from the client](../Images/09-Remote-Administration/01-03-WinRM-Connectivity.png) -->

## 5. Command Anatomy

| Command or component | Purpose |
|---|---|
| `-Force` | Suppress confirmation prompts |
| `-Port 5985` | Test the default HTTP listener |
| `winrm/config/listener` | Identify the listener configuration resource |

## 6. Practical Considerations

Your existing CIM session may already indicate working WinRM; verify PowerShell endpoints separately. Do not disable the firewall, set broad TrustedHosts entries or enable remoting on the DC solely for this exercise. Use section 4.3 even if 4.2 is skipped.

## 7. Key Takeaways

Distinguish service availability, TCP connectivity and permission to execute remote commands.

## 8. References

- [Enable-PSRemoting](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/enable-psremoting)
- [Test-WSMan](https://learn.microsoft.com/powershell/module/microsoft.wsman.management/test-wsman)
- [about_Remote_Requirements](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_remote_requirements)

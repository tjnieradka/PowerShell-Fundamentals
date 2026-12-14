# Remote Connection Troubleshooting

> Status: Draft — lab exercises pending verification.

## 1. Overview

Diagnose remote connection failures systematically from DNS through authentication and logs.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Remote target: VANEC1-W2022; VANDC1-W2022 only where specified. Use an authorized domain account.

## 2. Key Concepts

DNS resolution, TCP connectivity, WS-Management response and authorization are separate checks. A second-hop failure occurs when a remote session cannot access another resource; it is distinct from failure to establish the first session.

## 3. Common Commands

| Command or component | Purpose |
|---|---|
| `Resolve-DnsName` | Resolve target hostname |
| `Test-NetConnection` | Test TCP port |
| `Test-WSMan` | Test WinRM response |
| `Get-Service` | Inspect service |
| `Test-ComputerSecureChannel` | Check domain member trust |
| `Get-WinEvent` | Review diagnostic events |

## 4. Hands-on Exercises

### 4.1 Check DNS and TCP connectivity

Run on VANCL01-W11.

```powershell
Resolve-DnsName VANEC1-W2022
Test-NetConnection VANEC1-W2022 -Port 5985
Test-WSMan VANEC1-W2022
```

**Output interpretation:** DNS should resolve VANEC1-W2022 to its lab address. TcpTestSucceeded True confirms port reachability. Test-WSMan confirms a WS-Management response; neither proves session authorization. Ping alone is insufficient.

![Check DNS and TCP connectivity](../Images/09-Remote-Administration/04-01-Remote-Connectivity-Checks.png)

### 4.2 Inspect the target locally

Run elevated on VANEC1-W2022.

```powershell
Get-Service WinRM
winrm enumerate winrm/config/listener
Get-NetFirewallRule -Name "WINRM*" | Select-Object Name, Enabled, Profile
```

**Output interpretation:** Check WinRM status, listener transport and port, and enabled firewall rules. A matching enabled rule must also apply to the active network profile and traffic scope.

**Screenshot to capture:** `04-02-Target-WinRM-Checks.png` — show commands and relevant output.

<!-- Add after capture: ![Inspect the target locally](../Images/09-Remote-Administration/04-02-Target-WinRM-Checks.png) -->

### 4.3 Check domain authentication

Run elevated on VANCL01-W11, not on the DC.

```powershell
whoami
klist
Test-ComputerSecureChannel -Verbose
```

**Output interpretation:** whoami identifies the current account; klist lists cached Kerberos tickets (absence of a specific ticket is not proof of failure). True from Test-ComputerSecureChannel indicates the member computer trust test succeeded, not that the user has remote access.

**Lab observation and resolution:** Although domain controller discovery, Kerberos ticket availability, Netlogon service status and time synchronization checks were successful, `Test-ComputerSecureChannel` consistently returned `False`.

The computer's secure channel was successfully repaired using `Test-ComputerSecureChannel -Repair` with authorized domain administrator credentials. Removing and rejoining the computer to the domain was not required.

VMware virtual machine suspension was suspected as a contributing factor, but the underlying root cause was not conclusively established.

![Check domain authentication](../Images/09-Remote-Administration/04-03a1-Domain-Authentication-Checks.png)

![Check domain authentication](../Images/09-Remote-Administration/04-03a2-Domain-Authentication-Checks.png)

![Run diagnostics](../Images/09-Remote-Administration/04-03b-Secure-Channel-Diagnostics.png)

![Check domain authentication again](../Images/09-Remote-Administration/04-03c-Secure-Channel-Failure.png)

![Repair secure channel](../Images/09-Remote-Administration/04-03d-Secure-Channel-Repair.png) 

![Check domain authentication again](../Images/09-Remote-Administration/04-03e-Secure-Channel-Verification.png)

### 4.4 Review WinRM event logs

Run on the relevant client or target; use elevation if required.

```powershell
Get-WinEvent -LogName Microsoft-Windows-WinRM/Operational -MaxEvents 10
```

**Output interpretation:** Inspect timestamps, IDs and messages around the connection attempt. Recent events may be informational; no matching errors does not establish that remoting is healthy.

![Review WinRM event logs](../Images/09-Remote-Administration/04-04-WinRM-Events.png)

## 5. Command Anatomy

| Command or component | Purpose |
|---|---|
| `-Port 5985` | Test the WinRM HTTP port |
| `-Name "WINRM*"` | Match firewall rule names |
| `-Verbose` | Show diagnostic detail |
| `-LogName` | Choose event channel |
| `-MaxEvents 10` | Limit recent events |

## 6. Practical Considerations

Use hostnames for normal Kerberos authentication. Document a genuine failed connection if available; otherwise record the successful baseline. Do not deliberately break trust, weaken firewall rules or use -Repair merely to produce evidence. Review logs and screenshots for sensitive identifiers.

## 7. Key Takeaways

Troubleshoot in layers and correlate errors with the relevant host and time.

## 8. References

- [Test-WSMan](https://learn.microsoft.com/powershell/module/microsoft.wsman.management/test-wsman)
- [Test-ComputerSecureChannel](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/test-computersecurechannel)
- [about_Remote_Troubleshooting](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_remote_troubleshooting)
- [Get-WinEvent](https://learn.microsoft.com/powershell/module/microsoft.powershell.diagnostics/get-winevent)

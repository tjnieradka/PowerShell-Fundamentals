# One to Many Administration

> Status: Draft — lab exercises pending verification.

## 1. Overview

Collect read-only inventory and service information from multiple servers in one operation.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Remote target: VANEC1-W2022; VANDC1-W2022 only where specified. Use an authorized domain account.

## 2. Key Concepts

Invoke-Command can target an array of computers. Remote results are generally deserialized objects; properties remain useful but original methods may be unavailable. PSComputerName identifies the source. The using scope passes local values into a remote script block.

## 3. Common Commands

| Command or component | Purpose |
|---|---|
| `Invoke-Command` | Execute on multiple targets |
| `Get-CimInstance` | Retrieve OS inventory |
| `Get-Service` | Inspect service status |
| `Select-Object` | Choose report fields |

## 4. Hands-on Exercises

### 4.1 Collect inventory from multiple servers

Run on VANCL01-W11. Include the DC only if remoting is already authorized and working there.

```powershell
$computers = "VANEC1-W2022", "VANDC1-W2022"
Invoke-Command -ComputerName $computers -ScriptBlock {
    Get-CimInstance Win32_OperatingSystem |
        Select-Object Caption, LastBootUpTime
} | Select-Object PSComputerName, Caption, LastBootUpTime
```

**Output interpretation:** Each successful target returns its OS caption and boot time. PSComputerName identifies the source. Output order may vary; missing rows or errors require separate investigation.

**Screenshot to capture:** `03-01-Multi-Server-Inventory.png` — show commands and relevant output.

<!-- Add after capture: ![Collect inventory from multiple servers](../Images/09-Remote-Administration/03-01-Multi-Server-Inventory.png) -->

### 4.2 Pass a local variable to remote commands

Continue in the same local session; $computers must still be defined.

```powershell
$service = "WinRM"
Invoke-Command -ComputerName $computers -ScriptBlock {
    Get-Service -Name $using:service
} -ThrottleLimit 2
```

**Output interpretation:** The WinRM service status is returned from each reachable target. $using:service supplies the local service name. ThrottleLimit 2 allows up to two concurrent connections, not two total targets.

**Screenshot to capture:** `03-02-Remote-Service-Status.png` — show commands and relevant output.

<!-- Add after capture: ![Pass a local variable to remote commands](../Images/09-Remote-Administration/03-02-Remote-Service-Status.png) -->

## 5. Command Anatomy

| Command or component | Purpose |
|---|---|
| `-ComputerName $computers` | Supply an array of targets |
| `-ScriptBlock` | Define remote work |
| `$using:service` | Reference a local variable remotely |
| `-ThrottleLimit 2` | Limit concurrent connections |
| `PSComputerName` | Identify source computer |

## 6. Practical Considerations

If DC remoting is unavailable, use only VANEC1-W2022 and document the limitation. Do not enable remoting on the DC just to obtain a second row. Keep operations read-only and review errors as well as successful results.

## 7. Key Takeaways

One-to-many remoting combines remote execution with structured inventory and source attribution.

## 8. References

- [Invoke-Command](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/invoke-command)
- [about_Remote_Variables](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_remote_variables)
- [about_Remote_Output](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_remote_output)

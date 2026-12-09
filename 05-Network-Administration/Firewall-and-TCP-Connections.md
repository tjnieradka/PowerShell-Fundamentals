# Firewall and TCP Connections

> Status: Draft — lab exercises pending verification.

## 1. Overview

Inspect Windows Firewall configuration and identify processes associated with TCP endpoints.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Use an elevated console for firewall inspection.

## 2. Key Concepts

Domain, Private and Public profiles have separate settings. Firewall rules describe allowed or blocked traffic; listening sockets indicate services awaiting connections. A listener does not guarantee remote accessibility.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-NetFirewallProfile` | Firewall profile settings |
| `Get-NetFirewallRule` | Firewall rule inventory |
| `Get-NetTCPConnection` | TCP endpoints and state |
| `Get-Process` | Identify owning process |

## 4. Hands-on Exercises

### 4.1 Inspect firewall profiles and inbound rules

```powershell
Get-NetConnectionProfile | Select-Object InterfaceAlias, NetworkCategory
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
Get-NetFirewallRule -PolicyStore ActiveStore -Enabled True -Direction Inbound |
    Select-Object -First 10 DisplayName, Profile, Action
```

**Output interpretation:** Compare the active network category with profile settings. The rules shown are a sample of enabled inbound rules, not a complete determination of allowed traffic.

**Screenshot to capture:** `04-01-Firewall-Profiles-and-Rules.png` — show commands and relevant output.

<!-- Add after capture: ![Inspect firewall profiles and inbound rules](../Images/05-Network-Administration/04-01-Firewall-Profiles-and-Rules.png) -->

### 4.2 Inspect TCP listeners and established connections

```powershell
Get-NetTCPConnection -State Listen |
    Sort-Object LocalPort |
    Select-Object -First 15 LocalAddress, LocalPort, OwningProcess,
        @{Name='ProcessName'; Expression={(Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName}}
Get-NetTCPConnection -State Established |
    Select-Object -First 10 LocalAddress, LocalPort, RemoteAddress, RemotePort, OwningProcess
```

**Output interpretation:** Listen indicates a socket waiting for connections; Established indicates an active TCP session. 0.0.0.0 or :: represents a wildcard bind. Process names may be blank if a process exits during the query. No established connections is possible.

**Screenshot to capture:** `04-02-TCP-Connections.png` — show commands and relevant output.

<!-- Add after capture: ![Inspect TCP listeners and established connections](../Images/05-Network-Administration/04-02-TCP-Connections.png) -->

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `-PolicyStore ActiveStore` | Inspect resultant active firewall policy |
| `-State Listen` | Filter TCP endpoints by state |
| `$_.OwningProcess` | PID of current connection object |
| `Get-Process -Id` | Resolve PID to process object |

## 6. Practical Considerations

Read-only inspection; do not disable the firewall or add rules. For a specific rule, pipe it to Get-NetFirewallPortFilter to inspect protocol and ports. Rule scope, application, profile and precedence also matter. Review remote addresses and process names before publishing screenshots.

## 7. Key Takeaways

Correlate firewall policy, listening ports and process ownership; confirm remote reachability with a targeted TCP test.

## 8. References

- [Get-NetFirewallProfile](https://learn.microsoft.com/powershell/module/netsecurity/get-netfirewallprofile)
- [Get-NetFirewallRule](https://learn.microsoft.com/powershell/module/netsecurity/get-netfirewallrule)
- [Get-NetTCPConnection](https://learn.microsoft.com/powershell/module/nettcpip/get-nettcpconnection)
- [Get-NetFirewallPortFilter](https://learn.microsoft.com/powershell/module/netsecurity/get-netfirewallportfilter)

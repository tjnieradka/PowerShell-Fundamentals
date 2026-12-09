# Network Configuration

> Status: Draft — lab exercises pending verification.

## 1. Overview

Collect a workstation network baseline before investigating connectivity.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Use an elevated console for firewall inspection.

## 2. Key Concepts

An adapter has a link state; an IP interface has addresses and routes. DNS servers resolve names, while the default gateway routes traffic outside the local subnet. InterfaceIndex connects related objects.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-NetAdapter` | Adapter state and link speed |
| `Get-NetIPConfiguration` | Addresses, gateway and DNS |
| `Get-NetIPAddress` | Address and prefix details |
| `Get-NetAdapterStatistics` | Adapter counters |

## 4. Hands-on Exercises

### 4.1 Inspect adapters and IP configuration

```powershell
Get-NetAdapter | Select-Object Name, InterfaceIndex, Status, LinkSpeed
Get-NetIPConfiguration
```

**Output interpretation:** Identify the active adapter, IPv4 address, gateway and DNS server. Compare with the intended lab configuration.

**Screenshot to capture:** `01-01-Adapter-and-IP-Configuration.png` — show commands and relevant output.

<!-- Add after capture: ![Inspect adapters and IP configuration](../Images/05-Network-Administration/01-01-Adapter-and-IP-Configuration.png) -->

### 4.2 Review IPv4 addresses and adapter counters

```powershell
Get-NetIPAddress -AddressFamily IPv4 |
    Select-Object InterfaceAlias, IPAddress, PrefixLength, PrefixOrigin
Get-NetAdapterStatistics |
    Select-Object Name, ReceivedPacketErrors, OutboundPacketErrors, ReceivedDiscardedPackets, OutboundDiscardedPackets
```

**Output interpretation:** PrefixLength describes the subnet; PrefixOrigin indicates how the prefix was obtained. Counters are cumulative; compare samples over time before concluding there is a fault.

**Screenshot to capture:** `01-02-IPv4-and-Adapter-Statistics.png` — show commands and relevant output.

<!-- Add after capture: ![Review IPv4 addresses and adapter counters](../Images/05-Network-Administration/01-02-IPv4-and-Adapter-Statistics.png) -->

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `Get-NetIPAddress` | Retrieve IP address objects |
| `-AddressFamily IPv4` | Limit query to IPv4 |
| `Select-Object` | Choose useful properties |

## 6. Practical Considerations

Do not change IP settings or disable adapters for this exercise. Virtual adapters and loopback addresses may appear. Link speed is not measured throughput.

## 7. Key Takeaways

Identify the active interface and verify addressing, gateway and DNS before testing remote services.

## 8. References

- [Get-NetAdapter](https://learn.microsoft.com/powershell/module/netadapter/get-netadapter)
- [Get-NetIPConfiguration](https://learn.microsoft.com/powershell/module/nettcpip/get-netipconfiguration)
- [Get-NetIPAddress](https://learn.microsoft.com/powershell/module/nettcpip/get-netipaddress)
- [Get-NetAdapterStatistics](https://learn.microsoft.com/powershell/module/netadapter/get-netadapterstatistics)

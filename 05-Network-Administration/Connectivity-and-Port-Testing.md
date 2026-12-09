# Connectivity and Port Testing

> Status: Draft — lab exercises pending verification.

## 1. Overview

Distinguish basic reachability from access to a particular TCP service.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Use an elevated console for firewall inspection.

## 2. Key Concepts

ICMP echo tests reachability when permitted. TCP testing attempts a connection to a specific port. A successful TCP connection does not establish application health.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Test-Connection` | ICMP echo tests |
| `Test-NetConnection` | Ping, TCP and route diagnostics |

## 4. Hands-on Exercises

### 4.1 Test gateway and domain controller reachability

```powershell
Test-Connection -ComputerName 192.168.10.1 -Count 2
Test-NetConnection -ComputerName 192.168.10.10 -InformationLevel Detailed
```

**Output interpretation:** Review PingSucceeded, source address and interface. Verify these addresses against current lab configuration. A blocked ICMP reply does not prove a host is offline.

**Screenshot to capture:** `02-01-Connectivity-Tests.png` — show commands and relevant output.

<!-- Add after capture: ![Test gateway and domain controller reachability](../Images/05-Network-Administration/02-01-Connectivity-Tests.png) -->

### 4.2 Test service ports

```powershell
Test-NetConnection -ComputerName 192.168.10.10 -Port 389
Test-NetConnection -ComputerName 192.168.20.10 -Port 80
```

**Output interpretation:** TcpTestSucceeded indicates whether the TCP handshake succeeded. Port 389 is LDAP on the domain controller; port 80 is HTTP on the Ubuntu DMZ server if still configured. Failure may reflect routing, filtering or a service not listening.

**Screenshot to capture:** `02-02-TCP-Port-Tests.png` — show commands and relevant output.

<!-- Add after capture: ![Test service ports](../Images/05-Network-Administration/02-02-TCP-Port-Tests.png) -->

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `-ComputerName` | Destination hostname or IP |
| `-Port 389` | Test TCP port 389 |
| `-InformationLevel Detailed` | Return additional diagnostic information |

## 6. Practical Considerations

Optional: `Test-NetConnection -ComputerName 192.168.20.10 -TraceRoute` traces the route using ICMP; missing hops may be filtered. Do not scan unrelated hosts. Test-NetConnection does not test UDP ports.

## 7. Key Takeaways

Test by IP first, then by name, then the required service port. Interpret each result separately.

## 8. References

- [Test-NetConnection](https://learn.microsoft.com/powershell/module/nettcpip/test-netconnection)
- [Test-Connection](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/test-connection)

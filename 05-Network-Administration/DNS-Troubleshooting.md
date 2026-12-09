# DNS Troubleshooting

> Status: Draft — lab exercises pending verification.

## 1. Overview

Investigate name resolution and revisit the DNS registration warning (event 8015) from section 04.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Use an elevated console for firewall inspection.

## 2. Key Concepts

A records map names to IPv4; AAAA records to IPv6; SRV records identify services such as AD domain controllers. DNS lookup and dynamic DNS registration are different operations.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-DnsClientServerAddress` | Configured DNS servers |
| `Resolve-DnsName` | Query DNS records |
| `Get-DnsClientCache` | Inspect cached records |

## 4. Hands-on Exercises

### 4.1 Compare configured DNS with direct AD DNS queries

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4
Resolve-DnsName -Name '_ldap._tcp.dc._msdcs.tntechdemo01.com' -Type SRV -DnsOnly
Resolve-DnsName -Name '_ldap._tcp.dc._msdcs.tntechdemo01.com' -Type SRV -Server 192.168.10.10 -DnsOnly
```

**Output interpretation:** Compare the default lookup with the explicit AD DNS server. SRV results should identify domain controllers and service ports. The previous warning listed 192.168.10.1; verify current settings rather than assuming they are unchanged. Successful resolution does not prove dynamic registration works.

**Screenshot to capture:** `03-01-AD-DNS-Resolution.png` — show commands and relevant output.

<!-- Add after capture: ![Compare configured DNS with direct AD DNS queries](../Images/05-Network-Administration/03-01-AD-DNS-Resolution.png) -->

### 4.2 Inspect DNS cache and recent registration warnings

```powershell
Get-DnsClientCache | Select-Object -First 10 Entry, RecordType, Data, TimeToLive
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Microsoft-Windows-DNS-Client'
    Id = 8015
} -MaxEvents 1 | Format-List TimeCreated, Id, Message
```

**Output interpretation:** Cache entries may vary. Review the latest matching warning, if retained, for the adapter and DNS server involved. No matching events is a valid outcome; do not create a fault.

**Screenshot to capture:** `03-02-DNS-Cache-and-Warning.png` — show commands and relevant output.

<!-- Add after capture: ![Inspect DNS cache and recent registration warnings](../Images/05-Network-Administration/03-02-DNS-Cache-and-Warning.png) -->

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `-Type SRV` | Request service locator records |
| `-Server 192.168.10.10` | Query the specified DNS server |
| `-DnsOnly` | Use DNS rather than LLMNR or NetBIOS name resolution |

## 6. Practical Considerations

Verify that the domain controller is running. Domain clients normally use AD-aware DNS. Do not change DNS configuration solely because of an old event. Optional remediation after diagnosis: `Clear-DnsClientCache` clears local cached records; `ipconfig /registerdns` requests dynamic registration and may update DNS records. Neither is required here.

## 7. Key Takeaways

Compare default and explicit DNS queries; distinguish lookup failures from registration failures.

## 8. References

- [Get-DnsClientServerAddress](https://learn.microsoft.com/powershell/module/dnsclient/get-dnsclientserveraddress)
- [Resolve-DnsName](https://learn.microsoft.com/powershell/module/dnsclient/resolve-dnsname)
- [Get-DnsClientCache](https://learn.microsoft.com/powershell/module/dnsclient/get-dnsclientcache)

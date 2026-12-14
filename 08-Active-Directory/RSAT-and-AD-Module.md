# RSAT and AD Module

> Status: Draft — lab exercises pending verification.

## 1. Overview

Verify administrative tools and discover the domain.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Use an authorized domain account.

## 2. Key Concepts

RSAT provides management tools on Windows clients. The ActiveDirectory module normally communicates with Active Directory Web Services (ADWS), TCP 9389. Local elevation is not equivalent to domain authorization.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-WindowsCapability` | Check RSAT installation |
| `Import-Module` | Load AD cmdlets |
| `Get-ADDomain` | Inspect domain |
| `Get-ADDomainController` | Discover a DC |

## 4. Hands-on Exercises

### 4.1a Check RSAT and module availability

```powershell
Get-WindowsCapability -Online -Name 'Rsat.ActiveDirectory*' |
    Select-Object Name, State
Get-Module -ListAvailable ActiveDirectory | Select-Object Name, Version
```

**Output interpretation:** Installed indicates the capability is present; module discovery confirms availability. If absent, use the optional installation instructions in section 6 before continuing.

![Check RSAT and module availability](../Images/08-Active-Directory/01-01-RSAT-Status.png)

### 4.1b Install RSAT Capability

```powershell
Add-WindowsCapability -Online -Name 'Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0'
Get-WindowsCapability -Online -Name 'Rsat.ActiveDirectory*' |
    Select-Object Name, State
Get-Module -ListAvailable ActiveDirectory |
    Select-Object Name, Version
Import-Module ActiveDirectory
Get-Module ActiveDirectory |
    Select-Object Name, Version
```
**Output interpretation:**

![Check RSAT and module availability](../Images/08-Active-Directory/01-02-RSAT-Status.png) 

### 4.2 Discover domain and controller

```powershell
Import-Module ActiveDirectory -ErrorAction Stop
Get-ADDomain | Select-Object DNSRoot, NetBIOSName, DistinguishedName
Get-ADDomainController -Discover | Select-Object HostName, IPv4Address, Site
Test-NetConnection -ComputerName vandc1-w2022.tntechdemo01.com -Port 9389
```

**Output interpretation:** DNSRoot identifies the domain, DistinguishedName is its LDAP path, and Site identifies the AD site. TCP success confirms reachability, not authorization.

![Discover domain and controller](../Images/08-Active-Directory/01-02-Domain-Discovery.png)

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `-ListAvailable` | Find installed modules |
| `-Discover` | Locate a domain controller |
| `-Port 9389` | Test ADWS connectivity |

## 6. Practical Considerations

Run the capability query elevated. If RSAT is missing, optionally install it on the Windows 11 lab client only (requires administrator privileges and a reachable feature source):

```powershell
Add-WindowsCapability -Online -Name 'Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0'
```

If installation is unavailable, run AD queries on the lab DC with its existing module. Do not modify firewall or domain configuration merely to complete this exercise.

## 7. Key Takeaways

Verify tools, connectivity and domain context before troubleshooting AD.

## 8. References

- [ActiveDirectory module](https://learn.microsoft.com/powershell/module/activedirectory/)

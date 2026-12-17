# Querying Users and Computers

> Status: Draft — lab exercises pending verification.

## 1. Overview

Retrieve targeted directory inventory.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Use an authorized domain account.

## 2. Key Concepts

AD cmdlets return objects with a default property set. Request additional attributes with -Properties. Filter at the server where possible; use SearchBase to limit scope.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-ADUser` | Query users |
| `Get-ADComputer` | Query computers |
| `Get-ADOrganizationalUnit` | Discover OUs |

## 4. Hands-on Exercises

### 4.1 Inspect users and a specific account

```powershell
Get-ADUser -Filter 'Enabled -eq $true' -ResultSetSize 10 |
    Select-Object Name, SamAccountName, Enabled
Get-ADUser -Identity johnsmith -Properties Department, LastLogonDate |
    Select-Object Name, Enabled, Department, LastLogonDate
```

**Output interpretation:** SamAccountName is the legacy logon name. Department may be blank. LastLogonDate is an approximate replicated logon timestamp, not an exact audit record. If johnsmith is absent, choose an existing test user.


![Inspect users and a specific account](../Images/08-Active-Directory/02-01-AD-User-Queries.png)

### 4.2 Inspect computers and OU scope

```powershell
Get-ADComputer -Filter * -Properties OperatingSystem, LastLogonDate |
    Select-Object Name, Enabled, OperatingSystem, LastLogonDate
Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName
```

**Output interpretation:** Computer Enabled indicates account status, not whether the machine is online. OU distinguished names can be used as SearchBase in later queries.
The output lists organizational units and their distinguished names (DNs), illustrating the hierarchical structure of Active Directory. The `Entra Sync` OU contains nested organizational units for users, groups and computers. The OU structure was created to support hybrid identity testing and administrative exercises in a personal lab environment rather than to represent a production enterprise design.


![Inspect computers and OU scope](../Images/08-Active-Directory/02-02-AD-Computer-and-OU-Queries.png)

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `-Identity` | Retrieve a specific object |
| `-Filter` | Apply AD server-side criteria |
| `-Properties` | Request additional attributes |
| `-ResultSetSize` | Limit returned objects |

## 6. Practical Considerations

For a scoped query, set `$ou` to an actual OU distinguished name from the output, then run `Get-ADUser -Filter * -SearchBase $ou`. Do not assume missing attributes indicate a fault.

## 7. Key Takeaways

Use targeted queries rather than retrieving every property of every object.

## 8. References

- [ActiveDirectory module](https://learn.microsoft.com/powershell/module/activedirectory/)

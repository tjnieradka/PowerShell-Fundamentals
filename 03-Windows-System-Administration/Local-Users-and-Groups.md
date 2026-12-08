# Local Users and Groups

> Status: Draft — lab exercises pending verification.

## 1. Overview

Inspect local accounts and privileged group membership on the Windows 11 client.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 as the baseline. PowerShell 7 on Windows may also be used where the cmdlets are available. Start in `C:\PSLab`.

## 2. Key Concepts

Local accounts belong to the computer, whereas domain accounts belong to Active Directory. Local groups may contain local or domain principals. The built-in Administrators group has well-known SID S-1-5-32-544.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-LocalUser` | List local accounts |
| `Get-LocalGroup` | List local groups |
| `Get-LocalGroupMember` | Inspect direct membership |

## 4. Hands-on Exercises

### 4.1 Review local accounts and groups

```powershell
Get-LocalUser | Select-Object Name, Enabled, LastLogon
Get-LocalGroup | Select-Object Name, Description
```

**Output interpretation:**

- `Get-LocalUser` retrieves local user accounts, including built-in and system-managed accounts.
- The `Enabled` property indicates whether an account is enabled.
- The `LastLogon` property displays the last recorded logon timestamp. A blank value does not necessarily establish inactivity.
- `Get-LocalGroup` retrieves local security groups and their descriptions.
- Local accounts and domain accounts are separate security principals.
- The built-in local Administrator account can be disabled while authorized domain accounts retain administrative access to the workstation.


![Review local accounts and groups](../Images/03-Windows-System-Administration/05-01-Local-Accounts.png)

### 4.2 Inspect local administrator membership

```powershell
Get-LocalGroupMember -SID 'S-1-5-32-544' |
    Select-Object Name, ObjectClass, PrincipalSource
```

**Output interpretation:**

- `Name` identifies the user or group, including its originating domain or local computer.
- `ObjectClass` distinguishes between individual users and groups.
- `PrincipalSource` identifies whether the security principal originates from the local computer or Active Directory.
- Disabled accounts can retain group membership.
- The command identifies direct group members but does not recursively enumerate nested Active Directory groups.
- Reviewing local administrator membership is useful for security auditing, access reviews and enforcing the principle of least privilege.

![Inspect local administrator membership](../Images/03-Windows-System-Administration/05-02-Local-Administrators.png)

## 5. Command Anatomy

| Component | Meaning |
|---|---|
| `-SID` | Identify the group independently of localized group names |
| `ObjectClass` | Distinguish users and groups |
| `PrincipalSource` | Indicate the account source when available |

## 6. Practical Considerations

Run on VANCL01-W11 using elevated 64-bit Windows PowerShell. The LocalAccounts module is unavailable in 32-bit PowerShell on 64-bit Windows. Do not run local account exercises on the domain controller. No accounts or memberships are modified. Redact real account names before publishing.

## 7. Key Takeaways

Inspect privileged membership before making access changes; local and domain identities are distinct.

## 8. References

- [Get-LocalUser](https://learn.microsoft.com/powershell/module/microsoft.powershell.localaccounts/get-localuser)
- [Get-LocalGroupMember](https://learn.microsoft.com/powershell/module/microsoft.powershell.localaccounts/get-localgroupmember)
- [Calculated Properties](../02-Objects-and-Pipelines/Calculated-Properties.md)

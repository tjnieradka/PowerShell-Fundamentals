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

**Output interpretation:** Identify enabled and disabled accounts. A blank LastLogon does not by itself establish inactivity.

**Screenshot to capture:** `05-01-Local-Accounts.png` — show the command and relevant output.

<!-- Add after capture: ![Review local accounts and groups](../Images/03-Windows-System-Administration/05-01-Local-Accounts.png) -->

### 4.2 Inspect local administrator membership

```powershell
Get-LocalGroupMember -SID 'S-1-5-32-544' |
    Select-Object Name, ObjectClass, PrincipalSource
```

**Output interpretation:** Identify direct members and their source. Nested domain groups require separate AD investigation to determine effective membership.

**Screenshot to capture:** `05-02-Local-Administrators.png` — show the command and relevant output.

<!-- Add after capture: ![Inspect local administrator membership](../Images/03-Windows-System-Administration/05-02-Local-Administrators.png) -->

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

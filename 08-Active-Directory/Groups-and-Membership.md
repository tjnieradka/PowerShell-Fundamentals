# Groups and Membership

> Status: Draft — lab exercises pending verification.

## 1. Overview

Inspect access assignments and nested groups.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Use an authorized domain account.

## 2. Key Concepts

Security groups can grant permissions; distribution groups are intended for distribution lists. Group scope affects permitted membership and use. Direct membership is not the same as recursive membership or effective access.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-ADGroup` | Inspect group metadata |
| `Get-ADGroupMember` | List group members |
| `Get-ADPrincipalGroupMembership` | Inspect principal group memberships |

## 4. Hands-on Exercises

### 4.1 Inspect groups and direct members

```powershell
Get-ADGroup -Filter * -ResultSetSize 15 |
    Select-Object Name, GroupCategory, GroupScope
Get-ADGroupMember -Identity 'Domain Admins' |
    Select-Object Name, SamAccountName, ObjectClass
```

**Output interpretation:** GroupCategory distinguishes security and distribution groups. ObjectClass identifies users, computers or groups. Direct members may include nested groups.

**Screenshot to capture:** `03-01-AD-Groups-and-Direct-Members.png` — show commands and relevant output.

<!-- Add after capture: ![Inspect groups and direct members](../Images/08-Active-Directory/03-01-AD-Groups-and-Direct-Members.png) -->

### 4.2 Compare recursive membership and user groups

```powershell
Get-ADGroupMember -Identity 'Domain Admins' -Recursive |
    Select-Object Name, SamAccountName, ObjectClass
Get-ADPrincipalGroupMembership -Identity johnsmith |
    Select-Object Name, GroupScope, GroupCategory
```

**Output interpretation:** Recursive enumeration expands nested groups to leaf members; it does not show nesting paths. User group enumeration is not a complete effective-access calculation. Identical direct and recursive results are normal if no nested groups exist.

**Screenshot to capture:** `03-02-AD-Recursive-Membership.png` — show commands and relevant output.

<!-- Add after capture: ![Compare recursive membership and user groups](../Images/08-Active-Directory/03-02-AD-Recursive-Membership.png) -->

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `-Identity` | Identify the group or principal |
| `-Recursive` | Expand nested group membership |
| `ObjectClass` | Identify directory object type |

## 6. Practical Considerations

Use existing lab groups only. Do not add users to Domain Admins. If johnsmith is unavailable, substitute a known lab user. Review privileged account names before publishing.

## 7. Key Takeaways

Group membership inspection supports least-privilege reviews and access troubleshooting.

## 8. References

- [ActiveDirectory module](https://learn.microsoft.com/powershell/module/activedirectory/)

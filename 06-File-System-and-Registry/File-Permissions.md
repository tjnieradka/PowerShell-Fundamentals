# File Permissions

> Status: Draft — lab exercises pending verification.

## 1. Overview

Inspect NTFS permissions to investigate access denied issues and review access assignments.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`.

## 2. Key Concepts

An ACL contains access control entries (ACEs). Each entry identifies a principal, rights, allow/deny type and inheritance. Ownership is separate from access rights.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-Acl` | Retrieve security descriptor |
| `Select-Object` | Inspect owner and access entries |
| `icacls.exe` | Optional native Windows ACL inspection |

## 4. Hands-on Exercises

### 4.1 Inspect directory ownership and ACL

```powershell
$acl = Get-Acl -LiteralPath C:\PSLab
$acl | Format-List Path, Owner, AreAccessRulesProtected
$acl.Access | Select-Object IdentityReference, FileSystemRights,
    AccessControlType, IsInherited | Format-Table -Wrap
```

**Output interpretation:** Identify the owner and distinguish inherited from explicit rules. AreAccessRulesProtected=True means inheritance is protected.

**Screenshot to capture:** `03-01-Directory-ACL.png` — show commands and relevant output.

<!-- Add after capture: ![Inspect directory ownership and ACL](../Images/06-File-System-and-Registry/03-01-Directory-ACL.png) -->

### 4.2 Inspect explicit access entries

```powershell
$acl.Access |
    Where-Object { -not $_.IsInherited } |
    Select-Object IdentityReference, FileSystemRights, AccessControlType |
    Format-Table -Wrap
icacls.exe C:\PSLab
```

**Output interpretation:** An empty explicit-rule result is valid if all entries are inherited. icacls provides an alternative compact representation.

**Screenshot to capture:** `03-02-Explicit-Permissions.png` — show commands and relevant output.

<!-- Add after capture: ![Inspect explicit access entries](../Images/06-File-System-and-Registry/03-02-Explicit-Permissions.png) -->

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `$acl.Access` | Access rule collection |
| `Where-Object` | Filter access entries |
| `-not $_.IsInherited` | Retain explicit entries |
| `FileSystemRights` | Rights granted or denied by each entry |

## 6. Practical Considerations

Use read-only inspection. Effective access also depends on group membership, deny rules, token and, for SMB access, share permissions. Do not infer effective access from a single ACE. Review account names before publishing.

## 7. Key Takeaways

Distinguish ownership, inheritance and access rules; avoid changing ACLs merely for screenshots.

## 8. References

- [Get-Acl](https://learn.microsoft.com/powershell/module/microsoft.powershell.security/get-acl)
- [Set-Acl (reference only)](https://learn.microsoft.com/powershell/module/microsoft.powershell.security/set-acl)

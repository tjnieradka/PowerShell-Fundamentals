# Creating and Modifying Accounts

> Status: Draft — lab exercises pending verification.

## 1. Overview

Practise controlled account provisioning and modification.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Use an authorized domain account.

## 2. Key Concepts

Account creation and changes require delegated AD permissions. A dedicated OU outside Entra synchronization scope prevents unintended cloud provisioning. A disabled account is sufficient to demonstrate provisioning without enabling authentication.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `New-ADUser` | Create a user |
| `Set-ADUser` | Modify attributes |
| `New-ADGroup` | Create a group |
| `Add-ADGroupMember` | Assign membership |
| `Set-ADAccountPassword` | Reset a password |

## 4. Hands-on Exercises

### 4.1 Create a disabled practice account

```powershell
# Replace with an existing OU verified to be outside Entra sync scope.
$ou = Read-Host 'Enter verified lab OU distinguished name'
Get-ADOrganizationalUnit -Identity $ou -ErrorAction Stop
$user = 'pslab-aduser01'
# Stop if this name already exists anywhere in the domain.
if (Get-ADUser -Filter "SamAccountName -eq '$user'" -ErrorAction Stop) {
    throw 'Account already exists; stop and review.'
}
New-ADUser -Name 'PSLab AD User 01' -SamAccountName $user `
    -Path $ou -Enabled $false -ErrorAction Stop
Get-ADUser -Identity $user | Select-Object Name, SamAccountName, Enabled
```

**Output interpretation:** Enabled False confirms the account was created disabled. Verify the OU and account before proceeding. Do not run if synchronization exclusion is uncertain.

**Screenshot to capture:** `05-01-AD-Test-Account-Creation.png` — show commands and relevant output.

<!-- Add after capture: ![Create a disabled practice account](../Images/08-Active-Directory/05-01-AD-Test-Account-Creation.png) -->

### 4.2 Modify attributes and assign a test group

```powershell
# Continue only with the account created in exercise 4.1.
$group = 'PSLab-AD-Support01'
if (Get-ADGroup -Filter "SamAccountName -eq '$group'" -ErrorAction Stop) {
    throw 'Group already exists; stop and review.'
}
New-ADGroup -Name $group -SamAccountName $group -GroupScope Global `
    -GroupCategory Security -Path $ou -ErrorAction Stop
Set-ADUser -Identity $user -Department 'IT Lab' -Description 'PowerShell practice' -ErrorAction Stop
Add-ADGroupMember -Identity $group -Members $user -ErrorAction Stop
Get-ADUser -Identity $user -Properties Department, Description |
    Select-Object Name, Enabled, Department, Description
Get-ADGroupMember -Identity $group | Select-Object Name, ObjectClass
```

**Output interpretation:** The user attributes and membership should reflect the changes. The group has no privileges assigned by this exercise. The account remains disabled.

**Screenshot to capture:** `05-02-AD-Account-Modification.png` — show commands and relevant output.

<!-- Add after capture: ![Modify attributes and assign a test group](../Images/08-Active-Directory/05-02-AD-Account-Modification.png) -->

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `-Path $ou` | Choose the target OU |
| `-Enabled $false` | Create a disabled account |
| `-GroupScope Global` | Set group scope |
| `-Members $user` | Specify the principal to add |

## 6. Practical Considerations

**Prerequisite:** Confirm an existing OU is excluded from Entra Connect synchronization before running any write commands. If none is confirmed, skip this document until the scope is verified. Do not change synchronization configuration for this lab.

Optional password reset on the newly created disabled test account only:

```powershell
Set-ADAccountPassword -Identity $user -Reset -NewPassword (Read-Host 'Lab password' -AsSecureString) -ErrorAction Stop
```

Do not capture passwords. Keep the account disabled. After reporting, optionally clean up only the objects created in this exercise, reviewing the preview first:

```powershell
Remove-ADGroup -Identity $group -WhatIf
Remove-ADUser -Identity $user -WhatIf
```

If you choose to actually remove them, verify the distinguished names and remove `-WhatIf` only after confirming the targets. Never delete existing lab users or groups.

## 7. Key Takeaways

Verify every directory change with a read-back query; keep practice objects isolated.

## 8. References

- [ActiveDirectory module](https://learn.microsoft.com/powershell/module/activedirectory/)

# Account Troubleshooting

> Status: Draft — lab exercises pending verification.

## 1. Overview

Identify common causes of account access problems.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Use an authorized domain account.

## 2. Key Concepts

Disabled, locked, expired and password-expired accounts are distinct conditions. Lockout depends on domain policy. Replication and the selected DC can affect observed values.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Search-ADAccount` | Find accounts by status |
| `Get-ADUser` | Inspect account properties |
| `Get-ADDefaultDomainPasswordPolicy` | Review default password and lockout policy |

## 4. Hands-on Exercises

### 4.1 Search account status

```powershell
Search-ADAccount -LockedOut -UsersOnly | Select-Object Name, SamAccountName
Search-ADAccount -AccountDisabled -UsersOnly | Select-Object Name, SamAccountName
Search-ADAccount -PasswordExpired -UsersOnly | Select-Object Name, SamAccountName
```

**Output interpretation:** No output means no matching accounts were returned, not a command failure. Disabled accounts cannot authenticate; lockout and password expiration are separate conditions.

**Screenshot to capture:** `04-01-AD-Account-Status.png` — show commands and relevant output.

<!-- Add after capture: ![Search account status](../Images/08-Active-Directory/04-01-AD-Account-Status.png) -->

### 4.2 Inspect a user and password policy

```powershell
Get-ADUser -Identity johnsmith -Properties LockedOut, PasswordExpired,
    PasswordLastSet, AccountExpirationDate, LastLogonDate |
    Select-Object Name, Enabled, LockedOut, PasswordExpired,
        PasswordLastSet, AccountExpirationDate, LastLogonDate
Get-ADDefaultDomainPasswordPolicy |
    Select-Object LockoutThreshold, LockoutDuration, MaxPasswordAge
```

**Output interpretation:** A blank expiration date normally indicates no account expiration. LockoutThreshold is the failed-attempt threshold; zero means no lockout threshold. Fine-grained password policies may override the default for a particular user.

**Screenshot to capture:** `04-02-AD-User-and-Password-Policy.png` — show commands and relevant output.

<!-- Add after capture: ![Inspect a user and password policy](../Images/08-Active-Directory/04-02-AD-User-and-Password-Policy.png) -->

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `-UsersOnly` | Exclude computer accounts |
| `-LockedOut` | Find locked accounts |
| `-PasswordExpired` | Find expired passwords |
| `-Properties` | Request diagnostic attributes |

## 6. Practical Considerations

Do not deliberately generate failed logons. In authorized support work, Unlock-ADAccount unlocks an account and Set-ADAccountPassword -Reset resets a password; verify identity and authorization first. Practise password resets only on the dedicated account in the next document. For inactivity, use `Search-ADAccount -AccountInactive -UsersOnly -TimeSpan (New-TimeSpan -Days 90)`; treat results as candidates for review, not proof of abandonment.

## 7. Key Takeaways

Determine the actual account condition before taking corrective action.

## 8. References

- [ActiveDirectory module](https://learn.microsoft.com/powershell/module/activedirectory/)

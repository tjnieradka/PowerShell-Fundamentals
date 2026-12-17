# AD Reporting

> Status: Draft — lab exercises pending verification.

## 1. Overview

Produce reusable directory inventory reports.

Lab: VANCL01-W11; 64-bit Windows PowerShell 5.1 from `C:\PSLab`. Use an authorized domain account.

## 2. Key Concepts

Export structured objects before formatting. CSV is useful for Excel and access reviews. LastLogonDate is approximate and may be blank; inactivity requires further investigation.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-ADUser` | Collect user inventory |
| `Get-ADComputer` | Collect computer inventory |
| `Group-Object` | Summarize categories |
| `Export-Csv` | Write structured reports |
| `Import-Csv` | Verify report content |

## 4. Hands-on Exercises

### 4.1 Summarize and export user inventory

```powershell
$users = Get-ADUser -Filter * -Properties Department, LastLogonDate
$users | Group-Object Enabled | Select-Object Name, Count
$users | Select-Object Name, SamAccountName, Enabled, Department, LastLogonDate,
    @{Name='DaysSinceLogon'; Expression={
        if ($_.LastLogonDate) { ((Get-Date) - $_.LastLogonDate).Days }
    }} | Export-Csv -LiteralPath C:\PSLab\AD-Users.csv -NoTypeInformation -Encoding UTF8
Import-Csv -LiteralPath C:\PSLab\AD-Users.csv | Select-Object -First 5 | Format-Table -AutoSize
```

**Output interpretation:** Group counts summarize enabled and disabled accounts. DaysSinceLogon is approximate and stays blank when the timestamp is missing. Import-Csv confirms the report contains usable columns.


![Summarize and export user inventory](../Images/08-Active-Directory/06-01a-AD-User-Report.png)

**Output interpretation:** A synchronization account was filtered to get more details and confirm its purpose.

![Summarize and export user inventory](../Images/08-Active-Directory/06-01b-AD-User-Report.png)

### 4.2 Export computer inventory

```powershell
Get-ADComputer -Filter * -Properties OperatingSystem, LastLogonDate |
    Select-Object Name, Enabled, OperatingSystem, LastLogonDate |
    Export-Csv -LiteralPath C:\PSLab\AD-Computers.csv -NoTypeInformation -Encoding UTF8
Import-Csv -LiteralPath C:\PSLab\AD-Computers.csv | Format-Table -AutoSize
```

**Output interpretation:** Each row represents a computer account, not necessarily an active endpoint. Missing OS or logon data may reflect incomplete directory attributes.

Special-purpose computer accounts: The AZUREADSSOACC computer account is created in on-premises Active Directory when Microsoft Entra Seamless Single Sign-On is configured. It supports Kerberos-based authentication to Microsoft Entra ID and does not represent a physical or virtual computer. Consequently, attributes such as OperatingSystem and LastLogonDate may be unpopulated. AD computer inventory reports can therefore include special-purpose computer accounts in addition to conventional servers and workstations.

![Export computer inventory](../Images/08-Active-Directory/06-02-AD-Computer-Report.png)

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `Group-Object Enabled` | Group users by account state |
| `@{Name=...; Expression=...}` | Create a calculated property |
| `Export-Csv` | Serialize object properties |
| `-NoTypeInformation` | Omit the type header in Windows PowerShell 5.1 |

## 6. Practical Considerations

Ensure C:\PSLab exists. Export-Csv overwrites the named reports if they already exist. In larger domains use a verified SearchBase to restrict collection. Do not publish raw reports containing real identities; review screenshots and use synthetic lab data only. Never pipe Format-Table into Export-Csv.

## 7. Key Takeaways

AD reports combine filtering, calculated properties and structured output for inventory and access reviews.

## 8. References

- [ActiveDirectory module](https://learn.microsoft.com/powershell/module/activedirectory/)

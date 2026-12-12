# Network Shares

> Status: Draft — lab exercises pending verification.

## 1. Overview

Inspect SMB shares and client connections and understand how to access a network resource.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 from `C:\PSLab`.

## 2. Key Concepts

A UNC path has the form `\\server\share`. SMB shares expose directories over the network. Share permissions and NTFS permissions both apply to remote file access.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-SmbShare` | List shares hosted locally |
| `Get-SmbShareAccess` | Inspect share permissions |
| `Get-SmbConnection` | List active client SMB connections |
| `Get-SmbMapping` | List client mappings |
| `New-PSDrive` | Create a PowerShell drive mapping |

## 4. Hands-on Exercises

### 4.1 Inspect local shares and permissions

```powershell
Get-SmbShare | Select-Object Name, Path, Description
Get-SmbShareAccess -Name 'C$' |
    Select-Object Name, AccountName, AccessControlType, AccessRight
```

**Output interpretation:** Run elevated. C$ is a built-in administrative share when present; if absent, skip its access query. Hidden shares end in $. Do not create or enable shares for this exercise.

![Inspect local shares and permissions](../Images/06-File-System-and-Registry/05-01-SMB-Shares-and-Access.png)

### 4.2 Inspect domain share access and client connections

```powershell
Test-NetConnection -ComputerName vandc1-w2022.tntechdemo01.com -Port 445
Test-Path -LiteralPath '\\vandc1-w2022.tntechdemo01.com\NETLOGON'
Get-SmbConnection | Select-Object ServerName, ShareName, Dialect
Get-SmbMapping | Select-Object LocalPath, RemotePath, Status
```

**Output interpretation:**

- `TcpTestSucceeded: True` confirms TCP connectivity to the remote SMB service on port 445.
- `Test-Path` returning `True` confirms that the NETLOGON UNC path is accessible.
- `Get-SmbConnection` displays established SMB connections, including the remote server, share name and negotiated SMB dialect.
- The `Dialect` property identifies the negotiated SMB protocol version. In this lab, SMB 3.1.1 is used.
- The existing SYSVOL connection is consistent with normal Active Directory and Group Policy operations.
- `Get-SmbMapping` displays SMB client mappings. No output indicates that no SMB mappings are visible in the current session.
- Direct UNC path access does not require a mapped network drive.


![Inspect domain share access and client connections](../Images/06-File-System-and-Registry/05-02-SMB-Client-Connectivity.png)

## 5. Command Anatomy

| Component | Purpose |
|---|---|
| `Test-NetConnection -Port 445` | Test SMB TCP connectivity |
| `Test-Path -LiteralPath` | Check access to the exact UNC path |
| `Get-SmbConnection` | Inspect established SMB client connections |
| `Dialect` | Negotiated SMB protocol version |

## 6. Practical Considerations

Optional mapping practice (only if NETLOGON is accessible and the LabShare drive name is unused):

```powershell
New-PSDrive -Name LabShare -PSProvider FileSystem -Root '\\vandc1-w2022.tntechdemo01.com\NETLOGON'
Get-ChildItem -Path LabShare:\ | Select-Object -First 5 Name
Remove-PSDrive -Name LabShare
```

This temporary PowerShell mapping does not use -Persist. Do not run removal if creation failed or the name was already in use. Do not modify NETLOGON contents, enable SMB1 or embed credentials. Review share paths and account names before publishing.

## 7. Key Takeaways

Distinguish hosted shares, active connections and drive mappings. Test DNS, TCP 445 and resource access separately.

## 8. References

- [Get-SmbShare](https://learn.microsoft.com/powershell/module/smbshare/get-smbshare)
- [Get-SmbConnection](https://learn.microsoft.com/powershell/module/smbshare/get-smbconnection)
- [New-PSDrive](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/new-psdrive)

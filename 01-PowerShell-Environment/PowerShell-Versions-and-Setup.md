# PowerShell Versions and Setup

> Status: Draft — lab exercises pending verification unless explicitly noted.

## 1. Overview

Identify the PowerShell environment and prepare a consistent lab workspace.

## 2. Key Concepts

Windows PowerShell 5.1 uses .NET Framework and is included with Windows. PowerShell 7 uses modern .NET and installs side by side. Windows Terminal is a terminal host, not a PowerShell version. VS Code with the PowerShell extension is useful for editing scripts; ISE is a legacy Windows PowerShell editor.

## 3. Common Commands

| Command                                          | Purpose                                           |
|--------------------------------------------------|---------------------------------------------------|
| `$PSVersionTable`                                | Display engine version and edition                |
| `hostname`                                       | Identify the current computer (native executable) |
| `Get-Command pwsh -ErrorAction SilentlyContinue` | Check whether PowerShell 7 is discoverable        |
| `winget search --id Microsoft.PowerShell`        | Find PowerShell 7 if WinGet is available          |

## 4. Hands-on Exercises

### 4.1 Verify Windows PowerShell on the client and server

``` powershell
Set-Location C:\
$PSVersionTable
hostname
```

**Observed results (supplied lab screenshots):**

| Computer     | PSVersion      | PSEdition |
|--------------|----------------|-----------|
| VANCL01-W11  | 5.1.26100.9711 | Desktop   |
| VANEC1-W2022 | 5.1.20348.5386 | Desktop   |

Both are Windows PowerShell 5.1; their build revisions differ. The screenshots were captured in elevated sessions. The client uses Windows Terminal and the server uses the classic console.

<figure>
<img src="../Images/01-PowerShell-Environment/01-01-Windows11-Version.png" alt="Windows 11 version" />
<figcaption aria-hidden="true">Windows 11 version</figcaption>
</figure>

<figure>
<img src="../Images/01-PowerShell-Environment/01-02-Server2022-Version.png" alt="Server 2022 version" />
<figcaption aria-hidden="true">Server 2022 version</figcaption>
</figure>

### 4.2 Check and optionally install PowerShell 7 on VANCL01-W11

``` powershell
Get-Command pwsh -ErrorAction SilentlyContinue
winget search --id Microsoft.PowerShell
# Optional installation after reviewing package details:
# winget install --id Microsoft.PowerShell --exact
```

**Output interpretation:** No result from Get-Command means pwsh is not discoverable in this session. If WinGet is unavailable, use the official MSI. Open PowerShell 7 and rerun \$PSVersionTable; expect Core edition.

**Screenshot to capture:** `01-03-PowerShell7-Version.png` — show the command and relevant output.

<!-- Add after capture: ![Check and optionally install PowerShell 7 on VANCL01-W11](../Images/01-PowerShell-Environment/01-03-PowerShell7-Version.png) -->

### 4.3 Create a lab workspace

``` powershell
New-Item -Path C:\PSLab -ItemType Directory -Force
Set-Location C:\PSLab
Get-Location
```

**Output interpretation:** The current directory is now the dedicated lab workspace. Creating it at C: may require elevation.

**Screenshot to capture:** `01-04-Lab-Workspace.png` — show the command and relevant output.

<!-- Add after capture: ![Create a lab workspace](../Images/01-PowerShell-Environment/01-04-Lab-Workspace.png) -->

## 5. Command Anatomy

`$PSVersionTable` is an automatic variable, not a cmdlet. In `New-Item -Path C:\PSLab -ItemType Directory`, `New` is the verb, `Item` the noun, and the named parameters specify the location and type.

## 6. Practical Considerations

Use 5.1 as the initial baseline; test 7 separately. Do not install software on the Entra sync server solely for this exercise. Do not assume every Windows module works natively in both versions.

## 7. Key Takeaways

Identify the engine, edition and computer before troubleshooting. Use C:for generated files.

## 8. References

[Installing PowerShell on Windows](https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-windows)

[Return to repository README](../README.md)

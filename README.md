# PowerShell Fundamentals

**Project status:** The core PowerShell reference documentation and lab exercises are available. Additional practical support scenarios, reusable scripts and documentation refinements will be added incrementally.

## 1. Overview

This repository focuses on practical PowerShell skills for Windows 11 support, Active Directory administration, infrastructure troubleshooting, reporting and automation.

The project originated from notes, command examples and PowerShell session transcripts collected during PowerShell training completed through Udemy in May 2025. The material was subsequently reorganized and expanded through additional research, hands-on exercises and practical testing in my personal virtual lab environment.

The repository serves two primary purposes:

- **Technical portfolio:** Demonstrating practical familiarity with PowerShell and its application to Windows system administration and infrastructure support.
- **Personal technical reference:** Maintaining a structured collection of commands, syntax explanations, administrative procedures and troubleshooting techniques for future use (i.e., documentation contains directions for myself if I were to revisit it in the future).

The documentation includes procedural instructions and practical considerations to support repeatable exercises and serve as reminders when revisiting administrative tasks.

Content progresses from foundational commands to intermediate scripting and automation, with an emphasis on understanding command behaviour, interpreting results and applying PowerShell to practical IT support scenarios.

## 2. Learning Objectives

- Configure and use Windows PowerShell 5.1 and PowerShell 7.
- Understand command syntax, parameters, arguments, objects and pipelines.
- Retrieve, filter, interpret and export system information and event logs.
- Perform common Windows and Active Directory administrative tasks.
- Troubleshoot network connectivity and remote management issues.
- Develop reusable scripts with parameters, structured output and error handling.
- Document hands-on exercises using original screenshots and explanations.

## 3. Lab Environment

Planned exercises will use the existing Windows and Active Directory lab where applicable:

- Windows 11 domain-joined client
- Windows Server 2022 with AD DS, DNS and DHCP
- Windows PowerShell 5.1 and PowerShell 7
- Windows Terminal and Visual Studio Code with the PowerShell extension
- RSAT and the ActiveDirectory module
- VyOS firewall and Ubuntu web server for selected network tests

PowerShell version, prerequisites and required permissions will be identified in individual documents where relevant.

## 4. Learning Approach

The project emphasizes understanding rather than memorizing commands:

**Understand → Execute → Interpret → Automate**

Selected commands will be dissected into their constituent parts, including verbs, nouns, parameters, arguments, operators, script blocks, object properties, pipeline input and output. More complex pipelines will be developed incrementally and explained in plain English.

For example:

```powershell
Get-Service |
    Where-Object Status -eq 'Running' |
    Sort-Object DisplayName |
    Select-Object Name, DisplayName, Status |
    Format-Table -AutoSize
```

This pipeline retrieves service objects, filters running services, sorts them, selects relevant properties and formats the results for display. Selected exercises will include command breakdowns, screenshots, output interpretation and practical support applications.

## 5. Repository Structure

```text
PowerShell-Fundamentals/
├── README.md
├── 01-PowerShell-Environment/
├── 02-Objects-and-Pipelines/
├── 03-Windows-System-Administration/
├── 04-Event-Logs-and-Troubleshooting/
├── 05-Network-Administration/
├── 06-File-System-and-Registry/
├── 07-WMI-and-CIM/
├── 08-Active-Directory/
├── 09-Remote-Administration/
├── 10-Scripting-and-Automation/
├── 11-Reporting-and-Data-Export/
├── 12-Practical-Support-Scenarios/
├── Quick-Reference/
├── Scripts/
├── Sample-Data/
└── Images/
```

## 6. Linked Documents

The following is the planned document index. Most of the links are functional; however, sections labelled as **TBA** will be available in the future.

### 6.1 01 — PowerShell Environment

- [PowerShell Versions and Setup](01-PowerShell-Environment/PowerShell-Versions-and-Setup.md)
- [Command Discovery and Help](01-PowerShell-Environment/Command-Discovery-and-Help.md)
- [Modules and Profiles](01-PowerShell-Environment/Modules-and-Profiles.md)
- [Execution Policy and Transcripts](01-PowerShell-Environment/Execution-Policy-and-Transcripts.md)

### 6.2 02 — Objects and Pipelines

- [PowerShell Command Anatomy](02-Objects-and-Pipelines/PowerShell-Command-Anatomy.md)
- [Objects Properties and Methods](02-Objects-and-Pipelines/Objects-Properties-and-Methods.md)
- [Parameters and Arguments](02-Objects-and-Pipelines/Parameters-and-Arguments.md)
- [Filtering Sorting and Selecting](02-Objects-and-Pipelines/Filtering-Sorting-and-Selecting.md)
- [Pipeline Input and Output](02-Objects-and-Pipelines/Pipeline-Input-and-Output.md)
- [Common Pipeline Patterns](02-Objects-and-Pipelines/Common-Pipeline-Patterns.md)
- [Calculated Properties](02-Objects-and-Pipelines/Calculated-Properties.md)

### 6.3 03 — Windows System Administration

- [System Information](03-Windows-System-Administration/System-Information.md)
- [Processes and Services](03-Windows-System-Administration/Processes-and-Services.md)
- [Disk and Storage Management](03-Windows-System-Administration/Disk-and-Storage-Management.md)
- [Windows Updates](03-Windows-System-Administration/Windows-Updates.md)
- [Local Users and Groups](03-Windows-System-Administration/Local-Users-and-Groups.md)
- [Installed Applications](03-Windows-System-Administration/Installed-Applications.md)

### 6.4 04 — Event Logs and Troubleshooting

- [Windows Event Logs](04-Event-Logs-and-Troubleshooting/Windows-Event-Logs.md)
- [Filtering Events](04-Event-Logs-and-Troubleshooting/Filtering-Events.md)
- [Common Event IDs](04-Event-Logs-and-Troubleshooting/Common-Event-IDs.md)
- [Text Log Analysis](04-Event-Logs-and-Troubleshooting/Text-Log-Analysis.md)
- [PowerShell Logging](04-Event-Logs-and-Troubleshooting/PowerShell-Logging.md)

### 6.5 05 — Network Administration

- [Network Configuration](05-Network-Administration/Network-Configuration.md)
- [Connectivity and Port Testing](05-Network-Administration/Connectivity-and-Port-Testing.md)
- [DNS Troubleshooting](05-Network-Administration/DNS-Troubleshooting.md)
- [Firewall and TCP Connections](05-Network-Administration/Firewall-and-TCP-Connections.md)

### 6.6 06 — File System and Registry

- [PowerShell Providers and Drives](06-File-System-and-Registry/PowerShell-Providers-and-Drives.md)
- [File and Folder Operations](06-File-System-and-Registry/File-and-Folder-Operations.md)
- [File Permissions](06-File-System-and-Registry/File-Permissions.md)
- [Registry Queries](06-File-System-and-Registry/Registry-Queries.md)
- [Network Shares](06-File-System-and-Registry/Network-Shares.md)

### 6.7 07 — WMI and CIM

- [WMI and CIM Fundamentals](07-WMI-and-CIM/WMI-and-CIM-Fundamentals.md)
- [Discovering CIM Classes](07-WMI-and-CIM/Discovering-CIM-Classes.md)
- [Hardware and OS Inventory](07-WMI-and-CIM/Hardware-and-OS-Inventory.md)
- [CIM Sessions](07-WMI-and-CIM/CIM-Sessions.md)

### 6.8 08 — Active Directory

- [RSAT and AD Module](08-Active-Directory/RSAT-and-AD-Module.md)
- [Querying Users and Computers](08-Active-Directory/Querying-Users-and-Computers.md)
- [Groups and Membership](08-Active-Directory/Groups-and-Membership.md)
- [Account Troubleshooting](08-Active-Directory/Account-Troubleshooting.md)
- [Creating and Modifying Accounts](08-Active-Directory/Creating-and-Modifying-Accounts.md)
- [AD Reporting](08-Active-Directory/AD-Reporting.md)

### 6.9 09 — Remote Administration

- [WinRM and Remoting Setup](09-Remote-Administration/WinRM-and-Remoting-Setup.md)
- [Interactive Remote Sessions](09-Remote-Administration/Interactive-Remote-Sessions.md)
- [One to Many Administration](09-Remote-Administration/One-to-Many-Administration.md)
- [Remote Connection Troubleshooting](09-Remote-Administration/Remote-Connection-Troubleshooting.md)

### 6.10 10 — Scripting and Automation

- [Variables and Data Types](10-Scripting-and-Automation/Variables-and-Data-Types.md)
- [Arrays and Hash Tables](10-Scripting-and-Automation/Arrays-and-Hash-Tables.md)
- [Operators and Comparisons](10-Scripting-and-Automation/Operators-and-Comparisons.md)
- [Conditional Statements and Loops](10-Scripting-and-Automation/Conditional-Statements-and-Loops.md)
- [Functions and Parameters](10-Scripting-and-Automation/Functions-and-Parameters.md)
- [Error Handling](10-Scripting-and-Automation/Error-Handling.md)
- [Debugging Scripts](10-Scripting-and-Automation/Debugging-Scripts.md)
- [Splatting](10-Scripting-and-Automation/Splatting.md)

### 6.11 11 — Reporting and Data Export

- [CSV Import and Export](11-Reporting-and-Data-Export/CSV-Import-and-Export.md)
- [HTML Reports](11-Reporting-and-Data-Export/HTML-Reports.md)
- [JSON and XML](11-Reporting-and-Data-Export/JSON-and-XML.md)
- [Interactive Output](11-Reporting-and-Data-Export/Interactive-Output.md)

### 6.12 12 — Planned Practical Support Scenarios (TBA)

- Slow Workstation <!-- [Slow Workstation]:(12-Practical-Support-Scenarios/Slow-Workstation.md) -->
- Application Crash Investigation <!-- [Application Crash Investigation](12-Practical-Support-Scenarios/Application-Crash-Investigation.md) -->
- Network Connectivity Issues <!-- [Network Connectivity Issues](12-Practical-Support-Scenarios/Network-Connectivity-Issues.md) -->
- Print Spooler Troubleshooting <!-- [Print Spooler Troubleshooting](12-Practical-Support-Scenarios/Print-Spooler-Troubleshooting.md)-->
- AD Account Lockout <!-- [AD Account Lockout](12-Practical-Support-Scenarios/AD-Account-Lockout.md)-->
- Remote Management Failure <!-- [Remote Management Failure](12-Practical-Support-Scenarios/Remote-Management-Failure.md)-->
- Low Disk Space <!-- [Low Disk Space](12-Practical-Support-Scenarios/Low-Disk-Space.md)-->
- Workstation Inventory <!--[Workstation Inventory](12-Practical-Support-Scenarios/Workstation-Inventory.md)-->
- AD Account Audit <!--[AD Account Audit](12-Practical-Support-Scenarios/AD-Account-Audit.md)-->

## 7. Quick Reference

Concise reference material for routine administration and technical interview preparation.

- [Common Cmdlets](Quick-Reference/Common-Cmdlets.md)
- [Comparison and Logical Operators](Quick-Reference/Comparison-and-Logical-Operators.md)
- [Special Variables and Symbols](Quick-Reference/Special-Variables-and-Symbols.md)
- [Common Parameters](Quick-Reference/Common-Parameters.md)
- [Pipeline Patterns](Quick-Reference/Pipeline-Patterns.md)
- [Windows Administration Cheatsheet](Quick-Reference/Windows-Administration-Cheatsheet.md)
- [Active Directory Cheatsheet](Quick-Reference/Active-Directory-Cheatsheet.md)

## 8. Planned PowerShell Scripts (TBA)

Reusable scripts will be developed and tested in the lab.

| Script | Purpose |
| --- | --- |
| Get-WorkstationInventory.ps1 <!-- [Get-WorkstationInventory.ps1](Scripts/Get-WorkstationInventory.ps1) --> | Collect workstation hardware and OS inventory. |
| Get-DiskSpaceReport.ps1 <!-- [Get-DiskSpaceReport.ps1](Scripts/Get-DiskSpaceReport.ps1) --> | Report disk capacity and configurable free-space thresholds. |
| Get-RecentSystemErrors.ps1 <!-- [Get-RecentSystemErrors.ps1](Scripts/Get-RecentSystemErrors.ps1) --> | Retrieve and summarize recent event log errors. |
| Test-NetworkEndpoints.ps1 <!-- [Test-NetworkEndpoints.ps1](Scripts/Test-NetworkEndpoints.ps1)--> | Test network endpoints and TCP ports from CSV input. |
| Get-WorkstationHealth.ps1 <!-- [Get-WorkstationHealth.ps1](Scripts/Get-WorkstationHealth.ps1)--> | Combine selected workstation health indicators. |
| Get-ADAccountReport.ps1 <!-- [Get-ADAccountReport.ps1](Scripts/Get-ADAccountReport.ps1)--> | Report AD account status and inactivity. |
| New-ADUsersFromCSV.ps1 <!-- [New-ADUsersFromCSV.ps1](Scripts/New-ADUsersFromCSV.ps1)--> | Provision test AD users from validated CSV input. |
| Get-RemoteComputerInventory.ps1 <!-- [Get-RemoteComputerInventory.ps1](Scripts/Get-RemoteComputerInventory.ps1)--> | Collect inventory from multiple remote computers. |

## 9. Supporting Files

- `Sample-Data/` — fictitious CSV inputs and sanitized example reports (TBA).
- `Images/` — original screenshots and diagrams organized by topic.

## 10. Development Roadmap

- [x] Phase 1: Environment, objects, pipelines, Windows administration and event logs.
- [x] Phase 2: Networking, file system, registry, CIM and reporting.
- [x] Phase 3: Active Directory and remote administration.
- [ ] Phase 4: Intermediate scripting, reusable scripts and practical support scenarios.

## 11. Related Projects

Related hands-on projects are available through the [GitHub repository portfolio](https://github.com/tjnieradka?tab=repositories), including:

- [AD–Entra Hybrid Identity Lab](https://github.com/tjnieradka/AD-Entra-Lab)
- [Windows 11 Client Troubleshooting](https://github.com/tjnieradka/AD-Entra-Lab/blob/main/docs/16-Windows-Client-Troubleshooting.md)
- [Network Troubleshooting Foundations](https://github.com/tjnieradka/Network-Troubleshooting-Foundations)
- [SQL Computer Inventory](https://github.com/tjnieradka/SQL-Computer-Inventory)
- [Power BI Computer Inventory Dashboard](https://github.com/tjnieradka/PowerBI-Computer-Inventory)
- [Docker Fundamentals](https://github.com/tjnieradka/Docker-Fundamentals)

## 12. References and Lab Safety

- PowerShell Udemy training (May 2025) — foundational course material used as a starting point for selected exercises.
- [Microsoft PowerShell documentation](https://learn.microsoft.com/powershell/)
- [Microsoft ActiveDirectory module documentation](https://learn.microsoft.com/powershell/module/activedirectory/)

Administrative changes will be tested on lab systems and dedicated test accounts. Examples will use sanitized output and fictitious data where appropriate. Scripts that modify system or directory configuration will identify their prerequisites and intended effects, and support previewing changes where practical.

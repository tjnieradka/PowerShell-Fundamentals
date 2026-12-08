# Disk and Storage Management

> Status: Draft — lab exercises pending verification.

## 1. Overview

Inspect storage layout and identify low free space.

Lab: VANCL01-W11; use 64-bit Windows PowerShell 5.1 as the baseline. PowerShell 7 on Windows may also be used where the cmdlets are available. Start in `C:\PSLab`.

## 2. Key Concepts

A disk is a physical or virtual storage device; a partition is a region of a disk; a volume is a logical storage unit that may have a drive letter.

## 3. Common Commands

| Command | Purpose |
|---|---|
| `Get-Disk` | List disks and health |
| `Get-Partition` | Inspect partition layout |
| `Get-Volume` | Inspect volumes and free space |

## 4. Hands-on Exercises

### 4.1 Inspect disks and partitions

```powershell
Get-Disk | Select-Object Number, FriendlyName, PartitionStyle, HealthStatus,
    @{Name='SizeGiB'; Expression={[math]::Round($_.Size / 1GB, 2)}}
Get-Partition -DiskNumber 0 | Select-Object PartitionNumber, DriveLetter, Type,
    @{Name='SizeGiB'; Expression={[math]::Round($_.Size / 1GB, 2)}}
```

**Output interpretation:** Identify GPT/MBR and partition layout. Confirm disk number 0 exists before querying it; EFI and recovery partitions may lack drive letters.

**Screenshot to capture:** `03-01-Disk-and-Partitions.png` — show the command and relevant output.

<!-- Add after capture: ![Inspect disks and partitions](../Images/03-Windows-System-Administration/03-01-Disk-and-Partitions.png) -->

### 4.2 Report volume capacity and free space

```powershell
Get-Volume | Where-Object {$_.DriveLetter -and $_.Size -gt 0} |
    Select-Object DriveLetter, FileSystem, HealthStatus,
        @{Name='SizeGiB'; Expression={[math]::Round($_.Size / 1GB, 2)}},
        @{Name='FreeGiB'; Expression={[math]::Round($_.SizeRemaining / 1GB, 2)}},
        @{Name='FreePercent'; Expression={[math]::Round(100 * $_.SizeRemaining / $_.Size, 1)}}
```

**Output interpretation:** Compare free capacity and percentage. Low free space warrants investigation; thresholds depend on workload.

**Screenshot to capture:** `03-02-Volume-Capacity.png` — show the command and relevant output.

<!-- Add after capture: ![Report volume capacity and free space](../Images/03-Windows-System-Administration/03-02-Volume-Capacity.png) -->

## 5. Command Anatomy

| Component | Meaning |
|---|---|
| `-DiskNumber 0` | Select a specific disk |
| `$_.DriveLetter` | Keep volumes with assigned letters |
| `SizeRemaining` | Free volume capacity in bytes |

## 6. Practical Considerations

Use an elevated console if storage queries require it. These exercises are read-only. Do not initialize, format, resize or clear disks. A healthy virtual disk does not establish the health of underlying physical storage.

## 7. Key Takeaways

Distinguish disks, partitions and volumes; report capacity in GiB and percentage free.

## 8. References

- [Get-Disk](https://learn.microsoft.com/powershell/module/storage/get-disk)
- [Get-Partition](https://learn.microsoft.com/powershell/module/storage/get-partition)
- [Get-Volume](https://learn.microsoft.com/powershell/module/storage/get-volume)
- [Calculated Properties](../02-Objects-and-Pipelines/Calculated-Properties.md)

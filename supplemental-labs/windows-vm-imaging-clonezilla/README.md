# Windows 11 VM Imaging and Recovery with Clonezilla

**Supplemental IT support lab · Status: In progress; source VM prepared. Capture and restore pending.**

## Scenario

A workstation needs recovery onto a replacement disk. In an isolated VirtualBox lab, capture an offline Windows 11 system disk, verify the image, restore it to a blank virtual disk, and prove that Windows boots and a known file was preserved. A successful capture alone is not proof of recovery.

## Lab layout

Use personally controlled lab VMs, with synthetic data and networking disconnected during capture and restore. Do not use a daily-use computer or production VM. Match the firmware mode (typically UEFI for Windows 11) and virtual storage controller on the source and restore VMs.

| Disk | Example | Role |
| --- | --- | --- |
| Source OS disk | 80 GiB virtual disk | Contains the lab Windows installation. The restore VM never sees this disk. |
| Image repository | 100 GiB virtual disk with a formatted NTFS partition | Holds the Clonezilla image directory. Size to available space and the data being captured. |
| Restore target | Blank virtual disk, at least as large as the source | The only disk allowed to be overwritten. Attach it to a separate restore VM. |

Values are examples. Check free space on the host as well as the virtual repository. Keep a written disk map and identify each disk by role, capacity and partition layout; Linux device names may change between boots.

## Setup screenshots

**1. Baseline selected for cloning.** The original A+ troubleshooting VM is powered off. The clean baseline is the source for an independent copy; the original VM is not the restore target.

![VirtualBox Snapshots view showing the powered-off A+ VM and its clean baseline](evidence/01-clean-source-baseline.png)

**2. Source clone storage.** The separate clone has its own virtual disk on a SATA controller and an empty optical drive ready for the Clonezilla ISO. No Clonezilla image or restored disk is shown here.

![Storage settings of the separate Windows 11 Clonezilla source VM](evidence/02-isolated-clone-storage-layout.png)

## Capture and verify

1. Download and verify the official [Clonezilla Live AMD64 ISO](https://clonezilla.org/downloads.php). Use a clean, disposable lab guest with no personal or company data. Check if device encryption or BitLocker is enabled and record that state in your private notes. For this introductory exercise, use an unencrypted lab-only source rather than changing encryption on a real computer.
2. In Windows, create a synthetic marker on the desktop and record its SHA-256:
   ```powershell
   $marker = Join-Path ([Environment]::GetFolderPath('Desktop')) 'athenaeum-restore-marker.txt'
   'Project Athenaeum: synthetic recovery marker' | Set-Content -LiteralPath $marker
   Get-FileHash -LiteralPath $marker -Algorithm SHA256
   ```
   Record the hash outside the source VM. Fully shut Windows down. Attach the Clonezilla ISO and the separate repository disk. Boot from the ISO.
3. Select **Start Clonezilla → device-image → local_dev**. Choose the repository partition and the folder where the image will be saved.
4. In **Beginner** mode select **savedisk** and choose the **source Windows disk**, not the repository. Name the image `Win11-Lab-Baseline`. Enable the saved-image check and record its actual outcome. [Official capture walkthrough](https://clonezilla.org/show-live-doc-content.php?topic=clonezilla-live%2Fdoc%2F01_Save_disk_image)

## Restore to the blank disk

1. Power off the source VM. Detach the repository disk from it **without deleting the disk file**. Attach that repository disk, the Clonezilla ISO, and the blank destination disk to a separate restore VM. Keep the original Windows disk out of the restore VM.
2. Boot the restore VM from the ISO. Select **device-image → local_dev**, choose the repository partition and image directory, then choose **Beginner → restoredisk** and select `Win11-Lab-Baseline`.
3. **Restore overwrites the selected disk.** Before confirming, check that the selected disk is the blank target, not the repository. Stop if disk identity is unclear.
4. Shut down and eject the ISO. Detach the repository disk without deleting it so the restore VM boots from the restored disk alone. Boot Windows, sign in, open the test file, and rerun the hash command:
   ```powershell
   $marker = Join-Path ([Environment]::GetFolderPath('Desktop')) 'athenaeum-restore-marker.txt'
   Get-FileHash -LiteralPath $marker -Algorithm SHA256
   ```
   [Official restore walkthrough](https://clonezilla.org/show-live-doc-content.php?topic=clonezilla-live%2Fdoc%2F02_Restore_disk_image)

## Evidence and acceptance criteria

| Check | Actual result |
| --- | --- |
| Source, repository and restore target positively identified | Pending |
| Clonezilla saved-image check completed successfully | Pending |
| Image restored to a blank disk; original source left intact | Pending |
| Windows booted from the restored disk alone and sign-in worked | Pending |
| Synthetic marker opened and pre/post SHA-256 values matched | Pending |

Record tool/guest versions, elapsed capture and restore times, image size, and any actual failure or corrective action. Publish only sanitized screenshots or text receipts. Do not upload disk images, virtual disks, real account details, host paths, keys, or passwords.

This is a **disk recovery** exercise, not a hypervisor snapshot, a generalized golden image, or a multi-device deployment. It does not establish Windows activation on different hardware. A separate [WinPE, Sysprep, and DISM lab](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/capture-and-apply-windows-using-a-single-wim?view=windows-11) can demonstrate generalized Windows deployment.

[Back to Project Athenaeum](../../README.md)

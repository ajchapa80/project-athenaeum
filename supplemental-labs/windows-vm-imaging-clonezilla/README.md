# Windows 11 VM Imaging and Recovery with Clonezilla

**Supplemental IT support lab · Status: Complete; capture, independent restore, boot, sign-in, and file integrity verified.**

## Scenario

A workstation needs recovery onto a replacement disk. In an isolated VirtualBox lab, capture an offline Windows 11 system disk, verify the image, restore it to a blank virtual disk, and prove that Windows boots and a known file was preserved. A successful capture alone is not proof of recovery.

## Lab layout

Use personally controlled lab VMs, with synthetic data and networking disconnected during capture and restore. Do not use a daily-use computer or production VM. Match the firmware mode (typically UEFI for Windows 11) and virtual storage controller on the source and restore VMs.

| Disk | Lab configuration | Role |
| --- | --- | --- |
| Source OS disk | 64 GiB virtual disk | Contains the lab Windows installation. The restore VM never sees this disk. |
| Image repository | 80 GiB virtual disk with a formatted NTFS partition | Holds the Clonezilla image directory. Size to available space and the data being captured. |
| Restore target | Blank 70 GiB virtual disk | The only disk allowed to be overwritten. Attach it to a separate restore VM. |

These are the configured VirtualBox capacities. Check free space on the host as well as the virtual repository. Keep a written disk map and identify each disk by role, capacity and partition layout; Linux device names may change between boots.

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
   'Project Athenaeum recovery test' | Set-Content -LiteralPath $marker
   Get-FileHash -LiteralPath $marker -Algorithm SHA256
   ```
   Record the hash outside the source VM. Fully shut Windows down. Attach the Clonezilla ISO and the separate repository disk. Boot from the ISO.
3. Select **Start Clonezilla → device-image → local_dev**. Choose the repository partition and the folder where the image will be saved.
4. In **Beginner** mode select **savedisk** and choose the **source Windows disk**, not the repository. Name the image `Win11-Lab-Baseline`. Enable the saved-image check and record its actual outcome. [Official capture walkthrough](https://clonezilla.org/show-live-doc-content.php?topic=clonezilla-live%2Fdoc%2F01_Save_disk_image)

## Restore to the blank disk

1. Power off the source VM. Detach the repository disk from it **without deleting the disk file**. Attach that repository disk, the Clonezilla ISO, and the blank destination disk to a separate restore VM. Keep the original Windows disk out of the restore VM.
2. Boot the restore VM from the ISO. Select **device-image → local_dev**, choose the repository partition and image directory, then choose **Beginner → restoredisk** and select `Win11-Lab-Baseline`.
3. **Restore overwrites the selected disk.** Before confirming, check that the selected disk is the blank target, not the repository. Stop if disk identity is unclear. In this run the blank target was `sda` (70G) and the repository was `/dev/sdb2` (80G, NTFS). Keep the image partition table (`-k0`), run the image check before restoring, and confirm the overwrite only after reviewing the disk summary.
4. Shut down and eject the ISO. Detach the repository disk without deleting it so the restore VM boots from the restored disk alone. Boot Windows, sign in, open the test file, and rerun the hash command:
   ```powershell
   $marker = Join-Path ([Environment]::GetFolderPath('Desktop')) 'athenaeum-restore-marker.txt'
   Get-FileHash -LiteralPath $marker -Algorithm SHA256
   ```
   [Official restore walkthrough](https://clonezilla.org/show-live-doc-content.php?topic=clonezilla-live%2Fdoc%2F02_Restore_disk_image)

## Verified results

Completed December 7, 2026, using Clonezilla Live 3.3.5-3 AMD64 and a Windows 11 Pro lab guest on VirtualBox (UEFI, SATA, GPT).

| Check | Actual result |
| --- | --- |
| Disk identity | Captured the disposable 64 GiB Windows clone to the separate 80 GiB repository. The 70 GiB restore target was the only disk selected for overwrite. |
| Image verification | Clonezilla reported the `Win11-Lab-Baseline` image restorable after capture and again before restoring. |
| Disk restore | Clonezilla completed the full disk restore to the blank target and added a Windows Boot Manager entry. The source disk was not attached to the restore VM. |
| Independent boot and sign-in | Ejected the ISO and detached the repository without deleting it. Windows booted from the restored disk alone and the standard lab account reached the desktop. |
| File integrity | The recovered desktop marker's SHA-256 matched its pre-capture value exactly. |

**SHA-256 (before capture and after restore):** `2FCC0B08CCCA22FE3A81EACD3880ADC2EE7864A287D3525D5DD412B42DE77101`

**3. Saved-image check.** Clonezilla reported the image restorable. The optional log copy was skipped because the boot ISO was read-only; the image was on the separate NTFS repository.

![Clonezilla saved-image verification result](evidence/03-image-verification.png)

**4. Independent boot setup.** After shutdown, only the restored hard disk remained attached and the optical drive was empty.

![VirtualBox storage showing the restored disk and empty optical drive](evidence/04-restore-disk-only.png)

**5. Recovered marker.** PowerShell in the restored VM returned the same SHA-256 as the source marker.

![Windows desktop and SHA-256 of the recovered lab marker](evidence/05-restored-marker-sha256.png)

Publish only sanitized screenshots or text receipts. Do not upload disk images, virtual disks, real account details, host paths, keys, or passwords.

This is a **disk recovery** exercise, not a hypervisor snapshot, a generalized golden image, or a multi-device deployment. It does not establish Windows activation on different hardware. A separate [WinPE, Sysprep, and DISM lab](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/capture-and-apply-windows-using-a-single-wim?view=windows-11) can demonstrate generalized Windows deployment.

[Back to Project Athenaeum](../../README.md)

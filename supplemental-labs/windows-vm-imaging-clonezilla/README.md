# Windows 11 VM Imaging and Recovery with Clonezilla

After [Lab 06](../../lab-06-nmap-networking-basics/README.md), I wanted to put a workstation recovery exercise alongside the networking work. The scenario was simple: the Windows drive is gone, there’s a blank replacement, and all I have is the backup. Can I get back to the desktop and prove that a file made it through?

## Starting with a clean copy

I made a full clone from the clean baseline of my A+ troubleshooting VM and left the original alone. That gave me a Windows 11 Pro machine I could work on without risking the lab I use to study. I kept the VMs offline and used a plain text file on the desktop called `athenaeum-restore-marker.txt`. Before shutting Windows down, I ran `Get-FileHash` and saved the SHA-256 value outside the VM. Seeing the filename again would be a good sign. The hash would tell me whether the contents actually matched.

![The powered-off A+ VM and its clean baseline snapshot](evidence/01-clean-source-baseline.png)

![The independent source clone with its own virtual disk](evidence/02-isolated-clone-storage-layout.png)

## Making the backup

I kept three disks straight: the **64 GiB Windows source**, an **80 GiB NTFS disk to hold the image**, and a **blank 70 GiB disk for the restore**. The blank disk belonged to a separate VM. Keeping the original Windows disk out of that VM meant it couldn’t be picked by mistake when Clonezilla asked what to overwrite.

I booted the source clone from the verified Clonezilla Live ISO, mounted the repository with `device-image → local_dev`, and used `savedisk` to capture the whole Windows disk as `Win11-Lab-Baseline`. Clonezilla reported that the saved image was restorable. That was enough to move on to the recovery test.

![Clonezilla reporting that the saved image is restorable](evidence/03-image-verification.png)

## Starting over with a blank disk

I shut down the source, detached the repository without deleting it, and attached it to the restore VM. In Clonezilla I selected `restoredisk` and checked the destination against my disk map before confirming: `sda` was the blank 70 GiB disk, and `sdb2` was the repository partition. I kept the original partition layout and ran the image check again before letting Clonezilla write to the target.

When the restore finished, I shut down, ejected the ISO, and detached the repository. That left exactly one disk for the VM to boot from.

![The restored disk is the only hard disk attached, and the optical drive is empty](evidence/04-restore-disk-only.png)

## The part that proved it worked

Windows reached the sign-in screen. I signed in as the standard lab user, saw the test file on the desktop, and ran PowerShell again. The SHA-256 matched character for character:

`2FCC0B08CCCA22FE3A81EACD3880ADC2EE7864A287D3525D5DD412B42DE77101`

![PowerShell displaying the matching SHA-256 from the restored Windows desktop](evidence/05-restored-marker-sha256.png)

The lab taught me what to put in a recovery checklist: verify the image, verify the destination, then boot the restored system by itself and check something you knew was there before. This exercise recovered one lab workstation. It didn’t test a generalized Windows image, activation on different hardware, or a fleet rollout.

### Lab notes

- **Tools:** Clonezilla Live 3.3.5-3 AMD64, VirtualBox, Windows 11 Pro, and PowerShell. The Windows disk used GPT with UEFI and a virtual SATA controller.
- **Safety:** Worked on a disposable, fully decrypted clone using synthetic data. The original A+ VM and its snapshot stayed intact. The portfolio includes screenshots, not disk images or raw logs.
- **References:** [Clonezilla disk capture](https://clonezilla.org/show-live-doc-content.php?topic=clonezilla-live%2Fdoc%2F01_Save_disk_image) · [Clonezilla disk restore](https://clonezilla.org/show-live-doc-content.php?topic=clonezilla-live%2Fdoc%2F02_Restore_disk_image)

[Back to Lab 06](../../lab-06-nmap-networking-basics/README.md) · [Project Athenaeum](../../README.md) · [Continue to Lab 07: BusinessGuardianLab Network Setup](../../lab-07-businessguardianlab-network-setup/README.md)

# Plan: unattended AlmaLinux install with an OEMDRV disk (draft)

Status: **draft reminder**, not approved. Written 2026-12-04 by the consultant
from an idea Linny raised while writing `ozo-linux-lab-almalinux-10-vm.cfg` in
ozo-kickstart-library. Nothing here has been tested.

## The idea

Anaconda (the AlmaLinux installer) automatically looks for a volume labelled
`OEMDRV` and, if it holds a file called `ks.cfg`, uses it as the kickstart.
So instead of interrupting GRUB and typing `inst.ks=...` and the network
arguments, a script can:

1. Create a small VHDX (for example 64 MB), and initialise and format it as FAT
   with the label `OEMDRV`: `New-VHD`, `Mount-VHD`, `Initialize-Disk`,
   `New-Partition`, `Format-Volume -FileSystem FAT32 -FileSystemLabel OEMDRV`,
   all native to Windows.
2. Copy the kickstart into it as `ks.cfg`, then dismount it.
3. Attach it to `OZO Linux Lab AlmaLinux` **after** the OS disk and the four
   data disks, so it doesn't change which disk is `sda`.
4. Start the VM; the ISO boots and the install runs with no typing.
5. After the install, detach and delete the `OEMDRV` disk.

## Why it fits

- The kickstart's `ignoredisk --only-use=sda` already keeps the installer off
  every disk except the OS disk, so the `OEMDRV` disk and the ZFS data disks
  are left alone.
- The kickstart sets a static IP (172.16.1.3/24), so the install doesn't need
  the AD lab DC's DHCP. The installer still needs network for the package
  repositories, but no longer for fetching the kickstart itself.

## Things to settle first

- **Disk order (Inferred, not verified):** Hyper-V Gen 2 SCSI disks are
  expected to appear in LUN order, so the OS disk at LUN 0 is `sda`. Confirm
  with the first manual install before relying on it.
- **`reboot --eject`:** unverified on Hyper-V. If the ISO isn't ejected, the
  script should remove the DVD or change the boot order before the reboot
  matters.
- **Which kickstart goes on the disk:** a copy of
  `ozo-linux-lab-almalinux-10-vm.cfg` (works offline, but can drift from the
  library) or a short one that `%include`s the live HTTPS copy (always current,
  needs network). Ask the human.
- **Debian:** out of scope for this variant. Debian's installer uses preseed
  and finds its file differently; a later variant could cover it.

## Who

Linny owns the install design and the kickstart; Pshelly writes the
PowerShell and its Pester tests; Commela documents it. Contesta runs and
audits the tests once the script is maturing.

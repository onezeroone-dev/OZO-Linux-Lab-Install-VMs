# Knowledge

Labels: **Verified** (observed or tested, with evidence) · **Inferred**
(reasoned, not tested) · **Hypothesis** (to be tested)

## Environment and commands

- **No code and no tests yet.** There is no test command; PLAN.md M4 proposes a Pester suite. **Verified** (2026-12-04).
- The lab host is `ZA-XPS-8940`. The VMs come from `ozo-linux-lab-create-vms.ps1` in OZO-Linux-Lab-Create-VMs. **Verified**: that repo's README.

## Architecture and key facts

- `OZO Linux Lab AlmaLinux`: Generation 2, Secure Boot off, 80 GB OS disk plus 4 × 10 GB SCSI data disks for ZFS, the ISO as first boot device, switch `OZO AD Lab NAT`. **Verified**: OZO-Linux-Lab-Create-VMs README.
- Its kickstart is `ozo-linux-lab-almalinux-10-vm.cfg` in ozo-kickstart-library: no regular user, root password `password` expired with `chage -d 0 root`, static 172.16.1.3/24, gateway 172.16.1.1, DNS 1.1.1.1, `ignoredisk --only-use=sda`. **Verified**: decided by the human 2026-12-04; see that repo's docs.
- On the `OZO AD Lab NAT` network, the DC is 172.16.1.2 and its DHCP scope starts at 172.16.1.101. **Verified**: stated by the human, 2026-12-04.
- The kickstart is served from `main` of ozo-kickstart-library over HTTPS a few minutes after a merge. **Verified**: stated by the human.

## Pitfalls and fixes

- An expired root password also blocks SSH key logins (PAM forces the change), so the first login must be at the VM console. **Inferred** by Linny, 2026-12-04.

## Hypotheses to test

- Anaconda finds and uses `ks.cfg` on a FAT volume labelled `OEMDRV` attached as a Hyper-V SCSI disk. **Hypothesis**.
- The OS disk at LUN 0 is always `sda` in the installer. **Hypothesis**.

# Decisions

Append-only. Newest at the bottom. To change a decision, add a new entry that
supersedes the old one, and note that in the old entry.

## D1: The OEMDRV install belongs here, not in ozo-kickstart-library (2026-12-04)

- **Decision:** Automating the AlmaLinux VM install with an `OEMDRV` disk is this project's work.
- **Alternatives:** Notes in ozo-kickstart-library; an option of `ozo-linux-lab-create-vms.ps1`.
- **Why:** Decided by the human on 2026-12-04: the kickstart library holds kickstarts, not Hyper-V tooling, and installing is a separate step from creating the VMs.
- **Revisit if:** The human decides to merge this into OZO-Linux-Lab-Create-VMs.

## D2: Manual GRUB install until this project delivers (2026-12-04)

- **Decision:** For now the human installs by editing the GRUB line to add `inst.ks=<https URL>` and the network arguments.
- **Why:** Decided by the human on 2026-12-04; it works today and needs nothing built.
- **Revisit if:** M2 is done.

# Plan

## Goal

Install the operating systems into the OZO Linux Lab VMs with no typing at the
installer, so a VM can be rebuilt from scratch quickly and the same way every
time.

## Milestones

Legend: `[x]` done · `[~]` in progress · `[ ]` pending · `[-]` dropped

- [x] **M0: Project set up** (2026-12-04): repo created by the human, agent docs added.
- [ ] **M1: Confirm scope and approve a plan**: answer STATUS.md open questions. Draft: [plans/ozo-linux-lab-install-vms-oemdrv-plan-1.md](plans/ozo-linux-lab-install-vms-oemdrv-plan-1.md).
- [ ] **M2: Unattended AlmaLinux install via an `OEMDRV` disk**: build the disk, attach it, boot, install, detach.
- [ ] **M3: Live test on the lab host** (`ZA-XPS-8940`): a full install of `OZO Linux Lab AlmaLinux`, then a check that the VM matches the kickstart.
- [ ] **M4: Automated test suite (missing; CRITICAL)**: Pester tests with Hyper-V and storage cmdlets mocked, runnable on a normal workstation; the live install stays a separate, opt-in test.
- [ ] **M5: Documentation with Commela**: README and comment-based help in the house style.

## Plan variants

| Plan file | Status | Notes |
|---|---|---|
| `plans/ozo-linux-lab-install-vms-oemdrv-plan-1.md` | Draft | Only variant; written 2026-12-04 by the consultant from Linny's idea. |

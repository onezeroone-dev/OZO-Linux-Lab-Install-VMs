# Status: resume here

Last handoff: 2026-12-04

The project was created on 2026-12-04 and holds only a LICENSE (GPL-2.0), a
title-only README and these agent docs. No code yet. The human moved Linny's
`OEMDRV` idea here from ozo-kickstart-library: attach a small disk labelled
`OEMDRV` that holds the kickstart, so Anaconda finds it without anyone typing
at the GRUB menu. It's recorded as a draft plan, not yet approved:
[plans/ozo-linux-lab-install-vms-oemdrv-plan-1.md](plans/ozo-linux-lab-install-vms-oemdrv-plan-1.md).

Until this project delivers, the human installs the AlmaLinux VM by hand:
interrupt GRUB, press `e`, append `inst.ks=<https URL of the kickstart>` (plus
the static-network arguments documented in the kickstart's header), then
Ctrl+X.

There is no automated test suite yet; under the global testing standard that
is critical, and it's PLAN.md M4.

## Blocker

None. The plan waits for the human to confirm the scope (open questions).

## Next steps

1. Ask the human the open questions below, then turn the draft plan into an
   approved one (Linny for the install design, Pshelly for the PowerShell).
2. Wait until `ozo-linux-lab-almalinux-10-vm.cfg` is merged to `main` in
   ozo-kickstart-library and one manual install has succeeded. That install
   settles the disk-order and `reboot --eject` questions in KNOWLEDGE.md,
   which the OEMDRV design depends on.
3. Write a Pester suite alongside the first code (M4).

## Done but unverified

- Nothing built. The OEMDRV approach is untested in this lab (see KNOWLEDGE.md).

## Open questions

- Scope: the AlmaLinux VM only, or the Debian VM too (Debian uses preseed, not kickstart, and has its own way to find a preseed file)?
- Form: a separate script, or a later option of `ozo-linux-lab-create-vms.ps1`? The human put it in its own repo, which suggests a separate script.
- Should the `OEMDRV` disk carry a copy of the kickstart (offline, pinned version) or only a tiny kickstart that `%include`s the live HTTPS one?
- Licence: GPL-2.0 here, GPL-3.0 in ozo-kickstart-library. Intended? Lawra can check whether it matters if files are copied between them.

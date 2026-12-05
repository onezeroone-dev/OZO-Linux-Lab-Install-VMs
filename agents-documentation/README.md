# Agent documentation: OZO-Linux-Lab-Install-VMs

OZO-Linux-Lab-Install-VMs is a new One Zero One project (created 2026-12-04).
Its intended job is to install the operating systems into the OZO Linux Lab
VMs that the sibling project OZO-Linux-Lab-Create-VMs creates, starting with
an unattended AlmaLinux 10 install that uses a kickstart from
ozo-kickstart-library. Its exact scope is still open (see STATUS.md).

These files carry project state between sessions. They're written for an
agent, but they're readable by the operator. They're maintained by the
`handoff` skill.

## Reading order for a new session

1. [STATUS.md](STATUS.md): where things stand and what to do next. Start here.
2. [PLAN.md](PLAN.md): goals and milestones, done and pending.
3. [KNOWLEDGE.md](KNOWLEDGE.md): facts, commands, pitfalls and expertise.
4. [DECISIONS.md](DECISIONS.md): why things are the way they are.
5. [SOURCES.md](SOURCES.md): research references.
6. [LOG.md](LOG.md): session history, if you need more context.

Approved plans are kept in [plans/](plans/), named
`<project>-<subject>-plan-<variant>.md`. The current draft is
[plans/ozo-linux-lab-install-vms-oemdrv-plan-1.md](plans/ozo-linux-lab-install-vms-oemdrv-plan-1.md).

## Other project docs

- [../README.md](../README.md): title only so far.
- [../LICENSE](../LICENSE): GPL-2.0.

Related repos (siblings under `~/Git/Orchestrator`):

- `OZO-Linux-Lab-Create-VMs`: creates the Hyper-V VMs (`ozo-linux-lab-create-vms.ps1`). This project starts where that one stops.
- `ozo-kickstart-library`: holds `ozo-linux-lab-almalinux-10-vm.cfg`, the kickstart for the AlmaLinux VM.
- `~/Git/Orchestrator/claude/labs/ozo-linux-lab.md`: the lab's plan and build sheet.

## Contributors

Agents who have worked on this project, with their role. Each handoff adds
anyone new. Commela builds the credits in the repo's root README from this
list, so keep it accurate and don't remove past contributors.

- Claude (consultant): project setup and the first plan

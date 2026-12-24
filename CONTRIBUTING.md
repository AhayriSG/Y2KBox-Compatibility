# Contributing

Thanks for helping document software compatibility with Y2KBox.

**Submit compatibility reports through GitHub Issues.** You do not need to edit repository files or open a pull request to report whether a game or application works.

[Submit a compatibility report](https://github.com/AhayriSG/Y2KBox-Compatibility/issues/new?template=compatibility-report.yml).

## Before submitting

- Search existing issues to see whether the same software version and a similar configuration have already been reported.
- Report the exact software name and version where possible.
- Keep reports focused on one software title and tested version. Separate reports are useful when versions behave differently or when a materially different configuration changes the result.
- Report what you actually tested. Do not mark software as Working based only on successful installation or launch if you did not test its normal functionality.

## What to include

Please provide as much of the following as you can:

- Software name, version, and whether it is a game or application.
- Y2KBox version or build.
- Host operating system and execution backend (TCG or KVM).
- Guest operating system.
- Display resolution and relevant settings.
- Installation and launch results.
- What features or scenarios you tested and how the software behaved.
- Problems encountered, steps to reproduce them, and any workarounds.
- Screenshots, videos, logs, or other diagnostic evidence, if available.

You do not need to document virtual hardware. You can submit a report even if some details are unknown; be clear about what you could and could not test.

For help collecting useful screenshots, logs, and diagnostic evidence, see the [Y2KBox Diagnostics Guide](https://github.com/AhayriSG/Y2KBox/blob/main/docs/DIAGNOSTICS.md).

## Choosing a compatibility status

Choose one status based on the behavior you actually tested, judged against expectations for the software's original era:

- **Working:** Functions as expected out of the box, with performance and behavior in line with its era.
- **Good enough:** Usable, but may need workarounds and has minor glitches, performance or other issues.
- **Unacceptable:** Severe glitches, performance problems, or missing functionality make the experience impractical.
- **Broken:** Fails to launch, crashes, hangs, or otherwise cannot reach a usable state.

Do not use an **Untested** status. If you have not tested the software, there is no compatibility result to submit yet.

## Keep reports evidence-based

Distinguish confirmed behavior from guesses about the cause. If you suspect a Y2KBox issue, describe the symptoms and include diagnostic evidence rather than assuming the cause. Mention workarounds and whether an issue is repeatable.

Be respectful and keep discussion focused on the software and the reported compatibility behavior.

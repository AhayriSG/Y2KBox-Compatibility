# Contributing

Thanks for helping document software compatibility with Y2KBox.

**Submit compatibility reports through GitHub Issues.** You do not need to edit repository files or open a pull request to report whether a game or application works.

[Submit a compatibility report](https://github.com/AhayriSG/Y2KBox-Compatibility/issues/new?template=compatibility-report.yml).

## Before submitting

- Search existing issues for the same game or application before creating a report.
- If the same game or application already has a report for a **different host operating system**, you may create a separate issue for the host OS you tested. For example, the same game can have one report for a Windows host and another for a Linux host. Keep the same software title, select your actual host OS and matching backend label, and link the related report in your new issue so readers can compare the results.
- **Do not create another issue for the same game or application on the same host operating system.** Add your new test results as a comment to the existing issue. This also applies when testing a newer Y2KBox build or a different software version; keep the report's history and follow-up results together in that issue.
- Use the software's full title in the issue title. Include its version, edition, patch, or build in the **Software version** field when known.
- Report what you actually tested. Do not mark software as **Working** based only on successful installation or launch if you did not test its normal functionality.

## What to include

Fill in the report form with the information available to you:

- **Software version:** edition, patch, build, or release information, if known.
- **Software type and compatibility status:** choose the appropriate options.
- **Y2KBox version or build:** identify the build you tested.
- **Host OS and Guest OS:** select the operating systems used for the test. Also apply the matching execution-backend label: **Windows (TCG)** for a Windows host using QEMU TCG, or **Linux (KVM)** for a Linux host using QEMU KVM.
- **Test environment:** include the display resolution, refresh rate, and relevant graphics settings.
- **Test results:** describe what you tested, what worked, and any problems or limitations.
- **Execution backend label:** use **Windows (TCG)** for Windows-host tests running under TCG, or **Linux (KVM)** for Linux-host tests running under KVM. These labels identify the host/backend combination; they do not describe the Windows XP guest.
- **Evidence and additional information:** attach screenshots, videos, logs, or diagnostic output, and link useful reference information where available.

You can submit a report even if some optional details are unknown. Be clear about what you could and could not test. Virtual hardware details are not needed.

For help collecting useful screenshots, logs, and diagnostic evidence, see the [Y2KBox Diagnostics Guide](https://github.com/AhayriSG/Y2KBox/blob/main/docs/DIAGNOSTICS.md#investigating-graphics-and-performance-issues).

## Optional reference tests

The report form includes separate fields for **VMware Workstation compatibility** and **DXVK compatibility**. These are independent reference tests, not components of Y2KBox.

- If you have tested the software in VMware Workstation, describe the result and any graphics-related issues.
- If you have tested it with DXVK on your host system, describe the result and any differences or problems. The [DXVK issue tracker](https://github.com/doitsujin/dxvk/issues/) may contain reports about the same software.
- These tests are optional. Leave the fields blank if you have not performed them.

You can also include relevant information from the software's [PCGamingWiki](https://www.pcgamingwiki.com/wiki/Home) page, such as graphics APIs, known issues, patches, or compatibility notes. Clearly distinguish published information from your own test results.

## Limitation labels

Use these labels independently; they describe different aspects of a report:

- **vmware-known-issues:** Apply when the report documents a known compatibility problem in VMware Workstation. This includes historical or published VMware problems that Y2KBox has avoided or fixed. The label records VMware findings; it does not imply that the problem remains in Y2KBox.
- **driver-limitation:** Apply when an unresolved virtual-GPU-driver compatibility issue affects the software in Y2KBox and the same issue is also present in VMware Workstation.

Both labels apply when a known VMware problem also remains unresolved in Y2KBox. Use only **vmware-known-issues** when Y2KBox handles the documented VMware problem correctly. Do not use **driver-limitation** unless the same unresolved virtual-GPU-driver issue affects both VMware Workstation and Y2KBox.


## Copy protection and external issues

Copy-protection behavior is not, by itself, a Y2KBox compatibility issue. Errors or unusual behavior caused by a game's own copy-protection system should be documented as an external caveat, not treated as a Y2KBox defect. Do not lower the compatibility status solely because of confirmed external copy-protection behavior when the game otherwise functions as expected. If evidence suggests that Y2KBox causes or contributes to the problem, report the symptoms and investigate it as a potential compatibility issue rather than assuming it is external.

## Choosing a compatibility status

Choose one status based on the behavior you actually tested, judged against expectations for the software's original era:

- **Working:** Functions as expected out of the box, with performance and behavior in line with its era.
- **Good enough:** Usable, but may need workarounds or have minor glitches, performance, or other issues.
- **Unacceptable:** Severe glitches, **single-digit** FPS, or missing functionality makes the experience impractical.
- **Broken:** Fails to launch, crashes, hangs, or otherwise cannot reach a usable state.

There is no **Untested** status. If you have not tested the software, there is no compatibility result to submit yet.

## Keep reports evidence-based

Distinguish confirmed behavior from guesses about the cause. If you suspect a Y2KBox issue, describe the symptoms and include diagnostic evidence rather than assuming the cause. Mention workarounds and whether an issue is repeatable.

Be respectful and keep discussion focused on the software and the reported compatibility behavior.

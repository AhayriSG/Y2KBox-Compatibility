# Y2KBox Compatibility

A community-maintained compatibility database for **games and applications running in Y2KBox**.

Use this repository to share what works, what does not, and what limitations you encounter when running Windows XP-era software in Y2KBox. Reports are submitted through [GitHub Issues](https://github.com/AhayriSG/Y2KBox-Compatibility/issues).


## Compatibility statistics and ratings

These figures include only open reports labelled **Game** and **Windows (TCG)**. Most emulation projects present compatibility statistics primarily around games, and users generally look to these figures to understand how well an emulator runs games. Mixing games with general-purpose applications could give a misleading impression of gaming compatibility by making it appear better or worse than it is. The issue tracker still welcomes both games and applications; applications are simply excluded from these game-focused statistics. Windows (TCG) is currently the most extensively tested environment. **Linux (KVM) reports are still available** [in the issue tracker](https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=is%3Aissue+state%3Aopen+label%3A%22Linux+%28KVM%29%22).

The figures are updated automatically from **open issues** carrying each compatibility status label.

<!-- compatibility-stats:start -->
<table>
  <thead>
    <tr>
      <th>Compatibility status</th>
      <th>Meaning</th>
      <th align="right">Open reports</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=is%3Aissue%20is%3Aopen%20label%3AWorking"><strong>Working</strong></a></td>
      <td>Functions as expected out of the box, with performance and behavior in line with its era.</td>
      <td align="right">22 (55%)</td>
    </tr>
    <tr>
      <td><a href="https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22Good%20enough%22"><strong>Good enough</strong></a></td>
      <td>Usable, but may need workarounds or have minor glitches, performance or other issues.</td>
      <td align="right">11 (27%)</td>
    </tr>
    <tr>
      <td><a href="https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=is%3Aissue%20is%3Aopen%20label%3AUnacceptable"><strong>Unacceptable</strong></a></td>
      <td>Severe glitches, <strong>single digit</strong> FPS, or missing functionality make the experience impractical.</td>
      <td align="right">3 (7%)</td>
    </tr>
    <tr>
      <td><a href="https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=is%3Aissue%20is%3Aopen%20label%3ABroken"><strong>Broken</strong></a></td>
      <td>Fails to launch, crashes, hangs, or otherwise cannot reach a usable state.</td>
      <td align="right">4 (10%)</td>
    </tr>
  </tbody>
</table>
<!-- compatibility-stats:end -->

Ratings describe the tested software version and configuration, not every release of that software. Choose one status based on the experience you actually tested.

Copy-protection behavior is not, by itself, a Y2KBox compatibility issue. If a game shows an error or unusual behavior because of its own copy-protection system, document it as an external caveat and do not treat it as a Y2KBox defect or lower the compatibility rating for that reason. If there is evidence that Y2KBox causes or contributes to the problem, report that as a compatibility issue and investigate it separately.

There is no **Untested** status. Software without a submitted, verified report simply has no compatibility report yet.


## What do the compatibility statuses actually mean?

### Working

Compatibility is judged against the expectations of the software's original era—not modern gaming standards.

For example, a game that runs well at 800×600 or 1024×768 with period-appropriate performance can be **Working**. It does not need to support 1080p, 144 Hz, ultrawide displays, modern graphics features, or other enhancements that were not expected at the time.

A report should describe the actual tested experience. Include the resolution, settings, host operating system, and execution backend where possible.

### Good enough

**Good enough** typically means the software is usable, but performance is not optimal for the tested configuration. Minor glitches, other issues, or required workarounds may also be present. So far, our testing suggests that suboptimal performance is the most common reason for this rating.

## What can be reported?

Both games and general-purpose software are welcome, including:

- PC games and game launchers
- Productivity and office applications
- Multimedia, graphics, and audio software
- Utilities and system tools
- Development tools and programming environments
- Installers and other Windows XP-compatible software

Reports can cover installation, startup, normal use, graphics, audio, input, networking, performance, crashes, freezes, and workarounds.

## Labels

In addition to a compatibility status, reports can use labels to identify their type or technical area:

- [**Game**](https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=state%3Aopen%20label%3AGame) — a game or game-related software.
- [**Application**](https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=state%3Aopen%20label%3AApplication) — a general-purpose application.
- [**Windows (TCG)**](https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=state%3Aopen%20label%3A%22Windows%20%28TCG%29%22) — tested on a Windows host using QEMU's TCG emulation backend.
- [**Linux (KVM)**](https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=state%3Aopen%20label%3A%22Linux%20%28KVM%29%22) — tested on a Linux host using QEMU's KVM acceleration backend.
- [**dxvk**](https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=state%3Aopen%20label%3Adxvk) — issues involving DXVK, including compatibility, rendering, and configuration.
- [**ddraw**](https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=state%3Aopen%20label%3Addraw) — the game uses DirectDraw.
- [**d3d7**](https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=state%3Aopen%20label%3Ad3d7) — the game uses Direct3D 7.
- [**d3d8**](https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=state%3Aopen%20label%3Ad3d8) — the game uses Direct3D 8.
- [**d3d9**](https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=state%3Aopen%20label%3Ad3d9) — the game uses Direct3D 9.
- [**openGL**](https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=state%3Aopen%20label%3AopenGL) — the game uses OpenGL for rendering.
- [**vmware-known-issues**](https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=state%3Aopen%20label%3Avmware-known-issues) — known VMware Workstation compatibility issues, including those Y2KBox avoids or fixes.
- [**driver-limitation**](https://github.com/AhayriSG/Y2KBox-Compatibility/issues?q=state%3Aopen%20label%3Adriver-limitation) — unresolved virtual-GPU-driver issues also present in VMware Workstation.
- **invalid** — the report does not appear to be valid.

## Submit a compatibility report

[Open a new compatibility report](https://github.com/AhayriSG/Y2KBox-Compatibility/issues/new?template=compatibility-report.yml).

If the same game or application already has a report for a **different host operating system**, you can submit a separate report for the host OS you tested. For example, Windows-host and Linux-host reports are both welcome for the same game. Use the same software title, select your actual host OS, and link the related report so readers can compare the results.

**Do not create a second issue for the same game or application on the same host operating system.** Add new test results, newer Y2KBox build results, or additional software-version findings as a comment on the existing issue instead.

See [CONTRIBUTING.md](CONTRIBUTING.md) for reporting guidance.

## Browse reports

[View all compatibility reports and discussions](https://github.com/AhayriSG/Y2KBox-Compatibility/issues).

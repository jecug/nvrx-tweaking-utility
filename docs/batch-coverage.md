# Batch coverage

The utility has **83 visible cards and 2 Overview-only maintenance tools**, not a registry-value catalogue.

| Item | Count |
| --- | ---: |
| Script actions total | 81 |
| Visible script actions | 79 |
| Guide links | 4 |
| Overview-only maintenance actions | 2 |
| **Visible Tweaks** | **83** |
| **Backend actions total** | **85** |

## Source sections

These are the source batch actions represented by the utility, grouped by category:

- **Performance** - Win32Priority, MMCSS, FTH, HAGS, Game Bar/GameDVR, FSE, Game Mode, windowed
  optimizations, **Nvidia GPU Optimization**, **AMD GPU Optimization**.
- **System** - NTFS, hibernation, power plan, KBM, xHCI-IMOD, network, device manager, unused drivers,
  print spooler, Bluetooth.
- **Privacy** - telemetry, Windows privacy, tailored experiences, shared experiences, sync, Insider,
  ads.
- **Debloat** - app debloat, OneDrive, Outlook, AI, startup, services, Edge, PC Health Check, Xbox.
- **Apps** - Chrome, Brave, Edge, Firefox, Discord, TikTok.
- **Security** - hardening, updates, mitigations, UAC, Defender removal, firewall.
- **Customization** - Windows 11 cosmetics, notifications, branding, This PC menu.

The scripts are one-way actions, not reversible registry values. There is no on/off state detector and
no fake toggle; each card has **Apply**, and the result is the script exit code. The output panel was removed.

## Disable RDP / Remote Access

Stops/disables RDP, Remote Assistance, Remote Registry, WinRM, RAS and session services; blocks RDP/WinRM firewall ports; disables remote tasks; locks mstsc/msra and removes their Safer exceptions.

## Disable Old Games Support

Disables NTVDM, .NET 3.5, DirectPlay, PCA/AppCompat, GameUX, legacy DirectDraw/Direct3D paths, NetDDE, legacy WAN drivers and the compatibility SDBs/tasks. This breaks old games and legacy installers.

## Maintenance

- **Install Important Runtimes** reproduces the batch download/install block for .NET 9 Runtime/SDK,
  .NET Desktop 8, Visual C++ AIO and DirectX.
- **Repair Your PC** runs DISM `/Online /Cleanup-Image /RestoreHealth` and `sfc /scannow`.

Both are Overview-only and hidden from the Tweaks list/category filter.

## BIOS Tweaker

BIOS Tweaker is a separate editor page, not a batch tweak. It runs the bundled SCEWIN exporter/importer against the live firmware's own question names and option tables. It writes no vendor offsets from a generic profile; unexposed settings are skipped. Before import it saves `nvram.txt.bak` and produces a reviewable `bios_import.txt`. Import requires a reboot and firmware may refuse protected variables.

## Other pages

The **Interrupt Tweaker** and **Game Tweaker** are separate editor pages, not part of the 83 visible script tweaks. Interrupt scans present devices and NVMe drives and writes IRQ policy / MSI / priority under
tweaks. Interrupt scans present devices and NVMe drives and writes IRQ policy / MSI / priority under
the device instance key; Game edits the selected game's plain-text config with `.bak` backups,
including Minecraft Java `options.txt`, and can apply CPU affinity/priority to the running game
process. Neither is counted in the 83.

## No Nvrx.bat, no Apply all

`Nvrx.bat` is **not copied, embedded or executed**. There is no full-batch card and no runtime
dependency on the file. There is also no Apply-all action; each section is applied individually.

## Execution model

- **PsExec is required** and shipped as `PsExec.exe`. Scripts run as LOCAL SYSTEM with
  `PsExec -s -i`.
- If PsExec is blocked, a duplicated SYSTEM token from `winlogon.exe`/`services.exe` is used as a
  fallback.
- Before staging, `HKCU\` is rewritten to `HKU\<interactive-user-SID>\`, and the wrapper exports your
  `USERPROFILE`, `LOCALAPPDATA`, `APPDATA`, `TEMP` and `TMP`. This keeps per-user writes in your profile
  even though the process is SYSTEM.
- After every script, AppPrivacy `LetAppsAccessCamera` / `LetAppsAccessMicrophone` values of `2` are changed to `0`.
- Output is redirected to an internal per-script log. The final state is
  reported only after the process exits.

## Language bar

The scripts can disable input features or the CTF monitor. **Overview -> Input -> Restore language bar**
sets `MultilingualEnabled=1`, `ShowInputIndicator=1`, re-enables `MsCtfMonitor` and starts `ctfmon.exe`.
Sign out or restart Explorer if the taskbar does not redraw immediately.

## What is not covered

The 72 section scripts are the original V4 set. Sections of the current `Nvrx.bat` that were never in that set
(for example some installers, download-only sections and newer additions) are **not** represented as
individual cards. There is intentionally no `Nvrx.bat` fallback.

















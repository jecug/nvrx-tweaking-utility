# Nvrx PC Tweaking Utility V4.0.5

**A single-window, black-and-white Windows tweaking utility with a C++ / Dear ImGui front end and a Rust backend.** 83 visible tweak cards backed by the exact batch sections, plus dedicated Interrupt, Game and BIOS Tweaker pages — all in one binary.

![Overview](docs/screenshot-overview.png)

![Tweaks](docs/screenshot-tweaks.png)

| Interrupt | Game |
| --- | --- |
| ![Interrupt](docs/screenshot-interrupt.png) | ![Game](docs/screenshot-game.png) |

> **Note:** This repository is **source-available only**. You may read and learn from the code, but copying, modifying, redistributing or using it in your own projects is prohibited. See [LICENSE](LICENSE).

---

## What it does

- **83 visible cards**:
  - **79 visible script actions** (81 script actions total, including the 2 Overview-only maintenance tools).
  - **4 guide links** (NVIDIA overclock, Ryzen, Intel, NVIDIA driver debloat).
  - **System check** is included in the script-action count.
- **Overview-only tools:** **Install Important Runtimes** and **Repair Your PC**. They are not shown on the Tweaks page.
- **Five pages:** Overview, Tweaks, Interrupt, Game and BIOS Tweaker.
- **Real progress** on Tweaks: each script runs on a worker thread and only reports Completed/Failed after the process exits; there is no output/log panel.
- **Runs scripts as LOCAL SYSTEM through PsExec** (`-s -i`), with a duplicated SYSTEM-token fallback.
- **HKCU stays your hive:** `HKCU\` paths are rewritten to `HKU\<your-SID>\`, and the wrapper exports your `USERPROFILE`, `LOCALAPPDATA`, `APPDATA`, `TEMP` and `TMP`.
- Fixed **960x600** borderless window, custom title bar, minimize/close tiles, no resize border.
- **Restart PC**, **Install Important Runtimes**, **Repair Your PC** and **Restore clipboard history** on Overview.
- No mouse automation: the utility only reacts to clicks and never synthesizes input.

## Pages

| Page | Contents |
| --- | --- |
| Overview | machine summary, restart, Install Important Runtimes, Repair Your PC |
| Tweaks | 83 script tweaks with category filter |
| Interrupt | IRQ Device Policy / MSI Mode / IRQ Device Priority per device; NVMe feature rows |
| Game | Minecraft / Fortnite / CS2 / Roblox / Roblox FFlags / Rocket League / Valorant config rows |
| BIOS | SCEWIN-backed board-specific NVRAM export, semantic recommendations, reviewable import plan and backup restore |

## Tweaks page

Each card is a one-way script action, not a fake reversible toggle:

- **Apply** runs the section, **Open guide** opens the URL.
- **Disable RDP / Remote Access** stops/disables RDP, Remote Assistance, Remote Registry, WinRM and RAS, blocks ports 3389/5985/5986 and locks mstsc/msra.
- **Repair Internet / Network** restores Ndisuio, WlanSvc, DHCP, DNS and EAP services and renews the address — the recovery card if a network tweak left you offline.
- **Disable Old Games Support** disables NTVDM, .NET 3.5, DirectPlay, PCA/AppCompat, GameUX, legacy DirectDraw/Direct3D, NetDDE and legacy WAN drivers, and removes the compatibility SDBs/tasks.
- **Category** filters All / Performance / Guides / System / Privacy / Debloat / Apps / Security / Customization / Tools.
- Completed/Failed is the script exit code; the log panel was removed.
- There is **no Apply all** action.

## Interrupt Tweaker

- **Scan** enumerates present USB, network, disk, display and media devices and builds three rows per device: **IRQ Device Policy**, **MSI Mode** and **IRQ Device Priority**.
- NVMe drives expose arbitration, TLER, volatile write cache, queues, coalescing and APST.
- **Recommended NVMe** stages write-cache off + APST off; **Apply registry** and **Apply NVMe** write and verify the staged rows.
- Registry values take effect after re-enumeration/restart.
- The deep MMIO/PCIe register half (which needed RW-Everything) is not included.

## Game Tweaker

- **Minecraft**, Fortnite, CS2, Roblox, Roblox FFlags, Rocket League and Valorant profiles.
- Minecraft edits Java `%APPDATA%\.minecraft\options.txt`: 260 FPS cap, 12 chunk render distance, 8 chunk simulation distance, Fancy graphics, smooth lighting, entity shadows, decreased particles, VSync off, VBO on, 4 mipmap levels, biome blend 3, fast clouds, raw mouse input, auto-jump/toggle crouch/pause-on-focus off.
- Each row shows the file's current value and accepted values. **Recommended** stages suggestions; **Apply settings** writes picked rows and skips values that already match.
- Close the game first; apply refuses while the game profile process is running.
- Writes keep a `.bak` and replace the original through a `.nvrx` temp file.
- Edits the games' own plain-text configs, never binaries or memory.

### CPU affinity & thread priorities

- Choose **CPU selection: All logical / Physical cores** and a **CPU count** (capped at the machine's logical processors, or physical cores in physical mode).
- Choose **Process priority: Normal / Below Normal**. There is deliberately **no Above Normal or High**: raising the process class also boosts the game's idle helper threads and usually loses performance.
- **Boost busy threads only** samples each thread's kernel+user time over 250 ms and raises only the busiest ones to `THREAD_PRIORITY_ABOVE_NORMAL`; every other thread is reset to `NORMAL`.
- **Apply to running game** uses `SetProcessAffinityMask`, per-thread affinity and `SetPriorityClass` on the running profile process (for Minecraft, `javaw.exe`), then reads the values back.
- **Minecraft Java** also has **Apply Minecraft JVM threads**, which writes `-XX:ActiveProcessorCount`, `-XX:ParallelGCThreads` and `-XX:ConcGCThreads` into `launcher_profiles.json` (with a `.bak`). Close Minecraft and the launcher first.
- For machines above 64 CPUs, existing threads are pinned per processor group with `SetThreadGroupAffinity`; physical-core selection falls back to logical across groups.
- It still does **not** change another game's internal worker-thread count, adjust system/OS thread priorities outside the game, pin threads created later, or persist affinity across relaunches.

### Camera / microphone policy

After every script, the wrapper checks `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy\LetAppsAccessCamera` and `LetAppsAccessMicrophone`. If either is `2` (force deny), it is changed to `0` (user in control). This runs as SYSTEM and preserves the script exit code.

## BIOS Tweaker

- Bundles SCEWIN with its required AMI drivers under `bin\Release\SCEWIN`.
- Exports the board's own NVRAM through SCEWIN and reports how many setup variables it parsed (e.g. `Loaded 4012 setup variables`).
- The editable list shows only settings that have a safe recommendation **and** a value that differs from the current one. Unmatched, option-less and protected variables are not shown, so nothing is ever written blind.
- Built-in semantic rules recommend only when a setting name matches and a compatible option is present; there is no user-provided BIOS list.
- **Write plan** creates a reviewable import script and a backup; **Import NVRAM** applies it and requires reboot. Restore backup stages the previous export for re-import.
- SCEWIN cannot bypass firmware locks. Some vendors reject protected variables; errors are surfaced, never force-written. Review every recommended change before import.

## PsExec and the SYSTEM runner

`PsExec.exe` must stay next to the executable. It is the primary launcher. The fallback duplicates a SYSTEM token from `winlogon.exe`/`services.exe` and calls `CreateProcessAsUserW`. The old blanket "access denied by Windows (protected key)" result from the registry-card layer no longer exists because that layer is gone.

## Recommended safety steps

Before applying tweaks:

1. **Create a System Restore Point** — the utility has no undo. Most cards are safe, but the Security cards (Defender removal, firewall off, UAC off, mitigations off) and the Edge/Xbox removals are destructive and clearly marked.
2. **Close games** before applying Game Tweaker rows; every rewritten config keeps a `.bak`.
3. **BIOS flow** — a pristine `nvram.txt.bak` is saved automatically before every write plan. Some firmware refuses protected variables; errors are surfaced, never forced.

## Build

Requirements: Windows 10/11 x64, Visual Studio 2022 with Desktop C++, CMake 3.20+, Rust via rustup.

```bat
build.bat
```

Outputs:

- `bin\Release\Nvrx PC Tweaking Utility V4.exe` — `requireAdministrator` manifest
- `bin\Release\Nvrx PC Tweaking Utility v4 Backend.dll`
- `bin\Release\PsExec.exe`

There is **no `Nvrx.bat` dependency** at runtime. The C++ target links the static MSVC runtime; the Rust DLL uses only Windows system libraries. Rust tests cover FFI buffers, action metadata, unique ids, game config parsing and processor-group affinity.

## Project layout

```
frontend/
  Host/                  Win32 window, D3D11, frame capture hook
  ImVex/                 ImVex shell, greyscale palette, fixed layout
  Menu/                  backend loader, session state, five pages
  Assets/                fonts and PsExec launcher
  ThirdParty/imgui/      Dear ImGui + Win32/DX11 backends
backend/
  src/actions.rs         83 visible actions + 2 hidden Overview-only tools
  src/actions_runtime.rs async runner, PsExec/token, HKCU redirect, status, language repair
  src/system_runner.rs   duplicated SYSTEM-token fallback
  src/interrupt.rs       Interrupt Tweaker: device scan, IRQ registry, NVMe
  src/game.rs            Game Tweaker: profiles, rows, safe config writes, group-aware affinity/priority
  src/bios.rs            BIOS Tweaker: SCEWIN parser, semantic rules, safe import/backup
  src/registry.rs        small registry helper used by the language repair
  src/sysinfo.rs         OS / CPU / GPU / RAM, restart
  src/lib.rs             C ABI for tweaks, interrupt, game, BIOS, job/log and machine info
docs/                    coverage notes, verification notes and screenshots
```

## Coverage and tests

- [Batch coverage](docs/batch-coverage.md) — exactly which 83 visible script tweaks exist and what they run.
- [Verification notes](docs/verification.md) — build, Rust tests, UI/OCR checks and screenshots.
- Third-party components and their licenses: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

The original `qur` project is untouched; this is a re-themed shell with its own window and backend.

## License

Source is available for reading only — all rights reserved by Nvrx. See [LICENSE](LICENSE).

## Links

- Website: [nvrx-tweaking.vercel.app](https://nvrx-tweaking.vercel.app)
- Discord: [discord.gg/8Dfa6qQqsb](https://discord.gg/8Dfa6qQqsb)

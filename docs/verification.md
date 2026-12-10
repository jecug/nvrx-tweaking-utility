# Verification notes

## V4.0.5 — connectivity fixes

- `Disable Unused Drivers` no longer sets `ndisuio` (NDIS user-mode I/O, required for
  WLAN/WWAN), `dot3svc` (Wired AutoConfig / 802.1X), `EapHost`, `NdisWan`,
  `NdisVirtualBus`, `Ndu`, `lltdio`, `rspndr` or `NetBIOS` to disabled. Those were the
  cause of "no internet after tweaks", including on Ethernet via 802.1X.
- `Disable Unneeded Services` no longer disables `Ndu`.
- `Apply Network Tweaks` no longer runs `ipconfig /release` before the resets, and now
  finishes by restoring `Ndisuio`, `Dhcp`, `Dnscache`, `NlaSvc`, `netprofm`, `Wcmsvc`,
  `WlanSvc`, `dot3svc`, `EapHost` and `Ndu`, then renewing DHCP.
- New `Repair Internet / Network` card restores every network component and rebinds
  the adapters, for PCs already left offline.
- Fixed a malformed `reg add ... /f\ >nul` line in the network script.
- Regression tests: no tweak may disable a protected network component, and every
  script must end with an explicit `exit /b` code so a harmless failing command (for
  example `net start` on an already-running service) is not reported as a failed tweak.

Recorded while building and testing the 83-visible-tweak utility with Interrupt, Game and BIOS Tweaker pages.

## Environment

| Item | Value |
| --- | --- |
| OS | Windows 11 (build 26200, 25H2) |
| Compiler | MSVC 19.44.35229 (Visual Studio 2022) |
| CMake | 4.5.0-rc2 |
| Rust | rustc 1.99.1 / cargo 1.99.1 |
| Windows SDK | 10.0.26100.0 |

## Build

```
build.bat
```

Outputs:

- `bin\Release\Nvrx PC Tweaking Utility V4.exe` - 1,738,240 bytes (1.66 MiB)
- `bin\Release\Nvrx PC Tweaking Utility v4 Backend.dll` - 1,121,792 bytes (1.07 MiB)
- `bin\Release\PsExec.exe` - 834,936 bytes

No `Nvrx.bat` is copied or required. The executable has a `requireAdministrator` manifest:

```xml
<requestedExecutionLevel level="requireAdministrator" uiAccess="false" />
```

## Rust tests

```
cargo test --release --manifest-path backend\Cargo.toml
```

```
running 35 tests
test game::tests::every_profile_has_unique_ids_and_keys ... ok
test game::tests::every_profile_rule_has_a_recommended_option ... ok
test game::tests::group_plan_distributes_the_requested_cpus ... ok
test game::tests::low_bits_keeps_the_lowest_enabled_cpus ... ok
test game::tests::parses_ini_lines ... ok
test game::tests::parses_kv_lines ... ok
test game::tests::rewrites_values_in_place ... ok
test game::tests::parses_xml_lines ... ok
test game::tests::pins_a_real_child_process ... ok
test game::tests::processor_groups_cover_every_logical_cpu ... ok
test tests::action_records_fit_frontend_buffers ... ok
test tests::action_ids_are_unique ... ok
test tests::buffer_writes_are_terminated ... ok
test tests::long_text_is_truncated ... ok
test game::tests::loads_the_first_profile_without_panicking ... ok
test game::tests::switches_profiles_and_rebuilds_rows ... ok

test result: ok. 35 passed; 0 failed
```

## Actions

`nvrx_action_count` returns **85** (83 visible + 2 Overview-only): 79 visible script actions, 4 guide cards, and 2 Overview-only maintenance tools. The safe
`system_check` tweak was exercised through the real DLL, produced its output and ran as
`NT AUTHORITY\SYSTEM`; there is no Apply-all action.

## Interrupt page

The page was captured after a real scan on this machine:

- 8 present devices,
- 0 NVMe drives,
- 24 rows (three per device).

The page rendered the IRQ policy, MSI and priority rows with current values and editable option menus.
No registry/NVMe writes were performed during verification.

## Game page

The page loaded the Minecraft profile from the existing `%APPDATA%\.minecraft\options.txt` and rendered
the current values (12 chunk render distance, etc.) plus the CPU affinity/priority group (All logical /
Physical cores, CPU count, priority, Apply) and the Minecraft JVM thread button. Fortnite and the other
profiles remain selectable. No config, JVM or affinity writes were performed during verification.

## Category combo and UI

The category list is now stable: `ImVex::Combo` defers its dropdown to EndFrame, so the deferred lambda
owns a copy of the item strings and pointer array instead of pointing at page-local strings. This fixes
the empty/bugged category dropdown.

Five pages: Overview, Tweaks, Interrupt, Game, BIOS. The fixed 960x600 borderless window has no
`WS_THICKFRAME`, resize cursor or native caption. The Apply-all card/button has been removed.

Frames were captured from the D3D11 back buffer through `NVRX_SCREENSHOT`; pages were selected with
`NVRX_START_PAGE`. **No synthetic mouse or keyboard input was used** for the captures.

- **Colour:** greyscale (`maxChroma = 0`).
- **Tweaks:** 83 cards; no Apply-all; category filter; no output/log panel.
- **Interrupt:** scan status, device cards and option menus.
- **Game:** Minecraft profile, config path, status, rows, current values, CPU selection (logical/physical), priority/affinity button and Minecraft JVM-thread button. The process path still cannot change another game's internal worker-thread count and
- **Overview:** machine summary, Restart PC, Install Important Runtimes, Repair Your PC.

Screenshots:

- `docs/screenshot-overview.png`
- `docs/screenshot-tweaks.png`
- `docs/screenshot-interrupt.png`
- `docs/screenshot-game.png`

## BIOS Tweaker

- SCEWIN is bundled under `bin\Release\SCEWIN`; export/import uses `/o /s` and `/i /s` against that board's own NVRAM listing.
- Every parseable exported setup variable now appears, including unmatched entries and entries without option tables. Recommendations use built-in semantic rules, not a user-provided list; unmatched settings are left unchanged.
- Parser/rule tests cover bracketed SCEWIN options and `label=value;...`, vendor-name variants, priority of narrow rules, no-fallback recommendation safety, all-entry retention, and marker rewriting.
- This machine refuses the SCEWIN driver (`Unable to load driver`); a real BIOS export/import was **not** performed. The UI surfaces the error and does not claim changes were applied.
- No Windows security setting is changed to force the driver. SCEWIN firmware/driver restrictions are not bypassed.

## Not executed here

The destructive script tweaks and game/interrupt writes were not applied on this host. Interrupt scan
and Game config loading are read-only and were exercised by the UI captures.
























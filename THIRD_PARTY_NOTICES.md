# Third-party notices

The Nvrx PC Tweaking Utility V4 bundles or derives from the following components.

## Dear ImGui

- Copyright (c) 2014-2025 Omar Cornut
- License: MIT
- License text: `frontend/ThirdParty/imgui/LICENSE.txt`
- Used for: immediate-mode UI rendering and the Win32/DX11 backends.

## stb_image

- Copyright (c) 2017 Sean Barrett
- License: MIT / public domain (dual)
- Header: `frontend/ThirdParty/stb/stb_image.h`
- Used for: optional image loading in the host layer.

## Inter

- Copyright (c) 2016-2025 The Inter Project Authors (https://github.com/rsms/inter)
- License: SIL Open Font License 1.1
- Fonts: `frontend/Assets/Fonts/Inter-Medium.ttf`, `frontend/Assets/Fonts/Inter-SemiBold.ttf`
- Used for: menu text.

## Font Awesome Free (icon subset)

- Copyright (c) Fonticons, Inc.
- Icons license: CC BY 4.0; font license: SIL OFL 1.1; code license: MIT
- Font: `frontend/Assets/Fonts/Icons.ttf`
- License text: `frontend/Assets/Fonts/FontAwesome-LICENSE.txt`
- Used for: sidebar, button and status icons.

## qur / ImVex menu base

The menu framework and host layer are adapted from the `qur` project supplied with this workspace.
The original `qur` directory is not modified.

## Rust backend

The `Nvrx PC Tweaking Utility v4 Backend` uses only the Rust standard library and hand-written
`extern "system"` bindings to Windows APIs (advapi32, kernel32, shell32). It has no third-party
crates.

## Windows

Windows and the Windows API are trademarks of Microsoft Corporation. This project is not affiliated
with Microsoft, NVIDIA or any other vendor mentioned by a tweak.

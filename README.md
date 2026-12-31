# NowToThen Branding v0.2.0

**Release version:** v0.2.0 · **Platform:** Windows x64 · **License:** Proprietary (see [LICENSE.txt](LICENSE.txt))

NowToThen Branding is a Windows customization utility for managing selected Windows identity and branding values, Winver banner resources, wallpapers, Windows System Protection, Explorer preferences, desktop icons, and an embedded UEFI boot-logo workflow.

> **Important:** The Winver, Settings → About, and desktop screens shown by the application are custom previews, not live Windows dialogs. Changing Windows identity labels does not change the installed Windows kernel, operating-system binaries, or actual Windows release.

## Download

Get the compiled Windows package from the [v0.2.0 GitHub Release](https://github.com/sonicFanTech/NowToThen-Branding/releases/tag/v0.2.0), or use the [direct ZIP download](https://github.com/sonicFanTech/NowToThen-Branding/releases/download/v0.2.0/NTOTB_v0.2.0.zip).

Keep the complete extracted release folder together. The application uses the Qt runtime, plugins, helper DLLs, firmware payload, artwork, and documentation in their packaged locations.

See the [v0.2.0 release notes](RELEASE_NOTES-v0.2.0.md) for the full change summary.

## Source availability

NowToThen Branding is proprietary, closed-source software. The application is distributed as a compiled release package; source code, Visual Studio project files, and build instructions are not provided. This repository contains the product documentation, release information, screenshots, EULA, and third-party notices.

## Features

- **Windows identity and branding:** edit supported product/version labels, owner and organization values, OEM information, build identity fields, and historical presets.
- **In-app previews:** review the selected identity in custom Winver, Settings → About, and desktop mockups.
- **Winver banner resources:** inspect, back up, replace, and restore the supported Basebrd.dll bitmap resources with validation and recovery metadata.
- **Wallpaper management:** browse the included gallery, select custom images, apply wallpapers, match wallpapers to presets, and restore the saved original wallpaper.
- **Windows System Restore:** inspect restore points, create and request restore operations, manage drive protection and shadow storage, and keep local metadata receipts separate from Windows-managed restore-point data.
- **UEFI boot logo:** manage an embedded HackBGRT-based firmware application, image conversion, configuration, installation, updates, diagnostics, and removal.
- **Windows Extras:** manage current-user File Explorer preferences and desktop system icons, with original-value capture, rollback, and restore support.
- **Backup & Restore:** manage registry, system-branding, wallpaper, Windows Extras, and restore-receipt data with category-specific and full-restore operations.
- **Application settings:** Light and Dark themes, categorized settings navigation, restart preferences, and persistent operation progress.

## Safety and system requirements

The application requires administrator access for machine-wide changes. Back up important data and keep an independent recovery path before changing system files or firmware settings.

- **Winver banner replacement** changes the signed Windows system file `C:\Windows\Branding\Basebrd\basebrd.dll`. Windows servicing may replace a modified copy. NTOT creates and validates backups, but no software can guarantee recovery on every Windows installation.
- **UEFI boot-logo installation** requires x64 UEFI firmware and Secure Boot disabled for the included unsigned EFI payload. Installation is blocked when BitLocker/device-encryption protection is active or its state cannot be confirmed Off. Keep the recovery key available and use the dry-run checks before changing the boot path.
- **System Restore** depends on Windows System Protection, restore-point policy, available shadow storage, and Windows itself. NTOT's local receipts are metadata only; Windows stores the actual restore-point data.
- **Windows identity edits** affect selected display/identity values only. They do not convert one Windows version into another.

## Build from source

The repository contains the Visual Studio solution and build scripts. The standard package build uses **MSBuild**; it does not use CMake, qmake, or nmake.

### Requirements

- Qt 6.10.2 for MSVC x64 (the default path is `C:\Qt\6.10.2\msvc2022_64`; set `QTDIR` to override it).
- Visual Studio 2026 with the MSVC C++ x64 toolset and MSBuild.
- Git for Windows, LLVM Clang, and LLD for the embedded x64 UEFI application. The first build fetches the pinned source and GNU-EFI headers and therefore needs internet access.
- Microsoft Visual C++ x64 Redistributable on target systems.

### Build steps

1. Open a regular Command Prompt or an x64 Visual Studio Developer Command Prompt.
2. Set `QTDIR` if Qt is installed outside the default directory.
3. Run `Scripts\Build-Release-Package.cmd`.
4. The completed package is staged under `Build\NowToThen-Branding-v0.2.0`.

The root `NowToThen.Branding.exe` is the only user-facing executable. The Qt UI runs in-process from `bin\NowToThen.Branding.UI.dll`; native helper DLLs and Qt runtime files remain under `bin`.

## Third-party projects, tools, and licensing

NowToThen Branding is independent software. Third-party components retain their own copyrights, notices, and license terms; this project's EULA does not replace those terms.

| Component | Use in NowToThen Branding | Project and license information |
|---|---|---|
| **Qt 6.10.2** | Qt Core and Qt Widgets user interface; runtime libraries and plugins | [Qt licensing](https://doc.qt.io/qt-6.10/licensing.html) · [Qt open-source information](https://www.qt.io/development/open-source) |
| **HackBGRT v2.6.0** | Upstream firmware-side EFI application used by the boot-logo feature | [Upstream source](https://github.com/Metabolix/HackBGRT) · [MIT license](ThirdPartyNotices/HackBGRT-MIT-LICENSE.txt) |
| **GNU-EFI** | Pinned UEFI headers, definitions, and link/runtime support used when building HackBGRT | [Upstream source and license information](https://github.com/rhboot/gnu-efi) · [NTOT third-party notice index](THIRD-PARTY-NOTICES.md) |
| **LLVM Clang and LLD** | Build-time compiler and linker for the x64 EFI application; not included in the NTOT runtime | [LLVM project](https://llvm.org/) · [LLVM license](https://llvm.org/LICENSE.txt) |
| **Git / Git for Windows** | Build-time source retrieval for the pinned HackBGRT and GNU-EFI sources; not needed to run NTOT | [Git for Windows](https://gitforwindows.org/) · [Git license](https://github.com/git/git/blob/master/COPYING) |
| **Microsoft Visual Studio / MSVC / Windows SDK** | Build toolchain and Windows API headers/libraries | [Visual Studio license terms](https://visualstudio.microsoft.com/license-terms/) · [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) |
| **Microsoft Visual C++ Redistributable** | Microsoft runtime component required on target systems | [Supported Visual C++ Redistributable downloads](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) |
| **Microsoft Windows APIs** | Registry, Win32 file/security, WMI, System Restore, Shell, Explorer, and firmware/BCD operations | [System Restore WMI documentation](https://learn.microsoft.com/en-us/windows/win32/sr/configuring-system-restore) |

The GNU-EFI source contains file-specific copyright and licensing statements. Review the upstream source headers and `README.gnuefi` for the exact terms applicable to each file. Qt modules and plugins may have different licensing requirements depending on the distribution; include the specific notices required for the Qt package used to build and distribute the release.

Windows names, logos, screenshots, and wallpaper artwork belong to Microsoft or their respective rights holders. NowToThen Branding is not affiliated with or endorsed by Microsoft, The Qt Company, or the HackBGRT upstream author.

## Project documents

- [End User License Agreement](LICENSE.txt)
- [v0.2.0 release notes](RELEASE_NOTES-v0.2.0.md)
- [Third-party notices and license links](THIRD-PARTY-NOTICES.md)

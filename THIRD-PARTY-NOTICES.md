# Third-party notices and license links

NowToThen Branding v0.2.0 uses the third-party projects, tools, and Microsoft components listed below. These components retain their own copyrights and license terms. This notice is an index; it does not replace the applicable license texts or notices.

## Runtime and firmware components

### Qt 6.10.2

Qt Core and Qt Widgets provide the application's interface and supporting functions. The distributed Qt libraries and plugins remain subject to their applicable Qt license terms. Licensing may vary by module and distribution; review the terms and required notices for the exact Qt package used.

- [Qt licensing information](https://doc.qt.io/qt-6.10/licensing.html)
- [Qt open-source information](https://www.qt.io/development/open-source)

### HackBGRT v2.6.0

The embedded UEFI boot-logo feature uses the firmware-side HackBGRT application built from the pinned upstream source. The NTOT package does not use the normal upstream Windows installer or shim-signed package.

- [HackBGRT upstream repository](https://github.com/Metabolix/HackBGRT)
- [MIT license in this repository](ThirdPartyNotices/HackBGRT-MIT-LICENSE.txt)

### GNU-EFI

The HackBGRT firmware build uses the pinned `rhboot/gnu-efi` submodule for UEFI headers, definitions, and link/runtime support. Licensing is file-specific; review the source headers and upstream `README.gnuefi` for each component included in a build.

- [GNU-EFI upstream repository](https://github.com/rhboot/gnu-efi)

The source package also includes an attribution notice identifying the pinned GNU-EFI revision.

## Build-time tools

### LLVM Clang and LLD

Clang and LLD compile and link the x64 UEFI application. They are build-time tools and are not included in the NTOT runtime package.

- [LLVM project](https://llvm.org/)
- [LLVM license](https://llvm.org/LICENSE.txt)

### Git for Windows

Git is used by the package build to retrieve the pinned HackBGRT and GNU-EFI sources on the first build. It is not required to run the packaged application.

- [Git for Windows](https://gitforwindows.org/)
- [Git license](https://github.com/git/git/blob/master/COPYING)

### Microsoft Visual Studio, MSVC, and Windows SDK

The Visual Studio solution is built with MSBuild and the MSVC x64 C++ toolset. The Windows SDK provides headers and import libraries for Windows APIs used by the application.

- [Visual Studio license terms](https://visualstudio.microsoft.com/license-terms/)
- [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/)

### Microsoft Visual C++ Redistributable

The target computer must have the compatible Microsoft Visual C++ x64 runtime installed. It is not authored by this project.

- [Supported Visual C++ Redistributable downloads](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)

## Microsoft Windows technologies and artwork

The application uses Microsoft Windows APIs including Registry, Win32 file and security APIs, WMI, System Restore, Windows Shell/Explorer, and firmware/BCD interfaces. These are platform APIs, not separately bundled third-party libraries.

- [System Restore WMI documentation](https://learn.microsoft.com/en-us/windows/win32/sr/configuring-system-restore)

Windows names, logos, screenshots, and wallpaper artwork belong to Microsoft or their respective rights holders. NowToThen Branding is independent and is not affiliated with or endorsed by Microsoft, The Qt Company, or the HackBGRT upstream author.

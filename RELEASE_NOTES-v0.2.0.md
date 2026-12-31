# NowToThen Branding v0.2.0 — Release Notes

NowToThen Branding v0.2.0 is a major consolidated update to the Windows branding and customization utility.

## What's included

### Windows identity and Winver branding
- Expanded Windows identity editing and historical presets.
- Preset application now applies the matching wallpaper as part of the same workflow.
- Improved numeric validation and registry snapshot handling.
- Back up, inspect, replace, and restore supported Basebrd.dll bitmap resources with staged-image validation, SHA-256 checks, and saved security metadata.

### Wallpaper management
- Apply gallery and custom wallpapers through Windows.
- Save the original wallpaper information and image before replacement where possible.
- Automatically match wallpaper selection to the applied Windows identity preset.
- Restore saved original wallpaper data and manage saved images through Backup & Restore.

### Windows System Restore
- Create, inspect, and request Windows restore-point operations using Windows System Restore interfaces.
- Manage System Protection per eligible drive and configure shadow-storage size.
- Optionally allow NTOT to enable System Protection on the Windows system drive when Windows reports that restore-point creation is blocked because the service is disabled.
- When the automatic-enable preference is off, NTOT leaves System Protection unchanged and can open the native Windows configuration dialog.
- Keep NTOT's local restore receipts clearly separate from Windows-managed restore-point data.

### Embedded UEFI boot logo
- Integrate the HackBGRT v2.6.0 firmware-side application from pinned upstream source.
- Convert supported source images to the required 24-bit BMP3 splash format and manage firmware configuration.
- Validate, install, update, disable, and uninstall NTOT's dedicated EFI payload and firmware entry.
- Provide separate firmware and NTOT operation diagnostics.

### Windows Extras
- Toggle File Explorer file extensions, hidden files and folders, protected operating-system files, and full-path title bars.
- Show or hide This PC, the current user's files, Network, and Recycle Bin desktop icons.
- Capture original registry values, roll back a partially failed apply operation, and restore the saved original preferences.

### Backup, interface, and documentation
- Categorized Backup & Restore support for registry, system branding, wallpaper, Windows Extras, and restore receipts.
- Full Restore includes the saved Windows Extras baseline where available.
- Delete All NTOT Saves removes the corresponding local backup data without changing current Explorer or desktop preferences and without deleting Windows-managed restore points.
- Scrollable navigation, categorized settings, persistent Light/Dark themes, and a persistent operation progress/status area.
- About page with Overview, Features, Tech, and Licenses tabs, including the genuine Qt About Qt dialog.
- Focused native helper DLLs for registry operations, Winver resources, and HackBGRT management.

## Important requirements and safety notes

- Windows x64 and administrator access are required for system-level operations.
- The in-app Winver, Settings → About, and desktop views are custom previews. They do not represent live Windows dialogs.
- Winver banner replacement modifies the signed Windows file `C:\Windows\Branding\Basebrd\basebrd.dll`. Keep independent backups; Windows servicing can restore the stock file.
- The embedded boot-logo payload is unsigned and requires x64 UEFI with Secure Boot disabled. NTOT blocks installation when BitLocker/device-encryption protection is active or cannot be confirmed Off. Keep the recovery key available and use the validation/dry-run workflow before changing the firmware boot path.
- System Restore behavior is controlled by Windows configuration, policy, and available shadow storage. Local NTOT receipts are not copies of Windows restore-point data.
- Changing Windows identity labels does not change the Windows kernel, system binaries, or the actual installed operating-system release.

## Installation

Extract the complete release package and keep its directory structure intact. Run `NowToThen.Branding.exe` from the package root and accept the administrator prompt when required. Install the Microsoft Visual C++ x64 Redistributable if it is not already present.

See the repository README for build prerequisites, third-party credits, and license links.

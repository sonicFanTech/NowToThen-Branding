# NowToThen Branding

**Release:** v0.1.0  
**Platform:** Windows  
**License:** Proprietary; see [EULA](LICENSE.txt).

NowToThen Branding edits Windows branding labels and version identity values, with custom in-app previews for Winver, Settings > About, and desktop version information. The previews are drawn by the program; they are not live Windows dialogs.

It is intended for experimentation with Windows branding and prerelease identities, including Longhorn. Changing these labels does **not** turn the installed operating system into another Windows release, change its kernel, or make software compatible with that release.

## Use

1. Download the complete v0.1.0 release package and keep the executable, Qt runtime DLLs, and plugin folders together.
2. Start NowToThen Branding and accept the Windows administrator prompt.
3. Choose a preset or edit the Text branding and Windows identity values.
4. Review the custom Winver, Settings > About, and desktop previews.
5. Create or confirm a backup, then apply the changes. Use the Settings tab to choose whether Windows or Explorer should restart automatically, prompt you, or not restart.
6. Use Backup & restore to review or restore saved registry snapshots. Use Winver resources to back up, replace, or restore the banner.

The program keeps its settings in `NTOT_SETTTINGS.ini` beside the executable. Backups are stored beside it in `Backup and Restore`; run it from a folder where it can write those files.

### System changes

The program requires administrator access. Registry identity edits can affect what Windows and some applications display, but they do not change the installed OS binaries or kernel version.

Winver banner replacement edits `C:\Windows\Branding\Basebrd\basebrd.dll`, a signed Windows system DLL. Before staging a replacement or restore, the program saves an untouched DLL copy, the banner BMP resources, and the file's original security information. It validates the staged bitmap data and provides restore operations. Windows servicing may replace a modified DLL with the stock version, and a failed security restoration may require administrator recovery. Keep the backups and maintain a separate recovery plan before changing system files.

System Restore points depend on Windows System Protection and Windows restore-point policies. If Windows refuses a requested restore point, the program reports the failure and asks whether to continue with a local registry backup; you can cancel instead.

## v0.1.0 Features

- **Text branding:** edit the product/version labels, registered owner and organization, and OEM support information.
- **Windows identity:** edit version, build, update revision, release/build lab, edition, and installation type values.
- **Presets:** identities spanning Windows NT 4.0, Windows 2000/XP/Server 2003, Longhorn prereleases, Vista, Windows 7/8/8.1, and Windows 10/11 releases and previews.
- **Custom UI previews:** in-app Winver, Settings > About, and desktop versioning mockups. Windows 10 styling is the default; Windows 11 preview styling is selectable.
- **Desktop version information:** enable or disable the existing Windows desktop version watermark.
- **Winver banner tools:** inspect Windows branding resources and replace or restore the confirmed Basebrd.dll bitmap resources (#123, #1123, and #2123). The program saves the original DLL and exported BMPs before a change.
- **Backups and settings:** create registry snapshots, request a restore point before changes, configure sign-in startup, and choose restart behavior for Windows and Explorer.
- **Embedded artwork:** preview logos and wallpaper artwork are compiled into the application. Windows 95–98 uses a solid-color preview.
- **About page:** view the release version, included features, and Winver banner file information.

## Planned Upcoming Features

These controls appear disabled in v0.1.0 and do not change Windows:

| Feature | v0.1.0 status |
| --- | --- |
| **Boot Logo** | Disabled. A future implementation is planned around HackBGRT; HackBGRT files are not included in this release. |
| **Wallpaper assignment** | The embedded wallpaper gallery works, but setting a wallpaper is disabled. |
| **Automatic wallpaper selection** | Disabled and off by default; planned to match the wallpaper to the selected Windows identity. |
| **Desktop watermark customization** | Custom watermark text and position are disabled. The basic enable/disable switch is available under Windows identity. |
| **More Windows extras** | The Extras page is a coming-soon UI for additional options; its controls are disabled. |

## Screenshots

These are screenshots of NowToThen Branding itself. The Windows surfaces inside the Previews tab are custom program drawings, not screenshots of live Windows dialogs.

<img src="Screenshots/01-overview.jpg" alt="NowToThen Branding overview" width="900">

<table>
  <tr>
    <td><strong>About page</strong><br><img src="Screenshots/07-about.jpg" alt="About NowToThen Branding showing version 0.1.0" width="560"></td>
    <td><strong>Winver preview</strong><br><img src="Screenshots/02-winver-preview.jpg" alt="Custom Winver preview in the app" width="560"></td>
  </tr>
  <tr>
    <td><strong>Settings About preview</strong><br><img src="Screenshots/04-settings-about.jpg" alt="Custom Windows Settings About preview in the app" width="560"></td>
    <td><strong>Desktop versioning preview</strong><br><img src="Screenshots/05-desktop-versioning.jpg" alt="Custom desktop versioning preview in the app" width="560"></td>
  </tr>
  <tr>
    <td><strong>Embedded wallpaper gallery</strong><br><img src="Screenshots/03-wallpapers.jpg" alt="Embedded Windows wallpaper gallery with disabled assignment buttons" width="560"></td>
    <td><strong>Planned Extras UI</strong><br><img src="Screenshots/06-extras-coming-soon.jpg" alt="Disabled coming-soon Windows Extras controls" width="560"></td>
  </tr>
</table>

## Credits

- **NowToThen Branding** is an independent project built with C++ and Qt Widgets.
- **Qt** is provided by The Qt Company and other Qt contributors. Qt libraries and plugins distributed with the application have license terms separate from this EULA. Review the [Qt licensing information](https://doc.qt.io/qt-6/licensing.html) and include the notices and materials required for the specific Qt distribution used.
- Windows names, logos, screenshots, and wallpaper artwork belong to Microsoft or their respective rights holders and are used as identification and preview material. NowToThen Branding is not affiliated with or endorsed by Microsoft.

## EULA

see EULA in [LICENSE.txt](LICENSE.txt).

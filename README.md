<p align="center">
  <img src="Prism-128.png" alt="IDM Prism logo" width="128" height="128">
</p>

<h1 align="center">IDM Prism</h1>

<p align="center"><strong>Expanded dark mode and interface enhancements for Internet Download Manager.</strong></p>

<p align="center">Preview 0.18.34 · Windhawk · Windows</p>

Prism extends IDM's native dark mode with a consistent dark palette, refined icons and redesigned browser download panels. It preserves native IDM functionality and does not modify its binaries or download engine.

## Features

| Feature | Description |
| --- | --- |
| Expanded Dark Mode | Dark download list, category sidebar, menus, headers and supported scrollbars. |
| Prism Icons | Redesigned category, queue and dialog icons, with optional title-bar icons. |
| Dialog Styling | Extended styling for supported confirmation prompts, Scheduler, Site Grabber and other helper windows. |
| Floating UI | Redesigned browser download panels, tooltips and video quality menus (experimental). |
| Prism Bridge | Optional Debrid integration with Real-Debrid and experimental AllDebrid and Premiumize adapters. |

## Screenshots

### Main interface

![IDM Prism with the optional Prism Toolbar](screenshots/main-interface.webp)

### Expanded dark mode

| Download dialog | Floating download panel |
| :---: | :---: |
| ![Download dialog](screenshots/download-dialog.webp) | ![Floating download panel](screenshots/floating-ui.webp) |
| **Scheduler** | **Site Grabber** |
| ![Scheduler](screenshots/scheduler.webp) | ![Site Grabber](screenshots/site-grabber.webp) |

## Installation

1. Install [Windhawk](https://windhawk.net/) and Internet Download Manager.
2. Download the IDM Prism `.wh.cpp` mod source from this GitHub repository.
3. In Windhawk, create a new local mod, open the downloaded source in a text editor and replace the default mod code with its contents.
4. Compile the mod and enable it in Windhawk.
5. Enable IDM's native dark mode for the best appearance. Configure Prism's optional features in the mod settings and restart IDM if necessary.

### Optional companion — Prism Toolbar

Complete the look with the separately distributed [IDM Prism Toolbar](https://github.com/Firely0/IDM-Prism-Toolbar), which uses IDM's native toolbar customization system. Both projects can be used independently.

[Toolbar downloads](https://github.com/Firely0/IDM-Prism-Toolbar/releases/latest) · [Toolbar installation guide](https://github.com/Firely0/IDM-Prism-Toolbar)

![Prism Toolbar](prism-toolbar-windhawk.png)

## Prism Bridge

![Prism Bridge](screenshots/prism-bridge.webp)

Optional integration for supported link conversion and IDM queue submission. Disabled by default; automatic conversion is opt-in.

- Real-Debrid — default provider
- AllDebrid — experimental
- Premiumize — experimental

Credentials are stored in Windows Credential Manager. Submitted links and credentials are sent over HTTPS to the selected provider. The preview does not implement telemetry or periodic network polling. Conversion support depends on the provider and host.

## Compatibility

> [!WARNING]
> **Known conflict — Win32 Modernizer (Windhawk):** It can override the Floating UI video-quality menu background, making text difficult to read. Disable Win32 Modernizer if this occurs. Excluding `IDMan.exe` and `IEMonitor.exe` did not resolve the conflict in testing. Compatibility is not currently guaranteed.

Developed for IDM 6.43 on Windows. Other versions, languages, architectures and display scaling configurations require further testing. Some styling features are experimental.

- If surfaces remain light, enable IDM's native dark mode.
- If conflicts occur, temporarily disable other IDM styling mods or exclude IDM from them.
- If IDM closes unexpectedly, disable Prism and restart IDM.
- To revert the theme, disable Prism and restart IDM. Restart Explorer if browser panel styling remains.

## Reporting issues

Use [GitHub Issues](https://github.com/Firely0/IDM-Prism/issues) and include your IDM version, Windows build, Windhawk version, display scaling, enabled mods and reproduction steps. Diagnostic logs can be enabled in the mod's Advanced & Diagnostics settings.

Do not share private download URLs, account details, API keys or unredacted logs.

## Credits and licensing

Maintained by [Firely0](https://github.com/Firely0). The IDM Prism mod source code is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).

Original Prism artwork, including the logo and original icons, is licensed separately under [CC BY 4.0](LICENSE-ASSETS), matching the separately distributed Prism Toolbar.

Third-party software, artwork and trademarks are not relicensed by this project and remain subject to their respective terms.

## Disclaimer

Independent community project; not affiliated with or endorsed by Internet Download Manager or its publisher. IDM must be installed and licensed separately. This preview is not guaranteed compatible with every configuration.

<p align="center">
  <img src="https://raw.githubusercontent.com/Firely0/IDM-Prism-Toolbar/main/Prism-128.png" alt="IDM Prism logo" width="128" height="128">
</p>

<h1 align="center">IDM Prism</h1>

<p align="center"><strong>Expanded dark mode and interface enhancements for Internet Download Manager.</strong></p>

<p align="center">Preview 0.18.26 · Windhawk · Windows</p>

Prism extends IDM's native dark mode with a consistent dark palette, refined icons and redesigned browser download panels. It preserves native IDM functionality and does not modify its binaries or download engine.

## Features

| Feature | Description |
| --- | --- |
| Expanded Dark Mode | Dark download list, category sidebar, menus, headers and supported scrollbars. |
| Prism Icons | Redesigned category, queue and dialog icons, with optional title-bar icons. |
| Dialog Styling | Extended styling for supported confirmation prompts, Scheduler, Site Grabber and other helper windows. |
| Floating UI | Redesigned browser download panels, tooltips and video quality menus (experimental). |
| Prism Bridge | Optional Debrid integration with Real-Debrid and experimental AllDebrid and Premiumize adapters. |

## Preview

![IDM Prism with optional Prism Toolbar](https://raw.githubusercontent.com/Firely0/IDM-Prism-Toolbar/main/prism-toolbar-windhawk.png)

## Installation

1. Install [Windhawk](https://windhawk.net/) and Internet Download Manager.
2. Once Prism is available in Windhawk, search for **IDM Prism** and install the mod. For preview source builds, use Windhawk's local mod editor and compile the supplied `.wh.cpp` file.
3. Enable IDM's native dark mode for the best appearance.
4. Configure Prism's appearance, icons, dialogs and optional features in Windhawk settings. Restart IDM if necessary.

This repository is currently in preparation; a downloadable build and Windhawk listing are not yet provided here.

### Optional companion — Prism Toolbar

Complete the look with the separately distributed [IDM Prism Toolbar](https://github.com/Firely0/IDM-Prism-Toolbar), which uses IDM's native toolbar customization system. Both projects can be used independently.

[Toolbar downloads](https://github.com/Firely0/IDM-Prism-Toolbar/releases/latest) · [Toolbar installation guide](https://github.com/Firely0/IDM-Prism-Toolbar)

## Prism Bridge

Optional integration for supported link conversion and IDM queue submission. Disabled by default; automatic conversion is opt-in.

- Real-Debrid — default provider
- AllDebrid — experimental
- Premiumize — experimental

Credentials are stored in Windows Credential Manager. Submitted links and credentials are sent over HTTPS to the selected provider. The preview does not implement telemetry or periodic network polling. Conversion support depends on the provider and host.

## Compatibility

Developed for IDM 6.43 on Windows. Other versions, languages, architectures and display scaling configurations require further testing. Some styling features are experimental.

- If surfaces remain light, enable IDM's native dark mode.
- If conflicts occur, temporarily disable other IDM styling mods or exclude IDM from them.
- If IDM closes unexpectedly, disable Prism and restart IDM.
- To revert the theme, disable Prism and restart IDM. Restart Explorer if browser panel styling remains.

## Reporting issues

Use [GitHub Issues](https://github.com/Firely0/IDM-Prism/issues) and include your IDM version, Windows build, Windhawk version, display scaling, enabled mods and reproduction steps. Diagnostic logs can be enabled in the mod's Advanced & Diagnostics settings.

Do not share private download URLs, account details, API keys or unredacted logs.

## Credits and licensing

Maintained by [Firely0](https://github.com/Firely0). The separately distributed Prism Toolbar artwork is licensed under CC BY 4.0; the main mod's source license has not yet been selected.

## Disclaimer

Independent community project; not affiliated with or endorsed by Internet Download Manager or its publisher. IDM must be installed and licensed separately. This preview is not guaranteed compatible with every configuration.

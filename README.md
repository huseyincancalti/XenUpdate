<div align="center">

<img src="img/logo.png" alt="XenUpdate logo" width="110" />

# XenUpdate

**A single interface for Windows updates.**

[![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?logo=windows&logoColor=white)](#download)
[![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4)](https://dotnet.microsoft.com/)
[![WPF](https://img.shields.io/badge/UI-WPF-0078D4)](https://learn.microsoft.com/dotnet/desktop/wpf/)

</div>

XenUpdate brings app, Windows, driver, and Python package updates into one interface. For updates that require manual steps, such as GPU drivers or BIOS firmware, it detects hardware and provides a guided process.

<div align="center">

**[Download](#download)** · **[Quick start](#quick-start)** · **[Features](#features)** · **[Screenshots](#screenshots)** · **[Limitations and privacy](#limitations-and-privacy)** · **[Architecture and build](#architecture-and-build)** · **[License](#license)**

<br>

<img src="docs/screenshots/xen-overview.png" alt="XenUpdate overview dashboard" />

</div>

## Download

Get the latest release from the [Releases page](../../releases/latest).

XenUpdate is built and tested on Windows 11; it has not been tested on Windows 10.

XenUpdate is distributed as a self-contained .NET 8 zip. The runtime is included; unzip the archive to run it.

## Quick start

1. Download and unzip the latest release.
2. Run `XenUpdate.exe`.
3. Accept the Windows prompt: XenUpdate asks for administrator rights every time it starts.

## Features

| Feature | Details |
|---|---|
| **App updates** | Scans via `winget`, shows live download sizes, and updates selected apps. |
| **Windows Updates** | Lists pending OS updates via the Windows Update API and installs selected updates. |
| **Driver updates** | Scans Windows Update for pending driver packages. |
| **Python package updates** | Scans installed `pip` packages and updates selected packages. |
| **Update Queue** | Shows updates from all sources in one live-progress list. Drag to reorder installations across sources; open the queue from its floating button. |
| **Guided Advisor** | Detects the GPU and CPU, checks for a newer NVIDIA driver, and guides manual GPU-driver and Visual Studio updates. A separate Problem fixes shelf covers issues that may follow an update, such as a driver clean reinstall. |
| **Scan All / Select All / Update All** | Scan every source, select all results, and install them in the queue's order. |
| **System Restore** | Creates a restore point automatically before driver or system installs. |
| **Offline awareness** | Dims the UI and shows a title-bar badge when the network is down. |
| **Blacklist / Whitelist** | Hide packages or pre-approve them for automatic updates when online. |
| **Tray mode** | Minimize to the system tray; background checks run silently. |
| **Drop-in languages** | Add a locale by placing a translated `xx.json` file in `Assets/Locales`; no rebuild is needed. An automated test checks English/Turkish string and guide-catalog parity. |
| **Custom theming** | Use the built-in color picker to choose Primary, Secondary, and Background colors; save colors or themes and optionally set a blurred background photo with an adjustable cursor spotlight. |
| **Light / Dark theme** | Syncs to the selected background color or can be toggled in Settings. |
| **Self-updating** | Checks XenUpdate's GitHub releases and notifies you when a new version is available. |

## Screenshots

<img src="docs/screenshots/xen-programs.png" alt="Available program updates" />
Review application versions and pending updates.

<img src="docs/screenshots/xen-queue.png" alt="Update queue progress" />
Track updates from multiple sources in one queue.

<details>
<summary>More screenshots</summary>

<img src="docs/screenshots/xen-drivers.png" alt="Available driver updates" />
Review detected driver updates.

<img src="docs/screenshots/xen-hardwarehub.png" alt="Hardware information" />
View detected system hardware.

<img src="docs/screenshots/xen-pippackages.png" alt="Python package updates" />
Review installed Python packages with available updates.

<img src="docs/screenshots/xen-settings.png" alt="XenUpdate settings" />
Configure XenUpdate preferences.

<img src="docs/screenshots/xen-windowsupdates.png" alt="Windows updates" />
Review pending Windows updates.

</details>

## Limitations and privacy

XenUpdate always runs as administrator: driver installs, Windows Updates, and System Restore points need it.

Windows SmartScreen may show a "Windows protected your PC" warning the first time you launch XenUpdate. Choose **More info → Run anyway** to proceed. The source code is available in this repository.

XenUpdate checks GitHub releases for its own updates. See the source code for the implementation details of this request.

## Architecture and build

XenUpdate is a WPF/.NET 8 app using a layered MVVM architecture.

**Tech stack**

- C# / .NET 8 · WPF
- [CommunityToolkit.Mvvm](https://github.com/CommunityToolkit/dotnet) — MVVM, commands, and messaging
- [MaterialDesignInXamlToolkit](https://github.com/MaterialDesignInXAML/MaterialDesignInXamlToolkit) — UI components
- [H.NotifyIcon.Wpf](https://github.com/HavenDV/H.NotifyIcon) — system tray
- [gong-wpf-dragdrop](https://github.com/punker76/gong-wpf-dragdrop) — Update Queue drag-and-drop reordering
- WUApiLib (COM) — Windows Update API
- `winget` / `pip` CLIs — third-party app and Python package updates

**Project layout**

```text
XenUpdate.sln
├── XenUpdate.App             # WPF shell, views, view-models, themes, tray, localization
├── XenUpdate.Core            # Interfaces, models, enums (no dependencies)
├── XenUpdate.Infrastructure  # winget, WUA, drivers, NVIDIA, system restore, storage
└── XenUpdate.Tests           # Unit tests (~85)
```

**Requirements:** Windows 11 · Visual Studio 2022 · .NET 8 SDK · `winget` installed

```bash
git clone https://github.com/huseyincancalti/XenUpdate.git
cd XenUpdate
# Open XenUpdate.sln in Visual Studio 2022, set XenUpdate.App as startup project, run as Admin
```

Or build from the command line:

```bash
dotnet build XenUpdate.sln -c Release
```

Self-contained portable publish, matching the release zip:

```bash
dotnet publish XenUpdate.App/XenUpdate.App.csproj -c Release -r win-x64 --self-contained true
```

## License

MIT — see [LICENSE](LICENSE).

<div align="center">

**Developed by Hüseyin Can Çaltı**

[karakedidub.com](https://karakedidub.com) · [karakedidub@gmail.com](mailto:karakedidub@gmail.com) · [@huseyincancalti](https://github.com/huseyincancalti)

</div>

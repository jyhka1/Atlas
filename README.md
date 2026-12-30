<div align="center">
  <img src="docs/screenshots/logo.png" width="112" alt="Atlas logo">
  <h1>Atlas</h1>
  <p><strong>Every program on your PC in one searchable window — including the portable apps the Start menu never shows.</strong></p>
  <p>A lightweight Windows software launcher &amp; inventory · single exe · no install · no network</p>
  <p>
    <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-2f6fed">
    <img alt="Python" src="https://img.shields.io/badge/Python-3.13-3776ab?logo=python&logoColor=white">
    <img alt="Qt" src="https://img.shields.io/badge/Qt-PySide6%20Essentials-41cd52?logo=qt&logoColor=white">
    <img alt="License" src="https://img.shields.io/badge/license-MIT-2ea44f">
  </p>
  <p><a href="README_ZH.md">中文</a> · <strong>English</strong></p>
</div>

![Atlas main window](docs/screenshots/english.png)

> **Download:** grab `Atlas.exe` from the [Releases](../../releases) page. This repository only hosts the documentation and release builds — source code is not published here.

## What is it

The Windows Start menu only knows about programs that registered a shortcut. The **portable / green executables** sitting in your Downloads folder, on a USB drive or inside some toolbox directory can only be found by digging through Explorer.

**Atlas** scans those executables together with the programs in the Start menu and puts everything into one list you can search and launch:

- Start menu (Win32 shortcuts + Store / UWP apps)
- Installed programs from the registry
- **Portable executables on disk** (including single-file portable apps)
- **Installers**, collected in a separate category (hidden from the app list by default, one click to reveal)

On the test machine: **187 apps + 75 installers, full scan in ~1.5 seconds**. On startup the cached index appears instantly and is refreshed in the background.

## Features

### Scanning

- **Four sources, one scan**: the Start menu (Store apps included), registry `Uninstall` entries, portable executables on disk, and installer classification.
- **Only real, usable portable apps**: PE header check keeps GUI-subsystem executables only, version resources filter out noise, `Windows / AppData / ProgramData / Steam / WindowsApps` and similar directories are skipped, and uninstallers, updaters and runtime components never reach the list.
- **Smart de-duplication & grouping**: portable entries are matched against Start menu items by name similarity (`QQ Music` and `QQ Music Player Control` merge, while `Dark Souls III` and the trainer next to it stay separate); suite folders and components inside installed-app directories are folded into the main program.
- **Installer detection**: NSIS / Inno Setup / InstallShield / Setup Factory / Advanced Installer signatures, filename and version-info rules, RAR SFX archives, oversized files and more. Installers go to their own category instead of polluting the app list.
- **Fast**: 187 apps + 75 installers in ~1.5 s; the index is cached locally, so the next launch shows cached results immediately and updates in the background.

### Search & launch

- **Live search** by app name, path or publisher — results update as you type.
- **Keyboard first**: `Ctrl+F` focuses the search box, `Enter` launches the first result, `F5` rescans, `Esc` clears.
- **Category chips**: All / Start menu / Installed / Portable / Store apps / Installers (shown when "Show hidden" is on).
- **A–Z grouping**: just like the Start menu (Chinese names are grouped by pinyin initial, `#` comes first), sorted within each group; arrow keys, Page Up/Down, Home/End skip the section headers.
- **Launching**: double-click or `Enter`; the context menu offers **Run as administrator**, **Open file location**, **Copy path** and **Hide / Unhide**.
- **Hidden items & installers**: a single "Show hidden (N)" toggle covers both installers and hidden apps; hidden entries are dimmed with a "Hidden" pill and can be restored anytime.
- **App icons**: taken from Shell / exe resources; Store apps are resolved through the shell icon API.

### Appearance

- **Frameless custom-painted window**: rounded corners, border and title-bar buttons are all drawn by the app, while native window behavior is preserved (see below).
- **Default dark background** or a **custom background image** (copied into the app data folder, so the original file can be moved or deleted); background opacity from 20% to 100%, and the **search box follows the same opacity**.
- **Theme colors**: line color and text color can be customized independently, with a one-click reset.
- **UI scale** 80%–140%, **English / 中文** toggle (English first and selected by default), and every setting is remembered.

### Native window behavior

Even though the window is custom-painted and frameless, it carries the standard window style bits, so it behaves like any other Windows app:

- Native **minimize / maximize / restore animations** (DWM)
- **Clicking the taskbar button** minimizes and restores the window
- **Aero Snap**, `Win+↑ / ↓`, and the system menu on right-clicking the taskbar button
- Resize from **all four edges and corners**, drag from the title bar, double-click to maximize / restore
- When maximized, content aligns exactly with the work area — nothing is clipped

## Screenshots

| Portable apps (Chinese UI) | Search (Chinese UI) |
| --- | --- |
| ![Portable apps](docs/screenshots/portable.png) | ![Search](docs/screenshots/search.png) |

| Show hidden / Installers (Chinese UI) | Settings (Chinese UI) |
| --- | --- |
| ![Show hidden](docs/screenshots/hidden.png) | ![Settings](docs/screenshots/settings.png) |

| Custom background image (English UI) | Chinese UI |
| --- | --- |
| ![Custom background](docs/screenshots/bg-image.jpg) | ![Chinese UI](docs/screenshots/main.png) |

## Download & run

1. Open the [Releases](../../releases) page and download `Atlas.exe` (~36 MB, single file, no installation).
2. Double-click it. The first launch scans your machine (1–2 seconds); later launches read the cache instantly.
3. Requirements: **Windows 10 / 11, 64-bit**. No administrator rights needed (elevation is only used when you pick "Run as administrator" for an app).

The app is portable-friendly and self-contained: no installer, no runtime to install, no network access, no telemetry.

## Usage

| Action | Description |
| --- | --- |
| `Ctrl+F` | Focus the search box and select all |
| Type a query + `Enter` | Launch the first matching result |
| `F5` | Rescan |
| `Esc` | Clear the search / selection |
| Double-click / `Enter` | Launch the selected item |
| Right-click | Open · Run as administrator · Open file location · Copy path · Hide |
| "Settings" (top right) | Language, background (dark / custom image + opacity), theme colors, UI scale |

**Where data is stored**

| What | Where |
| --- | --- |
| Scan cache, hidden list, background image | `%LOCALAPPDATA%\Atlas\` (`index.json` / `hidden.json` / `background.*`) |
| UI settings | Registry `HKCU\Software\Atlas\Atlas` |

## FAQ

**An app I know is installed doesn't show up.**
Portable detection is heuristic: executables inside `Windows`, `AppData`, `ProgramData`, `Steam`, `WindowsApps` and similar system/runtime folders are skipped, and files that look like installers, updaters, uninstallers or runtime components are filtered out. Press `F5` to rescan; if it's still missing, it most likely falls into one of those cases.

**Why is something listed under "Installers" instead of apps?**
Files whose name or version info contains setup / installer, that carry NSIS / Inno Setup / InstallShield signatures, or sit in Downloads as RAR SFX archives are grouped under "Installers" so the main list stays clean. Turn on "Show hidden" to see them.

**Does Atlas need administrator rights?**
No. It only elevates when you explicitly choose "Run as administrator" for an app.

**How do I remove every trace of Atlas?**
It is a single portable exe — just delete it. Its data lives in `%LOCALAPPDATA%\Atlas\` and the registry key `HKCU\Software\Atlas\Atlas`; delete both to reset everything.

**Does it access the network?**
No. There are no network calls, no telemetry and no auto-update.

## How it works

```
Start menu ───────────────┐
Registry Uninstall keys ──┼─→ dedupe / merge ─→ list (Start menu / Installed / Portable / Store)
Portable exe disk scan ───┘                     installers ─→ separate "Installers" category
```

- The portable scan keeps GUI-subsystem programs only and uses each file's version resources (product name, description, original filename) to derive names and decide whether a file is an installer.
- Icons come from the Shell / executable resources; Store apps are resolved through the shell icon API.
- Launching: executables go through the Windows shell (`runas` for admin); Store apps through `shell:AppsFolder`.
- The window is a frameless, custom-painted Qt window that keeps the standard Windows frame style bits, so it gets native animations, taskbar minimize and Aero Snap while looking exactly as designed.

## Known limitations

- Windows 10 / 11 (64-bit) only.
- Portable app detection is heuristic — a few apps may be missed or misclassified.
- Store apps are launched via `shell:AppsFolder`; "Run as administrator" applies to executable entries only.
- Fully local tool: no network access, no telemetry, nothing uploaded.

## License

[MIT](LICENSE) © Atlas contributors

# Splashdown

A desktop download manager for macOS, Windows and Linux. It recovers from failed downloads and explains in plain words what went wrong. It has no accounts, telemetry or ads.

This repository holds the installers. Get the newest one from [Releases](https://github.com/jedgarf/splashdown-releases/releases/latest).

## Which file

| System                     | File                      | New versions                 |
| -------------------------- | ------------------------- | ---------------------------- |
| macOS, Apple silicon       | ends in `-arm64.dmg`      | The app tells you about them |
| macOS, Intel               | ends in `-x64.dmg`        | The app tells you about them |
| Windows, 64-bit            | `Splashdown-Setup` `.exe` | Install themselves           |
| Debian, Ubuntu and similar | ends in `.deb`            | The app tells you about them |
| Other Linux distributions  | ends in `.AppImage`       | Install themselves           |

The app uses the other files for its updates. On Ubuntu 24.04 and later, prefer the `.deb`. The AppImage can start there without Chromium's sandbox.

## The warning at the first start

The packages are not signed with a paid certificate, so your system warns you once.

- **macOS:** open System Settings, then Privacy & Security, and choose Open Anyway.
- **Windows:** choose More info, then Run anyway.

GitHub shows a SHA-256 checksum beside every file, which you can compare with your download.

## Privacy

Splashdown asks GitHub once a day for a new version. You can switch that off in the settings. Every other connection belongs to one of your downloads.

## Removing it

On Windows and with the `.deb`, uninstalling also disconnects your browsers. On macOS and with the AppImage, switch off "Browser extension" in the settings before you delete the app.

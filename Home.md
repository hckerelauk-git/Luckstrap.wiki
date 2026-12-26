# Luckstrap

A Roblox launcher based on [Bloxstrap](https://github.com/bloxstraplabs/bloxstrap).

Multiple accounts, favourites, region picking, FastFlags, mods, Discord status.

Demo video: [Bilibili (46s)](https://www.bilibili.com/video/BV1aqS7zyEwD/)

Website: [luckstrap.elauk.top](https://luckstrap.elauk.top/) ([English](https://luckstrap.elauk.top/en/))

## Download

Download a build from [Releases](https://github.com/hckerelauk-git/Luckstrap/releases).

| File | Needs .NET 10 desktop runtime | Notes |
|---|---|---|
| `Luckstrap-full.exe` | No | Single file, about 177 MB |
| `Luckstrap-lite.exe` | Yes | Single file, about 13 MB |
| `Luckstrap-v*-win-x64-full-compressed.zip` | No | Self-extracting, adds about a second to startup |
| `Luckstrap-v*-win-x64-lite-compressed.zip` | Yes | Exe plus dlls, keep them in one folder |

`Luckstrap.exe` without a suffix is the compressed self-contained build. Older clients use it for auto-update.

The runtime is a separate download from [Microsoft](https://dotnet.microsoft.com/download/dotnet/10.0).

## Install

Double-click the exe. The first launch asks for an install folder. Later launches go through the Start menu or desktop shortcut.

Configuration lives in `%LOCALAPPDATA%\Luckstrap`, separate from Bloxstrap.

## Migrating from Bloxstrap

Install over it. Settings, favourites and accounts do not carry over.

## Documentation

- [Updating](Updating)
- [Settings search](Settings-search)
- [Accounts](Accounts)
- [Favorites and quick launch](Favorites-and-Quick-Launch)
- [Crash reports](Crash-reports)
- [Troubleshooting](Troubleshooting)
- [Switching between Roblox and Luckstrap](Switching-between-Roblox-and-Bloxstrap)
- [FastFlags presets](FastFlags)
- [Activity tracking and Discord status](Activity-Tracking)
- [Discord status not showing](Discord-Rich-Presence)
- [Friends](Friends)
- [Mods](Mods)
- [Shortcut icons](Shortcut-Icons)
- [Game language and launcher language](Localisation)
- [Roblox download failures](Unable-to-download-Roblox)
- [Roblox crashes or does not launch](Roblox-crashes-or-does-not-launch)
- [中文文档](Chinese)

## Feedback

Report problems in [Issues](https://github.com/hckerelauk-git/Luckstrap/issues) and attach the log from `%LOCALAPPDATA%\Luckstrap\Logs`. If Luckstrap showed an exception dialog, the crash report in `%LOCALAPPDATA%\Luckstrap\Logs\Crashes` is the most useful file to attach; cookies and tokens are already removed from it.

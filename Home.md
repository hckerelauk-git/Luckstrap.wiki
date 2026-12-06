# Luckstrap

A Roblox launcher based on [Bloxstrap](https://github.com/bloxstraplabs/bloxstrap).

Multiple accounts, favourites, region picking, FastFlags, mods, Discord status.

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

- [FastFlags presets](FastFlags)
- [Activity tracking and Discord status](Activity-Tracking)
- [Discord status not showing](Discord-Rich-Presence)
- [Friends](Friends)
- [Mods](Mods)
- [Shortcut icons](Shortcut-Icons)
- [Game language](Localisation)
- [Roblox download failures](Unable-to-download-Roblox)
- [中文文档](Chinese)

## Feedback

Report problems in [Issues](https://github.com/hckerelauk-git/Luckstrap/issues) and attach the log from `%LOCALAPPDATA%\Luckstrap\Logs`.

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
- [Mods](Mods)
- [Shortcut icons](Shortcut-Icons)
- [Game language](Localisation)
- [Roblox download failures](Unable-to-download-Roblox)

## Feedback

Report problems in [Issues](https://github.com/hckerelauk-git/Luckstrap/issues) and attach the log from `%LOCALAPPDATA%\Luckstrap\Logs`.

---

# Luckstrap（中文）

Roblox 启动器，基于 [Bloxstrap](https://github.com/bloxstraplabs/bloxstrap) 修改。

多账号、收藏、区服选择、FastFlags、模组、Discord 状态。

## 下载

从 [Releases](https://github.com/hckerelauk-git/Luckstrap/releases) 下载。

| 文件 | 需要 .NET 10 桌面运行时 | 说明 |
|---|---|---|
| `Luckstrap-full.exe` | 不需要 | 单文件，约 177 MB |
| `Luckstrap-lite.exe` | 需要 | 单文件，约 13 MB |
| `Luckstrap-v*-win-x64-full-compressed.zip` | 不需要 | 自解压，启动多约一秒 |
| `Luckstrap-v*-win-x64-lite-compressed.zip` | 需要 | exe 和 dll 放在同一目录 |

不带后缀的 `Luckstrap.exe` 是压缩且自带运行时的版本，供旧版本自动更新使用。

运行时从 [微软](https://dotnet.microsoft.com/download/dotnet/10.0) 下载。

## 安装

双击 exe。首次启动选择安装目录，之后从开始菜单或桌面快捷方式打开。

配置目录是 `%LOCALAPPDATA%\Luckstrap`，和 Bloxstrap 分开。

## 从 Bloxstrap 迁移

覆盖安装即可。设置、收藏、账号不会带过来。

## 文档

- [FastFlags 预设](FastFlags)
- [游戏跟踪与 Discord 状态](Activity-Tracking)
- [Discord 状态不显示](Discord-Rich-Presence)
- [模组](Mods)
- [快捷方式图标](Shortcut-Icons)
- [游戏语言](Localisation)
- [下载 Roblox 失败](Unable-to-download-Roblox)

## 反馈

问题提交到 [Issues](https://github.com/hckerelauk-git/Luckstrap/issues)，附上 `%LOCALAPPDATA%\Luckstrap\Logs` 里的日志。

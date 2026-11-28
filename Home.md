# Luckstrap

A Roblox launcher based on [Bloxstrap](https://github.com/bloxstraplabs/bloxstrap).

Multiple accounts, favourites, region picking, FastFlags, mods, Discord status.

## Download

Grab a build from [Releases](https://github.com/hckerelauk-git/Luckstrap/releases).

| File | Needs .NET 10 desktop runtime | Notes |
|---|---|---|
| `Luckstrap-full.exe` | No | Single file, about 186 MB |
| `Luckstrap-lite.exe` | Yes | Single file, about 13 MB |
| `Luckstrap-v*-win-x64-full-compressed.zip` | No | Unpacks itself on launch, about a second slower |
| `Luckstrap-v*-win-x64-lite-compressed.zip` | Yes | Unpacks to an exe plus a pile of dlls, do not take the exe alone |

If the runtime is missing, Windows shows a prompt with a download link.

## Install

Double-click the exe. The first launch asks where to install, after that use the Start menu or desktop shortcut.

Configuration lives in `%LOCALAPPDATA%\Luckstrap`, separate from Bloxstrap.

## Migrating from Bloxstrap

Install over it. Settings, favourites and accounts do not carry over, they have to be set up again.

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
| `Luckstrap-full.exe` | 不需要 | 单文件，约 186 MB |
| `Luckstrap-lite.exe` | 需要 | 单文件，约 13 MB |
| `Luckstrap-v*-win-x64-full-compressed.zip` | 不需要 | 压缩过，启动前要先解压自己，慢一秒左右 |
| `Luckstrap-v*-win-x64-lite-compressed.zip` | 需要 | 解压出来是 exe 加一堆 dll，不能只拿走 exe |

`lite` 系列没装运行时时，Windows 会弹提示并给出下载地址。

## 安装

双击 exe。首次启动会让你选安装目录，之后从开始菜单或桌面快捷方式打开。

配置目录是 `%LOCALAPPDATA%\Luckstrap`，和 Bloxstrap 分开。

## 从 Bloxstrap 迁移

覆盖安装即可。设置、收藏、账号不会带过来，需要重新配置。

## 文档

- [FastFlags 预设](FastFlags)
- [游戏跟踪与 Discord 状态](Activity-Tracking)
- [Discord 状态不显示](Discord-Rich-Presence)
- [模组](Mods)
- [快捷方式图标](Shortcut-Icons)
- [游戏语言](Localisation)
- [下载 Roblox 失败](Unable-to-download-Roblox)

## 反馈

问题提到 [Issues](https://github.com/hckerelauk-git/Luckstrap/issues)，附上 `%LOCALAPPDATA%\Luckstrap\Logs` 里的日志。

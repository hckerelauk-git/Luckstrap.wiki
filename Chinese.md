# Luckstrap 中文文档

[English](Home)

本页是中文说明。英文文档按功能分页，从 [Home](Home) 进入。

---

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

## 目录

本页包含全部中文说明，按顺序排列：下载与安装、游戏跟踪与 Discord 状态、状态不显示、好友、FastFlags、游戏语言、模组、快捷方式图标、下载失败、崩溃排查、设置搜索、多账号、收藏与快速启动、排查顺序。

## 反馈

问题提交到 [Issues](https://github.com/hckerelauk-git/Luckstrap/issues)，附上 `%LOCALAPPDATA%\Luckstrap\Logs` 里的日志。

## 游戏跟踪与 Discord 状态

### 这个选项做什么

启用后 Luckstrap 会读 Roblox 的客户端日志，从里面取当前所在的 Place、服务器 Job ID、账号 ID。

这些信息用于：

- Discord 状态（在 Discord 资料上显示正在玩的游戏和服务器）
- 服务器位置（加入游戏后提示服务器在哪个机房）
- 最近玩过、收藏里的服务器记录

关掉之后游戏内状态、服务器位置和服务器记录都不工作，启动器状态照常显示。Luckstrap 不上传这些信息，只在本地用。

### 服务器位置查询

对应「允许接收服务器具体信息通知」。

加入游戏后，Luckstrap 拿到服务器 IP，向 `ipwho.is` 和 `ipinfo.io` 查这个 IP 的归属地，然后在右下角提示机房位置。

内网地址（`10.` 开头）不查。查询失败就不提示，不影响游戏。

### 退出时关闭桌面端

对应「退出时关闭桌面端」。

默认情况下退出游戏会回到 Roblox 的桌面端界面。开启这个选项后直接关掉整个客户端。

代价是依赖桌面端的功能会受影响：从桌面端切服务器、看徽章、看好友列表这些都用不了。

### Discord 状态

在 Discord 资料上显示正在玩的游戏、所在服务器、人数。

前提条件：

- Discord 桌面客户端装着并且开着，网页版不行
- 设置 → 附属功能 → 显示游戏活动 打开
- 游戏内状态还需要「启用游戏跟踪」，启动器状态不需要

不显示的话看 [Discord 状态不显示](Discord-Rich-Presence)。

## Discord 状态不显示

按顺序检查。

### 1. Discord 桌面端在运行

网页版 Discord 和手机端收不到本地状态，必须是装在电脑上的桌面客户端，并且当前登录的是同一个账号。

### 2. 显示游戏活动打开了

设置 → 附属功能 → 显示游戏活动。

游戏内状态还需要「启用游戏跟踪」，启动器状态不需要。

### 3. 游戏是从 Luckstrap 启动的

从浏览器或 Roblox 桌面端启动的游戏不显示状态。仅 Luckstrap 启动的客户端显示状态。

### 4. Discord 里允许显示活动

Discord 用户设置 → 活动状态 → 活动隐私，把「显示当前活动」打开。

隐身状态下其他人看不到状态，自己的客户端仍会显示。

### 5. 重启一次

Discord 更新或者重装之后，之前建立的连接会断。关掉游戏，退出 Discord 再重新打开，然后从 Luckstrap 进游戏。

### 还是不行

把 `%LOCALAPPDATA%\Luckstrap\Logs` 里当次的日志看一下，搜 `RichPresence` 和 `Activity`。日志里没有连接记录的话，多半是第 2 步的开关没生效。

## 好友

好友页列出当前登录账号的好友。

新安装默认开启好友列表，侧边栏有「好友」入口。开关在设置 → Luckstrap → 好友列表，关掉后入口隐藏，重新打开后入口出现。从旧版本升级时保留原来的开关状态。

| 位置 | 内容 |
|---|---|
| 名字 | 显示名，下面是用户名 |
| 状态 | 离线、在线、游戏中、在 Studio |
| 加入 | 好友在游戏中时出现 |

加入按钮通过 Luckstrap 启动那一局，FastFlags、模组和 Discord 状态照常生效。

打开页面时加载一次，停留期间每分钟刷新一次，也可以点「刷新」。

加载失败时页面显示失败原因和「重试」按钮。自动刷新连续失败时，间隔依次退到 120 秒、300 秒封顶。点「重试」或成功刷新一次后，间隔恢复到 60 秒。

前提：Roblox 客户端或网页已登录，并且 Roblox 隐私设置里好友列表对外可见。

私服：在线状态里没有访问码，加入按钮只对公开服务器有效。

## FastFlags 预设

FastFlags 是 Roblox 用来远程调整客户端行为的开关。Luckstrap 把常用的几个做成预设，勾选后写进 `ClientAppSettings.json`，下次启动客户端时生效。

文件位置：`%LOCALAPPDATA%\Luckstrap\Modifications\ClientSettings\ClientAppSettings.json`

### 独占全屏

对应 `FFlagHandleAltEnterFullscreenManually`，默认开启。

开启后按 Alt+Enter 进入 Direct3D 独占全屏，比无边框窗口少一层合成。独占全屏下有几个已知问题：

- 看不到 Luckstrap 的服务器位置通知
- 客户端内嵌的浏览器打不开，看不了服务器列表和徽章
- 可能出现 VSync 异常、分辨率不对、鼠标指针消失

不要按 Alt+Enter，使用普通全屏。

### 帧率上限

对应 `DFIntTaskSchedulerTargetFps`。

填入数值即为帧率上限。填 0 表示不写该 flag，使用 Roblox 自带的帧率限制。

调高后可能出现网络延迟变大、传送或进游戏时崩溃。部分游戏的逻辑按 60 帧设计。出现问题时先改回 0。

### 光照技术

对应三个 flag：

| 选项 | Flag |
|---|---|
| Voxel | `DFFlagDebugRenderForceTechnologyVoxel` |
| ShadowMap | `FFlagDebugForceFutureIsBrightPhase2` |
| Future | `FFlagDebugForceFutureIsBrightPhase3` |

Roblox 有三种光照技术，越新的越吃性能。游戏作者一般按目标玩家的硬件选一种，你强制换成别的之后画面可能过亮或者过暗。

选「由游戏决定」就不写这些 flag。

### DPI 缩放修复

对应 `DFFlagDisableDPIScale`。

Windows 显示缩放大于 100% 时，Roblox 会按比例降低渲染分辨率来省性能。开启后按原始分辨率渲染，画面更清晰，帧率会低一些。笔记本用电池的时候不建议开。

### 退出菜单版本

这个选项没有在界面上开放，flag 名留在代码里备查。

## 游戏语言

Roblox 客户端按账号设置和地区选择语言。该选项把游戏内语言固定为网页上显示的语言。

### 强制游戏语言

设置 → 行为 → 强制游戏语言。

该选项修改启动参数：网页端启动游戏时会在命令行里带上 `gameLocale:<语言>`，Luckstrap 把这个值填到 `robloxLocale`。

只对从 Roblox 网页启动的游戏生效。从 Luckstrap 的收藏或最近玩过启动时，命令行里没有 `gameLocale`。

### 启动器自己的语言

设置 → 外观 → 语言。

默认跟随系统。语言文件在仓库的 `Bloxstrap/Resources/Strings.*.resx`，缺翻译可以在那边提 PR。

### 游戏内语言还是不对

先确认是从网页启动的。如果网页本身显示的语言就不对，改 Roblox 网站底部的语言设置，再启动一次。

## 模组

模组是替换客户端文件的文件，放在 `%LOCALAPPDATA%\Luckstrap\Modifications`。

### 目录结构

模组目录里的相对路径要和客户端目录一致。比如要换死亡音效，文件放在：

```
Modifications\content\sounds\action_footsteps_plastic.mp3
```

启动时 Luckstrap 会把这个目录里的文件复制到当前版本目录。原文件是只读的，复制前后都会处理只读属性。

从模组目录里删掉文件，下次启动会从下载好的安装包里还原原文件。

### 预设

设置 → 模组中可勾选的项：

| 预设 | 作用 |
|---|---|
| 旧版死亡音效 | 使用旧的 Roblox 死亡音效 |
| 鼠标指针 | 使用旧版鼠标指针 |
| 旧版角色音效 | 模拟旧的 Roblox 人物音效 |
| 旧版虚拟形象编辑器 | 换回旧的 Avatar 编辑器背景 |
| 表情符号类型 | 选 emoji 用哪套字体渲染 |

预设会往模组目录写入文件，取消勾选后文件被删除。

### 自定义字体

把 ttf 放到：

```
Modifications\content\fonts\CustomFont.ttf
```

启动时 Luckstrap 会改客户端里的字体族配置，把默认字体指向这个文件。字体文件删掉后配置也会还原。

### 注意事项

- 客户端更新后模组会重新应用一次，不用手动再放
- 只改客户端自己的文件，不要动 `Versions` 目录里的东西，更新时会被覆盖
- 模组应用失败不会阻止游戏启动，日志里会有记录

## 快捷方式图标

Luckstrap 内置了 Roblox 历年的客户端图标。开启「提取图标」之后会把这些 ico 写到磁盘上，方便给快捷方式换图标。

### 打开开关

设置 → 快捷方式 → 提取图标。

文件会写到：

```
%LOCALAPPDATA%\Luckstrap\已提取的图标 (Icons)
```

里面有这些文件：

| 文件 | 对应 |
|---|---|
| `Icon2008.ico` | 2008 年的客户端图标 |
| `Icon2011.ico` | 2011 年 |
| `IconEarly2015.ico` | 2015 年初 |
| `IconLate2015.ico` | 2015 年末 |
| `Icon2017.ico` | 2017 年 |
| `Icon2019.ico` | 2019 年 |
| `Icon2022.ico` | 2022 年 |
| `IconBloxstrap.ico` | Luckstrap 图标 |
| `IconBloxstrapClassic.ico` | Luckstrap 旧版图标 |

### 换到快捷方式上

1. 右键快捷方式 → 属性
2. 点「更改图标」
3. 浏览到上面那个目录，选一个 ico
4. 确定

Windows 会缓存图标。换完没变化的话，把快捷方式挪到别的目录再挪回来，或者注销一次。

### 关掉开关

整个目录会被删除。已经改过图标的快捷方式不会跟着变回去，需要自己再改一次。

## 下载 Roblox 失败

启动时下载客户端失败，一般是网络问题。按顺序排查。

### 1. 先跑一次网络诊断

设置 → 工具 → 网络，点开始。

它会逐个测启动链路上用到的域名：客户端下载、版本信息、头像、Roblox 主站。标红的一项即为不通的环节。

### 2. 看具体报错

日志在 `%LOCALAPPDATA%\Luckstrap\Logs`，按时间找最新那份，搜 `ERROR`。

常见的几种：

| 现象 | 原因 |
|---|---|
| 一直卡在「正在下载」 | 下载域名被拦，或者代理没走对 |
| `The operation has timed out` | 网络本身慢，或者 DNS 解析到境外节点 |
| `403` / `404` | 版本信息拿到了，但包地址取不到，通常是代理规则问题 |
| `The SSL connection could not be established` | 中间有东西在解 TLS，常见于杀毒软件和公司网络 |

### 3. 代理和 hosts

如果开着代理，把 `*.roblox.com`、`*.rbxcdn.com` 走直连，或者反过来全走代理，不要一半一半。

hosts 文件里如果有 `roblox.com` 相关的条目，先注释掉再试。

### 4. 清掉下载缓存

关掉 Luckstrap，删掉：

```
%LOCALAPPDATA%\Luckstrap\Downloads
```

再次启动会重新下载。

### 5. 强制重装

设置 → 行为 → 强制重新安装 Roblox，勾上之后启动一次。该选项跳过本地已有的版本，执行完整安装。

安装完成后关闭该开关。

### 都不行

在 [Issues](https://github.com/hckerelauk-git/Luckstrap/issues) 提交，附日志文件和网络诊断截图。

## Roblox 崩溃或无法启动

### 先排除模组和 FastFlags

设置 → 模组，把所有预设勾掉。设置 → FastFlags，把「重置配置」打开一次。

这两样是改动客户端文件的地方，出问题概率最高。排除之后再一个个开回来。

### 看日志

`%LOCALAPPDATA%\Luckstrap\Logs` 里最新那份，搜 `ERROR`。

按日志中的中断位置区分：

- 启动阶段就断 → 客户端文件不完整，走「强制重新安装」
- 进游戏后崩 → 多半是 FastFlags，尤其是帧率上限和光照

### 强制重新安装

设置 → 行为 → 强制重新安装 Roblox，勾上，启动一次。

安装完成后关闭该开关。

### 兼容性设置

设置 → 模组 → 兼容性设置，可以打开 Windows 的全屏优化设置。

客户端启动后黑屏或闪退时，右键 `Luckstrap.exe` → 属性 → 兼容性，关闭「全屏优化」。

### 杀毒软件

部分杀软会把 Luckstrap 写进版本目录的模组文件当成篡改。把安装目录和 `%LOCALAPPDATA%\Luckstrap` 加进白名单。

### 还是崩

在 [Issues](https://github.com/hckerelauk-git/Luckstrap/issues) 提交，附日志。日志里如果有 `Unhandled exception`，把该段一并贴上。

## 设置搜索

设置窗口左边栏顶部有搜索框：

- 输入页面标题或页面里的关键词，左边只留下匹配的页面
- 按 **回车** 打开第一个匹配的页面
- 按 **Esc** 清空搜索框
- 在设置窗口里按 **Ctrl+F** 随时聚焦搜索框

搜「更新」「崩溃」「版本」都能直接跳到 Luckstrap 页（里面有检查更新和崩溃报告）；搜「主题」「帧率」「账号」「好友」「清理」等常用词也一样能命中对应页面。

## 多账号

设置 → 账号切换。保存的是 Roblox 自己的登录文件副本，存在 `%LOCALAPPDATA%\Luckstrap\Accounts.json`。不存密码，一次只登录一个账号，也不多开游戏。

- **保存当前账号**：先正常登录 Roblox，再点「保存当前账号」。名字向 `users.roblox.com` 查，查不到就记成「账号 N」，可以重命名。
- **切换**：先关掉 Roblox，选中账号点「切换」并确认。第一次切换前会把当前登录文件备份成 `RobloxCookies.dat.luckstrap-bak`；写入前会检查存档还能不能解开，坏的不写。
- **覆盖选中**：用当前登录覆盖选中的存档。存档过期后重新登录一次，再点它刷新。
- **重命名**只改列表里的名字；**删除**只删存档，不会退出当前登录。
- 存档跟当前 Windows 用户绑定（DPAPI），换电脑或换 Windows 账号用不了。

## 收藏、最近玩过与快速启动

- 设置 → 游戏 → 快速启动：填 Place ID、游戏链接或私服码，生成 `roblox://` 链接，可以启动、复制链接或在浏览器打开；「最近玩过」可以自动填入。
- 设置 → 游戏 → 收藏的游戏：保存游戏名、作者和图标，可以启动、建桌面快捷方式或移除；存在 `%LOCALAPPDATA%\Luckstrap\Favorites.json`。
- 设置 → 服务器 → 最近玩过：保留最近 50 个服务器，依赖「游戏跟踪」开关。
- 设置 → 服务器 → 服务器地区：按地区筛选服务器。

## 排查顺序

1. 先看日志：设置 → 工具 → 日志，或 `%LOCALAPPDATA%\Luckstrap\Logs` 里最新那份，搜 `ERROR`。
2. 进不去游戏或下载失败：设置 → 工具 → 网络测试。它会逐个请求启动要用的域名（www.roblox.com、clientsettingscdn、clientsettings、games、thumbnails、apis、users、ipinfo.io），每个 10 秒超时，可以「复制报告」贴到 issue 里。红的那行就是断在哪。
3. 其他情况看对应页：下载失败、崩溃排查、Discord 状态不显示、更新失败、账号切换。

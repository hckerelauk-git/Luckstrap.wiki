# FastFlags presets

FastFlags are switches Roblox uses to adjust client behaviour remotely. Luckstrap turns the common ones into presets; toggling one writes it into `ClientAppSettings.json`, and it applies the next time the client starts.

File location: `%LOCALAPPDATA%\Luckstrap\Modifications\ClientSettings\ClientAppSettings.json`

## Exclusive fullscreen

Maps to `FFlagHandleAltEnterFullscreenManually`, on by default.

With it enabled, Alt+Enter enters Direct3D exclusive fullscreen, which skips a layer of composition compared to borderless windowed. There are known problems in exclusive fullscreen:

- Luckstrap's server location notification is not visible
- The client's embedded browser does not open, so the server list and badges are unavailable
- VSync glitches, wrong resolutions and a missing mouse cursor can occur

If you would rather avoid all that, do not press Alt+Enter, use normal fullscreen.

## Framerate limit

Maps to `DFIntTaskSchedulerTargetFps`.

A number sets the frame rate cap. Setting 0 removes the flag, which returns control to Roblox's own cap.

Raising it can increase network latency and cause crashes when teleporting or joining. Some games time their logic around 60 fps and behave differently above that. If problems appear, set this back to 0.

## Preferred lighting technology

Maps to three flags:

| Option | Flag |
|---|---|
| Voxel | `DFFlagDebugRenderForceTechnologyVoxel` |
| ShadowMap | `FFlagDebugForceFutureIsBrightPhase2` |
| Future | `FFlagDebugForceFutureIsBrightPhase3` |

Roblox offers three lighting technologies, and newer ones cost more performance. Game developers pick one for their target hardware, so forcing a different one can make a game too bright or too dark.

"Chosen by game" writes none of these flags.

## DPI scaling fixes

Maps to `DFFlagDisableDPIScale`.

When Windows display scaling is above 100%, Roblox lowers its render resolution to save performance. Enabling this renders at native resolution: sharper image, lower frame rate. Not recommended on battery.

## Escape menu version

This option is not exposed in the interface. The flag names stay in the code for reference.

---

# FastFlags 预设

FastFlags 是 Roblox 用来远程调整客户端行为的开关。Luckstrap 把常用的几个做成预设，勾选后写进 `ClientAppSettings.json`，下次启动客户端时生效。

文件位置：`%LOCALAPPDATA%\Luckstrap\Modifications\ClientSettings\ClientAppSettings.json`

## 独占全屏

对应 `FFlagHandleAltEnterFullscreenManually`，默认开启。

开启后按 Alt+Enter 进入 Direct3D 独占全屏，比无边框窗口少一层合成。独占全屏下有几个已知问题：

- 看不到 Luckstrap 的服务器位置通知
- 客户端内嵌的浏览器打不开，看不了服务器列表和徽章
- 可能出现 VSync 异常、分辨率不对、鼠标指针消失

不想碰到这些就别按 Alt+Enter，用普通全屏。

## 帧率上限

对应 `DFIntTaskSchedulerTargetFps`。

填数字就是帧率上限。填 0 等于不写这个 flag，回到 Roblox 自带的帧率限制。

调高之后可能出现网络延迟变大、传送或进游戏时崩溃。有些游戏的逻辑按 60 帧设计，超过之后行为会变。遇到问题先把这里改回 0。

## 光照技术

对应三个 flag：

| 选项 | Flag |
|---|---|
| Voxel | `DFFlagDebugRenderForceTechnologyVoxel` |
| ShadowMap | `FFlagDebugForceFutureIsBrightPhase2` |
| Future | `FFlagDebugForceFutureIsBrightPhase3` |

Roblox 有三种光照技术，越新的越吃性能。游戏作者一般按目标玩家的硬件选一种，你强制换成别的之后画面可能过亮或者过暗。

选「由游戏决定」就不写这些 flag。

## DPI 缩放修复

对应 `DFFlagDisableDPIScale`。

Windows 显示缩放大于 100% 时，Roblox 会按比例降低渲染分辨率来省性能。开启后按原始分辨率渲染，画面更清晰，帧率会低一些。笔记本用电池的时候不建议开。

## 退出菜单版本

这个选项没有在界面上开放，flag 名留在代码里备查。

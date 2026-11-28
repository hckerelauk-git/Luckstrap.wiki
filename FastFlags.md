# FastFlags 预设

FastFlags 是 Roblox 用来远程调整客户端行为的开关。Luckstrap 把常用的几个做成预设，勾选后写进 `ClientAppSettings.json`，下次启动客户端时生效。

文件位置：`%LOCALAPPDATA%\Luckstrap\Modifications\ClientSettings\ClientAppSettings.json`

## Exclusive fullscreen

对应 `FFlagHandleAltEnterFullscreenManually`，默认开启。

开启后按 Alt+Enter 进入 Direct3D 独占全屏，比无边框窗口少一层合成。独占全屏下有几个已知问题：

- 看不到 Luckstrap 的服务器位置通知
- 客户端内嵌的浏览器打不开，看不了服务器列表和徽章
- 可能出现 VSync 异常、分辨率不对、鼠标指针消失

不想碰到这些就别按 Alt+Enter，用普通全屏。

## Framerate limit

对应 `DFIntTaskSchedulerTargetFps`。

填数字就是帧率上限。填 0 等于不写这个 flag，回到 Roblox 自带的帧率限制。

调高之后可能出现网络延迟变大、传送或进游戏时崩溃。有些游戏的逻辑按 60 帧设计，超过之后行为会变。遇到问题先把这里改回 0。

## Preferred lighting technology

对应三个 flag：

| 选项 | Flag |
|---|---|
| Voxel | `DFFlagDebugRenderForceTechnologyVoxel` |
| ShadowMap | `FFlagDebugForceFutureIsBrightPhase2` |
| Future | `FFlagDebugForceFutureIsBrightPhase3` |

Roblox 有三种光照技术，越新的越吃性能。游戏作者一般按目标玩家的硬件选一种，你强制换成别的之后画面可能过亮或者过暗。

选「由游戏决定」就不写这些 flag。

## DPI scaling fixes

对应 `DFFlagDisableDPIScale`。

Windows 显示缩放大于 100% 时，Roblox 会按比例降低渲染分辨率来省性能。开启后按原始分辨率渲染，画面更清晰，帧率会低一些。笔记本用电池的时候不建议开。

## GUI hiding

对应 `DFIntCanHideGuiGroupId`，值是 `32380007`。

这个 flag 按群组生效，账号在对应的 Roblox 群组里才有用。启用后游戏内可以用组合键切换界面元素：

| 组合键 | 作用 |
|---|---|
| Ctrl + Shift + B | 3D 空间里的界面（BillboardGui、SurfaceGui） |
| Ctrl + Shift + C | 游戏自己画的 ScreenGui |
| Ctrl + Shift + G | Roblox 自带的界面 |
| Ctrl + Shift + N | 玩家头顶的名字 |

四个一起按，截出来的画面是干净的。

启用后菜单里会多一个 freecam 选项，那个用不了，忽略就行。

## Escape menu version

这个选项没有在界面上开放，flag 名留在代码里备查。

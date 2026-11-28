# 游戏跟踪与 Discord 状态

## 这个选项做什么

启用后 Luckstrap 会读 Roblox 的客户端日志，从里面取当前所在的 Place、服务器 Job ID、账号 ID。

这些信息用于：

- Discord 状态（在 Discord 资料上显示正在玩的游戏和服务器）
- 服务器位置（加入游戏后提示服务器在哪个机房）
- 最近玩过、收藏里的服务器记录

关掉之后上面这些都不工作。Luckstrap 不上传这些信息，只在本地用。

## Server location querying

对应「允许接收服务器具体信息通知」。

加入游戏后，Luckstrap 拿到服务器 IP，向 `ipwho.is` 和 `ipinfo.io` 查这个 IP 的归属地，然后在右下角提示机房位置。

内网地址（`10.` 开头）不查。查询失败就不提示，不影响游戏。

## Don't exit to desktop app

对应「退出时关闭桌面端」。

默认情况下退出游戏会回到 Roblox 的桌面端界面。开启这个选项后直接关掉整个客户端。

代价是依赖桌面端的功能会受影响：从桌面端切服务器、看徽章、看好友列表这些都用不了。

## Discord Rich Presence

在 Discord 资料上显示正在玩的游戏、所在服务器、人数。

前提条件：

- Discord 桌面客户端装着并且开着，网页版不行
- 设置 → 附属功能 → 启用游戏跟踪 打开
- 设置 → 附属功能 → 显示游戏活动 打开

不显示的话看 [Discord 状态不显示](Discord-Rich-Presence)。

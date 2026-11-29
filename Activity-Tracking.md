# Activity tracking and Discord status

## What it does

When enabled, Luckstrap reads the Roblox client log and takes the current Place, server Job ID and account ID from it.

That information is used for:

- Discord status (shows the game and server on your Discord profile)
- Server location (tells you which datacenter the server is in after joining)
- Server history in Recently played and Favourites

With it off, none of the above works. Luckstrap does not upload this data, it stays local.

## Server location querying

Matches the "server details notification" option.

After joining a game, Luckstrap takes the server IP and asks `ipwho.is` and `ipinfo.io` where it is, then shows the datacenter in the bottom right corner.

Private addresses (starting with `10.`) are skipped. A failed lookup shows nothing and does not affect the game.

## Don't exit to desktop app

Matches the "close desktop app on exit" option.

By default, leaving a game returns you to the Roblox desktop app. With this enabled, the whole client closes.

The cost is that features depending on the desktop app stop working: switching servers from it, viewing badges, the friends list.

## Discord Rich Presence

Shows the game, server and player count on your Discord profile.

Requirements:

- Discord desktop client installed and running, the web version does not work
- Settings → Integrations → Enable activity tracking
- Settings → Integrations → Show game activity

If it does not show, see [Discord status not showing](Discord-Rich-Presence).

---

# 游戏跟踪与 Discord 状态

## 这个选项做什么

启用后 Luckstrap 会读 Roblox 的客户端日志，从里面取当前所在的 Place、服务器 Job ID、账号 ID。

这些信息用于：

- Discord 状态（在 Discord 资料上显示正在玩的游戏和服务器）
- 服务器位置（加入游戏后提示服务器在哪个机房）
- 最近玩过、收藏里的服务器记录

关掉之后上面这些都不工作。Luckstrap 不上传这些信息，只在本地用。

## 服务器位置查询

对应「允许接收服务器具体信息通知」。

加入游戏后，Luckstrap 拿到服务器 IP，向 `ipwho.is` 和 `ipinfo.io` 查这个 IP 的归属地，然后在右下角提示机房位置。

内网地址（`10.` 开头）不查。查询失败就不提示，不影响游戏。

## 退出时关闭桌面端

对应「退出时关闭桌面端」。

默认情况下退出游戏会回到 Roblox 的桌面端界面。开启这个选项后直接关掉整个客户端。

代价是依赖桌面端的功能会受影响：从桌面端切服务器、看徽章、看好友列表这些都用不了。

## Discord 状态

在 Discord 资料上显示正在玩的游戏、所在服务器、人数。

前提条件：

- Discord 桌面客户端装着并且开着，网页版不行
- 设置 → 附属功能 → 启用游戏跟踪 打开
- 设置 → 附属功能 → 显示游戏活动 打开

不显示的话看 [Discord 状态不显示](Discord-Rich-Presence)。

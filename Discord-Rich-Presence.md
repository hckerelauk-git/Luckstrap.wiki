# Discord status not showing

Check these in order.

## 1. Discord desktop client is running

The web version and the mobile app cannot receive local status. It has to be the desktop client installed on the same PC, logged into the same account.

## 2. Both switches are on

Settings → Integrations:

- Enable activity tracking
- Show game activity

The second switch is greyed out while the first is off.

## 3. The game was launched by Luckstrap

Starting a game from the browser, or from the Roblox desktop app, will not produce a status. The client has to be started by Luckstrap.

## 4. Activity sharing is allowed in Discord

Discord user settings → Activity privacy → turn on "Share your detected activities with others".

Invisible mode hides your status from others; seeing it yourself is normal.

## 5. Restart once

After a Discord update or reinstall, the existing connection drops. Close the game, quit Discord, open it again, then launch from Luckstrap.

## Still not working

Open the latest log in `%LOCALAPPDATA%\Luckstrap\Logs` and search for `RichPresence` and `Activity`. If there is no connection entry at all, step 2 most likely did not take effect.

---

# Discord 状态不显示

按顺序检查。

## 1. Discord 桌面端在运行

网页版 Discord 和手机端收不到本地状态，必须是装在电脑上的桌面客户端，并且当前登录的是同一个账号。

## 2. 两个开关都打开了

设置 → 附属功能：

- 启用游戏跟踪
- 显示游戏活动

第二个开关在第一个关掉时是灰的。

## 3. 游戏是从 Luckstrap 启动的

直接在浏览器里点开始游戏，或者从 Roblox 桌面端进游戏，状态不会出现。必须是 Luckstrap 启动的客户端。

## 4. Discord 里允许显示活动

Discord 用户设置 → 活动状态 → 活动隐私，把「显示当前活动」打开。

隐身状态下别人看不到你的状态，自己看自己是正常的。

## 5. 重启一次

Discord 更新或者重装之后，之前建立的连接会断。关掉游戏，退出 Discord 再重新打开，然后从 Luckstrap 进游戏。

## 还是不行

把 `%LOCALAPPDATA%\Luckstrap\Logs` 里当次的日志看一下，搜 `RichPresence` 和 `Activity`。日志里没有连接记录的话，多半是第 2 步的开关没生效。

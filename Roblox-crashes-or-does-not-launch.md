# Roblox crashes or does not launch

## Rule out mods and FastFlags first

Settings → Mods, turn every preset off. Settings → FastFlags, turn on "reset configuration" once.

Those two are where client files get modified, so they are the most likely cause. Re-enable them one at a time afterwards.

## Check the log

The newest file in `%LOCALAPPDATA%\Luckstrap\Logs`, search for `ERROR`.

Where it stops tells you which half of the problem it is:

- Stops during launch → the client files are incomplete, do a forced reinstall
- Crashes after entering a game → most likely FastFlags, especially the frame rate cap and lighting

## Force a reinstall

Settings → Behaviour → Force reinstall Roblox, turn it on, launch once.

Turn the switch back off afterwards.

## Compatibility settings

Settings → Mods → Compatibility settings opens the Windows fullscreen optimisation setting.

If the client starts to a black screen or flashes and exits, you can also right-click `Luckstrap.exe` → Properties → Compatibility and disable fullscreen optimisations.

## Antivirus

Some antivirus products treat the mod files Luckstrap writes into the version folder as tampering. Add the install folder and `%LOCALAPPDATA%\Luckstrap` to the whitelist.

## Still crashing

Open an [issue](https://github.com/hckerelauk-git/Luckstrap/issues) with the log. If the log contains `Unhandled exception`, paste that section too.

---

# Roblox 崩溃或无法启动

## 先排除模组和 FastFlags

设置 → 模组，把所有预设勾掉。设置 → FastFlags，把「重置配置」打开一次。

这两样是改动客户端文件的地方，出问题概率最高。排除之后再一个个开回来。

## 看日志

`%LOCALAPPDATA%\Luckstrap\Logs` 里最新那份，搜 `ERROR`。

崩溃在启动阶段还是进游戏之后，日志里的位置不一样：

- 启动阶段就断 → 客户端文件不完整，走「强制重新安装」
- 进游戏后崩 → 多半是 FastFlags，尤其是帧率上限和光照

## 强制重新安装

设置 → 行为 → 强制重新安装 Roblox，勾上，启动一次。

装完把这个开关关掉。

## 兼容性设置

设置 → 模组 → 兼容性设置，可以打开 Windows 的全屏优化设置。

如果客户端启动后黑屏、闪一下就退，也可以试试右键 `Luckstrap.exe` → 属性 → 兼容性，关掉「全屏优化」。

## 杀毒软件

部分杀软会把 Luckstrap 写进版本目录的模组文件当成篡改。把安装目录和 `%LOCALAPPDATA%\Luckstrap` 加进白名单。

## 还是崩

到 [Issues](https://github.com/hckerelauk-git/Luckstrap/issues) 提，附上日志。日志里如果有 `Unhandled exception`，把那一段一起贴上。

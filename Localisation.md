# Game language

The Roblox client guesses its language from account settings and region, which often does not match what you want. This option pins the in-game language to the one shown on the website.

## Forcing the game language

Settings → Behaviour → Force game language.

It works by editing the launch arguments: launching from the website puts `gameLocale:<language>` on the command line, and Luckstrap copies that value into `robloxLocale`, so the client starts in that language.

That means it only applies when you press "Play" on the Roblox website. Launching from Luckstrap's favourites or recently played has no `gameLocale` on the command line, so the option does nothing there.

## Launcher language

Settings → Appearance → Language.

Follows the system by default. Language files live in `Bloxstrap/Resources/Strings.*.resx`, missing translations can be sent as a pull request.

## Still the wrong language in game

First confirm the game was launched from the website. If the website itself shows the wrong language, change the language setting at the bottom of the Roblox site and launch again.

---

# 游戏语言

Roblox 客户端默认按账号设置和地区猜语言，经常和你想的不一样。这个选项可以把游戏内语言固定成网页上显示的语言。

## 强制游戏语言

设置 → 行为 → 强制游戏语言。

原理是改启动参数：网页端启动游戏时会在命令行里带上 `gameLocale:<语言>`，Luckstrap 把这个值填到 `robloxLocale` 里，客户端就用这个语言启动。

所以只有从 Roblox 网页点「开始游戏」时才生效。从 Luckstrap 的收藏、最近玩过直接启动，命令行里没有 `gameLocale`，这个选项不起作用。

## 启动器自己的语言

设置 → 外观 → 语言。

默认跟随系统。语言文件在仓库的 `Bloxstrap/Resources/Strings.*.resx`，缺翻译可以在那边提 PR。

## 游戏内语言还是不对

先确认是从网页启动的。如果网页本身显示的语言就不对，改 Roblox 网站底部的语言设置，再启动一次。

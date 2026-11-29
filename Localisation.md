# Game language

The Roblox client picks its language from account settings and region. This option pins the in-game language to the one shown on the website.

## Forcing the game language

Settings → Behaviour → Force game language.

The option edits the launch arguments: launching from the website puts `gameLocale:<language>` on the command line, and Luckstrap copies that value into `robloxLocale`.

It applies only to launches from the Roblox website. Launches from Luckstrap's favourites or recently played have no `gameLocale` on the command line.

## Launcher language

Settings → Appearance → Language.

Follows the system by default. Language files live in `Bloxstrap/Resources/Strings.*.resx`, missing translations can be sent as a pull request.

## Still the wrong language in game

First confirm the game was launched from the website. If the website itself shows the wrong language, change the language setting at the bottom of the Roblox site and launch again.

---

# 游戏语言

Roblox 客户端按账号设置和地区选择语言。该选项把游戏内语言固定为网页上显示的语言。

## 强制游戏语言

设置 → 行为 → 强制游戏语言。

该选项修改启动参数：网页端启动游戏时会在命令行里带上 `gameLocale:<语言>`，Luckstrap 把这个值填到 `robloxLocale`。

只对从 Roblox 网页启动的游戏生效。从 Luckstrap 的收藏或最近玩过启动时，命令行里没有 `gameLocale`。

## 启动器自己的语言

设置 → 外观 → 语言。

默认跟随系统。语言文件在仓库的 `Bloxstrap/Resources/Strings.*.resx`，缺翻译可以在那边提 PR。

## 游戏内语言还是不对

先确认是从网页启动的。如果网页本身显示的语言就不对，改 Roblox 网站底部的语言设置，再启动一次。

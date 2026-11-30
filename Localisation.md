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

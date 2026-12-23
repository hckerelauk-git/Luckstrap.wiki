# Favorites, recent games and quick launch

Three ways to get into a game without opening the Roblox website first. All of them live under Settings → Games and Settings → Servers.

## Quick launch

Settings → Games → Quick launch turns a Place ID, a game link or a private server code into a launch.

- Paste a Place ID, a `roblox.com/games/...` link or a private server link into the box. The Place ID is pulled out of the link for you.
- For a private server, put the private server code in the second box. The result is `roblox://experiences/start?placeId=...&accessCode=...`.
- **Launch** starts the client the same way the Play button on the website does.
- **Copy** copies the `roblox://` link, so it can be used in a shortcut or another app.
- **Open in browser** opens the game page on roblox.com.
- **Recently played** at the top fills the boxes from a server you joined before.

## Favorite games

Settings → Games → Favorite games keeps a list of games you launch often.

- Add a game by Place ID or link. Luckstrap saves the name, creator and icon, fetched from Roblox when the game is added.
- **Launch** starts the game through the launcher. **Add shortcut** creates a desktop shortcut that opens the game directly; for private servers the code is part of the shortcut link.
- **Remove** deletes the entry from the list.
- Favorites are stored in `%LOCALAPPDATA%\Luckstrap\Favorites.json`.

## Recently played

Settings → Servers → Recently played lists servers joined before, with the game, server and time. The last 50 servers are kept.

The list is built from the Roblox client log, so it needs activity tracking to be on (Settings → Integrations → Activity tracking). Nothing is uploaded; the history stays in `%LOCALAPPDATA%\Luckstrap`.

Pick an entry to reuse it in quick launch, or open the game from there.

## Server region

Settings → Servers → Server region filters or lists servers by region. The region is looked up from the server IP through `ipwho.is` and `ipinfo.io`; private addresses are skipped and a failed lookup never blocks joining. See [Activity tracking and Discord status](Activity-Tracking) for the server location lookup itself.

## Related

- [Activity tracking and Discord status](Activity-Tracking)
- [FastFlags presets](FastFlags)
- [Shortcut icons](Shortcut-Icons)

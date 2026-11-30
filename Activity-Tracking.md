# Activity tracking and Discord status

## What it does

When enabled, Luckstrap reads the Roblox client log and takes the current Place, server Job ID and account ID from it.

That information is used for:

- Discord status (shows the game and server on your Discord profile)
- Server location (tells you which datacenter the server is in after joining)
- Server history in Recently played and Favourites

With it off, the in-game status, server location and server history stop working. The launcher status still shows. Luckstrap does not upload this data, it stays local.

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

# Troubleshooting

Start here when something does not work. Each section points to the page with the details.

## First: find the log

Settings → Tools → Logs shows the log files, or open `%LOCALAPPDATA%\Luckstrap\Logs` and pick the newest one. Search for `ERROR`. Most problems leave a line there that says what failed.

When opening an issue, attach that log file. If Luckstrap showed an exception dialog, attach the report from `%LOCALAPPDATA%\Luckstrap\Logs\Crashes` instead — it already has cookies and tokens removed.

## Roblox does not download or does not launch

Run Settings → Tools → Network test first. It requests the same domains the launch path uses, one by one, with a 10 second timeout each:

- `www.roblox.com`
- `clientsettingscdn.roblox.com` and `clientsettings.roblox.com` (client version)
- `games.roblox.com` (game details)
- `thumbnails.roblox.com` (icons)
- `apis.roblox.com` (place to universe lookup)
- `users.roblox.com`
- `ipinfo.io` (server region lookup)

A red row means that domain is unreachable or returned an error from your network. **Copy report** puts the whole result on the clipboard for an issue.

If the network test passes, see [Roblox download failures](Unable-to-download-Roblox).

## Roblox crashes or does not start

See [Roblox crashes or does not launch](Roblox-crashes-or-does-not-launch). The usual causes are a half-installed client, a FastFlag that the current Roblox version rejects, or a fullscreen optimisation problem. A forced reinstall is in Settings → Behaviour → Force reinstall Roblox.

## Luckstrap itself crashed

See [Crash reports](Crash-reports). Reports are written locally and never uploaded. The exception dialog can open a pre-filled GitHub issue.

## Discord status is not showing

See [Discord status not showing](Discord-Rich-Presence). Check that Discord is running, activity tracking is on, and the game is joined through Luckstrap.

## An account will not switch

See [Accounts](Accounts). Switching needs Roblox closed, and a saved login that Roblox has already expired is rejected — log in again and use **Overwrite selected**.

## An update fails

See [Updating](Updating). Each download source is written to the log with the reason it failed. Installing the release by hand over the existing copy works too, and settings are kept.

## Friends list is empty or has no names

See [Friends](Friends). The list needs the friends feature to be on, and names come from a second request; if that request fails the list still loads with IDs.

## Settings search finds nothing

See [Settings search](Settings-search). Clear the box with Esc and try a page name or a keyword from the table on that page.

## Still stuck

Open an issue at [github.com/hckerelauk-git/Luckstrap/issues](https://github.com/hckerelauk-git/Luckstrap/issues) with:

- what you did and what happened
- the Luckstrap version (bottom of Settings → Luckstrap, or the top bar of the settings window)
- the newest log from `%LOCALAPPDATA%\Luckstrap\Logs`
- the network test report, if the problem is about connecting

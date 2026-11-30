# Discord status not showing

Check these in order.

## 1. Discord desktop client is running

The web version and the mobile app cannot receive local status. It has to be the desktop client installed on the same PC, logged into the same account.

## 2. Show game activity is on

Settings → Integrations → Show game activity.

In-game status also needs "Enable activity tracking". The launcher status (launcher icon and avatar) does not.

## 3. The game was launched by Luckstrap

A game started from the browser or the Roblox desktop app shows no status. Only clients started by Luckstrap do.

## 4. Activity sharing is allowed in Discord

Discord user settings → Activity privacy → turn on "Share your detected activities with others".

Invisible mode hides the status from others; your own client still shows it.

## 5. Restart once

After a Discord update or reinstall, the existing connection drops. Close the game, quit Discord, open it again, then launch from Luckstrap.

## Still not working

Open the latest log in `%LOCALAPPDATA%\Luckstrap\Logs` and search for `RichPresence` and `Activity`. If there is no connection entry at all, step 2 most likely did not take effect.

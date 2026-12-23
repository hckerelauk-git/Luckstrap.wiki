# Accounts

Luckstrap can keep several Roblox logins on one PC and switch between them without typing a password again.

It works on Roblox's own login file: the login of the current account is copied into Luckstrap's account list, and switching writes a saved copy back. Only one account is logged in at a time.

## What is stored

- No passwords. Luckstrap never asks for or stores a password.
- The saved login is the same blob Roblox writes to `%LOCALAPPDATA%\Roblox\LocalStorage\RobloxCookies.dat`, copied as-is into `%LOCALAPPDATA%\Luckstrap\Accounts.json` together with the account name, display name, user ID and save time.
- Roblox protects that blob with DPAPI, tied to the current Windows user. Saved accounts do not work on another PC or under another Windows user.
- Luckstrap does not modify the Roblox client and does not run extra game instances.

## Saving the current account

1. Log in to Roblox as usual, in the Roblox app or in a game.
2. Open Settings → Accounts.
3. Click **Save current account**.

Luckstrap reads the current login file and asks `users.roblox.com` for the name and display name. If the request fails (offline, network blocked), the account is saved as "Account N" and you can rename it later. The same login is not saved twice.

The card at the top of the page shows who is logged in right now. The list shows saved accounts, with the current one marked.

## Switching accounts

1. Close Roblox first. Switching is refused while `RobloxPlayerBeta` is running.
2. Select an account in the list and click **Switch**.
3. Confirm the dialog.

Before writing, Luckstrap checks that the saved login can still be read. A broken blob would log the client out, so it is rejected instead. On the first switch the current login file is backed up once to `RobloxCookies.dat.luckstrap-bak` in the same folder. After the switch, the name cached in Roblox's `appStorage.json` is updated too, so the launcher and the client agree.

The next launch of Roblox uses the other account. Nothing else changes: settings, favourites and FastFlags are shared between accounts.

## Other buttons

| Button | What it does |
|---|---|
| Overwrite selected | Replaces the selected saved account with the current login. Use it after logging in again to refresh a saved login. |
| Rename | Changes the label in the list only. |
| Delete | Removes the saved login from `Accounts.json`. It does not log out the current session. |
| Refresh | Reloads the list and the current account card. |

## When a saved login expires

Roblox sessions expire after a while. If switching says the saved login is no longer valid, log in to that account by hand, select it in the list and click **Overwrite selected**. The saved copy is replaced with the fresh login.

## Files

| File | What it is |
|---|---|
| `%LOCALAPPDATA%\Luckstrap\Accounts.json` | Saved accounts: name, display name, user ID, save time, login blob |
| `%LOCALAPPDATA%\Roblox\LocalStorage\RobloxCookies.dat` | Roblox's current login, rewritten when you switch |
| `%LOCALAPPDATA%\Roblox\LocalStorage\RobloxCookies.dat.luckstrap-bak` | One-time backup of the login file made before the first switch |

## Related

- [Switching between Roblox and Luckstrap](Switching-between-Roblox-and-Bloxstrap)
- [Friends](Friends)

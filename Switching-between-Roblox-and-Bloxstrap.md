# Switching between Roblox and Luckstrap

Luckstrap can either handle browser "Play" links itself or hand them back to the official Roblox launcher.

## How links are handled

While **Settings → Integrations → Handle browser launch links** is on, the `roblox:` and `roblox-player:` protocols point at Luckstrap. Pressing Play on the Roblox website starts the game through Luckstrap, so FastFlags, mods, Discord status and server tracking apply.

## Giving links back to Roblox

Turn off **Handle browser launch links**. The protocols are pointed back at the official Roblox launcher immediately; restarting is not needed. If the official launcher cannot be found, the protocol entries are removed instead, and the browser will say it has no app to open the link.

Games started from the Roblox website then bypass Luckstrap entirely until the switch is turned back on. Games started from Luckstrap's own favourites, quick launch or recently played still go through Luckstrap.

## Checking which launcher is registered

Open `regedit` and look at:

```
HKEY_CURRENT_USER\Software\Classes\roblox-player\shell\open\command
```

The default value contains `Luckstrap.exe` when the switch is on, and `RobloxPlayerLauncher.exe` when it is off.

## Uninstalling Luckstrap

1. Turn **Handle browser launch links** off first if you want the protocols handed back before uninstalling.
2. Uninstall Luckstrap from Windows Settings → Apps, or from the Start menu shortcut.
3. Choose whether to keep your settings.

If browser launches stop working after uninstalling, run the official Roblox installer once; it re-registers the protocols.

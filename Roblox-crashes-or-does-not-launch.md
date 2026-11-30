# Roblox crashes or does not launch

## Rule out mods and FastFlags first

Settings → Mods, turn every preset off. Settings → FastFlags, turn on "reset configuration" once.

Those two are where client files get modified, so they are the most likely cause. Re-enable them one at a time afterwards.

## Check the log

The newest file in `%LOCALAPPDATA%\Luckstrap\Logs`, search for `ERROR`.

The point of failure narrows it down:

- Stops during launch → the client files are incomplete, do a forced reinstall
- Crashes after entering a game → most likely FastFlags, especially the frame rate cap and lighting

## Force a reinstall

Settings → Behaviour → Force reinstall Roblox, turn it on, launch once.

Turn the switch back off after the install.

## Compatibility settings

Settings → Mods → Compatibility settings opens the Windows fullscreen optimisation setting.

If the client shows a black screen or exits right after launch, right-click `Luckstrap.exe` → Properties → Compatibility and turn off fullscreen optimisations.

## Antivirus

Some antivirus products treat the mod files Luckstrap writes into the version folder as tampering. Add the install folder and `%LOCALAPPDATA%\Luckstrap` to the whitelist.

## Still crashing

Open an [issue](https://github.com/hckerelauk-git/Luckstrap/issues) with the log. If the log contains `Unhandled exception`, paste that section too.

# Mods

Mods are replacement client files, placed in `%LOCALAPPDATA%\Luckstrap\Modifications`.

## Folder layout

Relative paths inside the mods folder must match the client folder. To replace the death sound, the file goes to:

```
Modifications\content\sounds\action_footsteps_plastic.mp3
```

On launch, Luckstrap copies everything in that folder into the current version folder. The target files are read-only, and the attribute is handled before and after the copy.

Deleting a file from the mods folder restores the original from the downloaded package on the next launch.

## Presets

These can be toggled directly in Settings → Mods:

| Preset | Effect |
|---|---|
| Old death sound | Uses the old Roblox death sound |
| Mouse cursor | Uses the old mouse cursor |
| Old character sounds | Simulates the old Roblox character sounds |
| Old avatar editor | Restores the old Avatar editor background |
| Emoji type | Picks which font renders emoji |

Presets write files into the mods folder. Turning one off deletes the file.

## Custom font

Put a ttf at:

```
Modifications\content\fonts\CustomFont.ttf
```

On launch, Luckstrap rewrites the client font family configuration to point at this file. Deleting the font restores the configuration.

## Notes

- Mods are reapplied after a client update, no manual step needed
- Only touch client files, do not modify anything in `Versions`, it gets overwritten on update
- A failed mod application does not block the game from starting, the log records it

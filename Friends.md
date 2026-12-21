# Friends

The Friends page lists the friends of the account currently signed in.

The friend list is on by default for new installs, and the Friends entry appears in the sidebar. Turn it off or on at Settings → Luckstrap → Friends list; the sidebar entry hides and shows with the switch. Upgrades keep the saved choice from the previous version.

| Field | Content |
|---|---|
| Name | Display name (the username is used only when the display name is empty) |
| Status | Offline, online, in a game, or in Studio |
| Join | Shown when the friend is in a game |

The join button starts that game through Luckstrap. FastFlags, mods and the Discord status apply as usual.

Friends are grouped into In game, Online and Offline, and can be sorted by status or by name. The list loads when the page opens, refreshes every minute while it stays open, and refreshes on demand with the Refresh button.

If the presence request fails, the page falls back to the online-friends endpoint, so in-game details still show when Roblox returns them.

When loading fails, the page shows the reason and a Retry button. Repeated failures back off the automatic refresh to 120 seconds and then 300 seconds; a Retry, or one successful refresh, returns it to 60 seconds.

## Requirements

- Signed in through the Roblox app or website
- Friends list visible to others in the Roblox privacy settings

## Private servers

Presence does not include the access code, so the join button works for public servers only.

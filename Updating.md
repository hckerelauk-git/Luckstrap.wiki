# Updating

Luckstrap checks for a newer release when it starts, before Roblox is launched.

## How it works

1. The release page `releases/latest` is requested through GitHub mirrors, with a direct connection as the last resort.
2. The version in the redirect address (`/releases/tag/vX.Y.Z`) is compared with the running version. An update is installed only when the release is newer.
3. `SHA256SUMS.txt` is fetched from the same release. It lists the SHA-256 of every asset.
4. The update package for the build you are running is downloaded into `%TEMP%\Luckstrap\Updates` and checked against the checksum before it is kept. A mirror returning an error page, or a truncated file, is rejected and the next mirror is tried.
5. The downloaded build is started with `-upgrade`. It copies itself over the installed `Luckstrap.exe` and launches Roblox as usual.

Updates are installed only when Roblox is started. Offline launches are never blocked by a failed check.

## Which file does it download

| Build | Update package |
|---|---|
| `Luckstrap.exe` (default, compressed) | `Luckstrap.exe` |
| `Luckstrap-full.exe` | `Luckstrap-full.exe` |
| `Luckstrap-lite.exe` | `Luckstrap-lite.exe` |
| `Luckstrap-*-lite-compressed.zip` | `Luckstrap-lite.exe` (turns into the single-file lite build) |

## Checking by hand

Settings → Luckstrap → Check for updates → Check now. This only reports the result; the update itself is still installed the next time Roblox starts. When automatic updates are off, the result says so and the switch above it turns them on.

## Turning updates off

Settings → Luckstrap → Automatically update Luckstrap. Manual checks still work with the switch off.

## When an update fails

A dialog appears with a link to the releases page. The log in `%LOCALAPPDATA%\Luckstrap\Logs` shows each source that was tried and why it failed. Downloading the release by hand and installing over the existing copy works too; settings are kept.

## Older releases without checksums

Releases before 3.6.0 have no `SHA256SUMS.txt`. For those the download is checked by size only.

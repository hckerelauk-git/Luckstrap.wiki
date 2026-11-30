# Roblox download failures

When the client download fails at launch it is usually network related. Check these in order.

## 1. Run the network test first

Settings → Tools → Network, press start.

It tests each domain used along the launch path: client download, version info, avatars, the Roblox site. Red marks the failing segment.

## 2. Read the actual error

Logs are in `%LOCALAPPDATA%\Luckstrap\Logs`. Open the newest one and search for `ERROR`.

Common cases:

| Symptom | Cause |
|---|---|
| Stuck on "downloading" | Download domain blocked, or the proxy rule is wrong |
| `The operation has timed out` | Slow network, or DNS resolving to an overseas node |
| `403` / `404` | Version info arrived but the package URL did not, usually a proxy rule |
| `The SSL connection could not be established` | Something is intercepting TLS, often antivirus or a corporate network |

## 3. Proxy and hosts

If a proxy is running, send `*.roblox.com` and `*.rbxcdn.com` either all direct or all through the proxy, not half and half.

If the hosts file has entries for `roblox.com`, comment them out and try again.

## 4. Clear the download cache

Close Luckstrap and delete:

```
%LOCALAPPDATA%\Luckstrap\Downloads
```

The next launch downloads again.

## 5. Force a reinstall

Settings → Behaviour → Force reinstall Roblox, turn it on and launch once. This skips the existing local version and runs a full install.

Turn the switch back off after the install.

## None of it works

Open an [issue](https://github.com/hckerelauk-git/Luckstrap/issues) with the log file and a screenshot of the network test result.

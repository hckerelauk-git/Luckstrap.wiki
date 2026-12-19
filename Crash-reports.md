# Crash reports

When something goes wrong inside Luckstrap, it writes a crash report to your computer. Reports are never uploaded automatically.

## Where reports live

```
%LOCALAPPDATA%\Luckstrap\Logs\Crashes\crash-YYYYMMDD-HHmmss.txt
```

The newest 20 reports are kept; older ones are removed when a new report is written. Settings → Luckstrap → Open crash reports folder opens the folder.

## What is in a report

- Time (UTC), and where the exception happened (UI thread, background task, fatal, ...)
- Luckstrap version and build variant (`full`, `lite`, ...), Windows version
- Exception type, message, stack trace and inner exceptions
- The last 60 lines of the current log

## What is removed

Before a report is written, these are replaced with `<redacted>`:

- the value of any `.ROBLOSECURITY` cookie
- whole `Cookie`, `Set-Cookie`, `Authorization` and `Proxy-Authorization` header lines
- values of `password`, `token`, `access_token`, `refresh_token`, `secret`, `sessionId` and `ticket` when written as `key=value` or `"key": "value"`

Read the report before you send it. Other personal information (file paths, usernames, game names) is not removed.

## Reporting a crash

The exception dialog has buttons for the report:

- **Report exception**: opens a new GitHub issue with the version and the report pre-filled. Review it before submitting.
- **Copy report**: puts the full report on the clipboard.
- **Open log file**: opens the current log file, or copies its contents when no file could be written.

If the report is too long for a GitHub issue link, it is cut at the end; the full file stays in the crash reports folder and can be attached to the issue by hand.

## Turning reports off

Settings → Luckstrap → Save crash reports. With it off, exceptions are only written to the normal log.

## Crash reports and game crashes

A crash report is written only for exceptions in Luckstrap itself. If Roblox crashes or does not start, see [Roblox crashes or does not launch](Roblox-crashes-or-does-not-launch).

# FastFlags presets

FastFlags are switches Roblox uses to adjust client behaviour remotely. Luckstrap turns the common ones into presets; toggling one writes it into `ClientAppSettings.json`, and it applies the next time the client starts.

File location: `%LOCALAPPDATA%\Luckstrap\Modifications\ClientSettings\ClientAppSettings.json`

## Exclusive fullscreen

Maps to `FFlagHandleAltEnterFullscreenManually`, on by default.

With it enabled, Alt+Enter enters Direct3D exclusive fullscreen, which skips a layer of composition compared to borderless windowed. There are known problems in exclusive fullscreen:

- Luckstrap's server location notification is not visible
- The client's embedded browser does not open, so the server list and badges are unavailable
- VSync glitches, wrong resolutions and a missing mouse cursor can occur

Do not press Alt+Enter; use normal fullscreen.

## Framerate limit

Maps to `DFIntTaskSchedulerTargetFps`.

A number sets the frame rate cap. Setting 0 removes the flag, which returns control to Roblox's own cap.

Raising it can increase network latency and cause crashes when teleporting or joining. Some games time their logic around 60 fps and behave differently above that. If problems appear, set this back to 0.

## Preferred lighting technology

Maps to three flags:

| Option | Flag |
|---|---|
| Voxel | `DFFlagDebugRenderForceTechnologyVoxel` |
| ShadowMap | `FFlagDebugForceFutureIsBrightPhase2` |
| Future | `FFlagDebugForceFutureIsBrightPhase3` |

Roblox offers three lighting technologies, and newer ones cost more performance. Game developers pick one for their target hardware, so forcing a different one can make a game too bright or too dark.

"Chosen by game" writes none of these flags.

## DPI scaling fixes

Maps to `DFFlagDisableDPIScale`.

When Windows display scaling is above 100%, Roblox lowers its render resolution to save performance. Enabling this renders at native resolution: sharper image, lower frame rate. Not recommended on battery.

## Escape menu version

This option is not exposed in the interface. The flag names stay in the code for reference.

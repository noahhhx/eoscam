# Camera liveview and hotplug

When a Canon EOS is plugged in or switched on, eoscam stops gvfs's gphoto2 processes, claims the camera within a few seconds, and streams its liveview to the webcam; when the camera goes away it returns to black frames without dropping consumers.

## Sub-features

- `cam-gvfs-release` kills `gvfs-gphoto2-volume-monitor` / `gvfsd-gphoto2` so libgphoto2 can claim the camera, logging `stopping <exe> (pid N) so it releases the camera`.
- `cam-connect` logs `opening Canon EOS 550D on usb:BBB,DDD` then `camera connected, streaming`.
- `cam-stream` writes liveview (non-black) frames at the output size.
- `cam-size-mismatch` logs `camera frames are WxH but output is wxh; cropping/padding (pass --size WxH to match)` once and center-crops/pads.
- `cam-disconnect` logs `camera disconnected (<error>), waiting for it to come back` and resumes black frames on the same device.
- `cam-reconnect` reclaims the camera when it comes back.

## How to get to it (user POV)

- Plug in / switch on the camera while eoscam runs, open "EOS Webcam" in an app, then switch the camera off.

## Driving it with eoscam-verify

Preconditions:

- Baseline from the README, then `$S launch` (the user service must be stopped, or it will claim the camera first).
- The user is available to plug in and switch the camera on and off. If doctor shows no Canon device and the user cannot attach one, report every step here as unverified.

- **Before.** Run `$S grab before 3`. `all_black: true`.
- **Connect.** Ask the user to plug in and switch on the camera. Run `$S wait-log 'camera connected, streaming' 30`. The log shows `opening Canon ...` first; if gvfs was running, a `stopping .../gvfs-gphoto2...` line precedes it.
- **gvfs side effect.** Run `pgrep -af gvfs-gphoto2 || echo none`. No gvfs gphoto2 process remains (gvfs may respawn the monitor later; the camera stays claimed).
- **Stream.** Run `$S grab live 10`. `all_black: false`, `frames_captured: 10`, per-frame `mean_y` varies with the scene. Open `live.png`: it shows the camera's view.
- **Size mismatch.** Run `$S cleanup`, `$S launch -- --name "EOS Webcam" --size 1024x680`, wait for connect, then `$S wait-log 'camera frames are' 30`. For a 550D the line reads `camera frames are 1056x704 but output is 1024x680; cropping/padding (pass --size 1056x704 to match)`. `$S grab cropped 3` shows `size 1024x680`, not all black.
- **Disconnect.** Ask the user to switch the camera off. Run `$S wait-log 'camera disconnected' 30`, then `$S grab after 3`. `all_black: true` on the same device, eoscam pid unchanged (`$S doctor`).
- **Reconnect.** Ask the user to switch it on again; `$S wait-log` sees a second `camera connected, streaming` (`grep -c` = 2).
- **Proof.** `eoscam.log` with the connect/disconnect lines, `before/live/after` JSON+PNG, then `$S cleanup`.

## Gotchas

- With the user service running it, not our build, claims the camera; launch first.
- The camera must be in a mode with liveview (not playback/menu); a camera stuck in another app (gphoto2 CLI, Darktable tethering) gives `found camera but could not open it: ...`.
- `camera disconnected (Unspecified error)` is the normal wording for a switch-off.
- Probing only happens every 2 s and only while a Canon USB vendor id (`04a9`) is present in `/sys/bus/usb/devices`.
- `live.png` shows the user's room/face; mention that before sharing artifacts.

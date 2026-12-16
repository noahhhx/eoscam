# Idle black frames

While no camera is connected, eoscam finds the v4l2loopback device by its card label and keeps writing black YUYV frames to it, so video apps always see a working "EOS Webcam" that shows black.

## Sub-features

- `idle-lookup` finds `/dev/videoN` whose sysfs name equals `--name` (default `EOS Webcam`).
- `idle-format` sets the device to YUYV at the output size (default 1056x704).
- `idle-black` writes frames that are exactly black (`10 80 10 80`) at roughly 5 fps.
- `idle-capture-caps` makes the device advertise `Video Capture` to apps while eoscam is writing (`exclusive_caps=1`).

## How to get to it (user POV)

- Start eoscam with no camera attached (service start, or `eoscam` in a terminal).
- Open "EOS Webcam" in any video app.

## Driving it with eoscam-verify

Preconditions:

- Baseline from the README; doctor shows `camera:   no Canon (04a9) USB device attached` (if a camera is attached and on, eoscam streams it instead; ask the user to switch it off).

- **Start.** Launch the daemon. Run `$S launch`. Output contains `ready: writing to /dev/video0` and an evidence dir; doctor now lists our pid as the only holder and the service inactive.
- **Open as an app.** Read frames as a consumer. Run `$S grab idle 5`. JSON shows `"size": "1056x704"`, `"frames_captured": 5`, `"all_black": true`; `seconds` is about 0.6–1.2 (≈5 fps).
- **Check what apps negotiate.** Inspect `idle.v4l2.txt` in the evidence dir. It has `Card type : EOS Webcam`, `Video Capture` under Device Caps, `Width/Height : 1056/704`, `Pixel Format : 'YUYV'`.
- **Look at it.** Open `idle.png` with the read tool. It is a uniformly black 1056x704 image.
- **Proof.** Run `$S stop TERM`, then `$S cleanup`. The evidence dir keeps `eoscam.log` (`eoscam waiting for a Canon camera`, `writing to /dev/video0`, `stopped`), `idle.*`, `run.txt`.

## Gotchas

- If the user service is still writing (launch skipped), a grab proves the installed NixOS build, not this checkout. Check doctor's holder pid is ours.
- After eoscam stops, `exclusive_caps` hides the capture capability and `grab` fails; that is expected, not a regression.
- The first `grab` may take ~40 s while nix fetches v4l-utils/ffmpeg.
- `VIDIOC_CREATE_BUFS returned -1` in `LABEL.stream.txt` is v4l2-ctl probing; harmless.

# Waiting for the loopback device

If the named loopback device does not exist or cannot be configured, eoscam does not exit: it logs the reason once and retries every 2 seconds, so a later `modprobe` or freed device is picked up without restarting it.

## Sub-features

- `wait-missing-name` logs `no v4l2loopback device named '<NAME>' (is v4l2loopback loaded with card_label="<NAME>"?)` and keeps retrying.
- `wait-unusable-device` logs `cannot open <PATH>: <error>` when open or VIDIOC_S_FMT fails and keeps retrying.
- `wait-dedupe` logs a repeated failure only once.
- `wait-pickup` starts writing (`writing to /dev/videoN`) as soon as the device becomes usable.

## How to get to it (user POV)

- Start eoscam before v4l2loopback is loaded, with a wrong `--name`, or while another writer holds the device at a different size.

## Driving it with eoscam-verify

Preconditions:

- Baseline from the README.

- **Missing name.** Run `$S run-cli noname 7 -- --name "No Such Cam"`. After ~3 retry intervals: `exit=0` (SIGTERM), stderr is exactly three lines: `eoscam waiting for a Canon camera`, the `no v4l2loopback device named 'No Such Cam' ...` line once, `stopped`.
- **Unusable path.** Run `$S run-cli devnull 5 -- --device /dev/null`. stderr has `cannot open /dev/null: Inappropriate ioctl for device (os error 25)` exactly once, then `stopped`.
- **Busy device, then pickup.** With the user service still running (do not launch), run `$S run-cli busy 5 -- --size 640x480`. stderr has `cannot open /dev/video0: Invalid argument (os error 22)` once. This proves the retry path against the real device without disturbing the service's stream (the failed S_FMT leaves it untouched).
- **Proof.** Each `run-cli` dir holds `.cmd`, `.stderr`, `.exit`; count the failure lines (`grep -c`) to prove dedupe.

## Gotchas

- `wait-pickup` from a missing module cannot be driven here: loading/unloading v4l2loopback needs root and would break the user's webcam.
- The busy case relies on the service writing 1056x704; if the service is inactive the 640x480 open succeeds and you are now writing to the real device — stop it and treat that as a launch (run cleanup if you used launch).
- Retry interval is 2 s; give `run-cli` at least 5 s to show that repeats are suppressed.

# Command-line options

Users choose which loopback device eoscam writes to and at what resolution with `--name`, `--device`, and `--size`; `--help` prints usage, and bad arguments fail fast with a message and exit code 1.

## Sub-features

- `cli-help` prints usage to stdout and exits 0 (`-h` and `--help`).
- `cli-size` sets the device's output resolution; width must be even and both sides positive.
- `cli-name` selects the device by card label.
- `cli-device` writes to an explicit path, skipping name lookup.
- `cli-errors` rejects unknown flags and missing/invalid values with exit 1.

## How to get to it (user POV)

- Run `eoscam --help` in a terminal.
- Pass flags to `eoscam`, or via `services.eoscam.extraArgs` / `cardLabel` on NixOS.

## Driving it with eoscam-verify

Preconditions:

- Baseline from the README. Error and help cases need no launch.

- **Help.** Run `$S run-cli help -- --help`. `exit=0`; stdout starts with `Usage: eoscam [OPTIONS]` and lists `--name`, `--device`, `--size`, `-h, --help`.
- **Odd width.** Run `$S run-cli badsize -- --size 1057x704`. `exit=1`; stderr `invalid --size 1057x704, expected e.g. 1056x704 (even width)`.
- **Missing value.** Run `$S run-cli novalue -- --size`. `exit=1`; stderr `--size needs a value`.
- **Unknown flag.** Run `$S run-cli unknown -- --bogus`. `exit=1`; stderr starts `unknown argument --bogus` followed by the usage text.
- **Custom size on the device.** Run `$S launch -- --name "EOS Webcam" --size 640x480`, then `$S grab small 3`. JSON `"size": "640x480"`, `all_black: true`; `small.v4l2.txt` shows `Width/Height : 640/480`. Then `$S cleanup`.
- **Explicit device.** Run `$S launch -- --device /dev/video0` (use the path doctor printed), then `$S grab bypath 3`. Log says `writing to /dev/video0`; JSON size `1056x704`. Then `$S cleanup`.
- **Proof.** The `run-cli` dirs (`$S evidence` after each) and the launch dirs hold `.cmd/.stdout/.stderr/.exit` and grab artifacts.

## Gotchas

- `run-cli` SIGTERMs a still-running binary after SECS and records exit 0 from the clean shutdown; that is not "success" of a validation case. Error cases exit 1 immediately.
- Without an active run each `run-cli` gets its own `<ts>-cli-LABEL` dir; inside an active run it writes into that run's dir.
- `--size` for a non-550D camera is only meaningful with a camera attached; without one this proves the device format only.
- After cleanup, confirm the restarted service got its own size back: `journalctl --user -u eoscam -n 3 -o cat` ends with `writing to /dev/video0`, not `Invalid argument`.

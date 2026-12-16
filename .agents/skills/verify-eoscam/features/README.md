# eoscam verification map

This directory is the maintained source for verifying eoscam's user-facing behavior. Read this index, then use the matching feature file as the recipe. `$S` below always means `.agents/skills/verify-eoscam/scripts/eoscam-verify`, run from the repo root.

## Baseline preconditions

- `$S doctor` prints `verdict:  OK`: v4l2loopback loaded, a device named `EOS Webcam`, rw access, no **CONSUMERS**, `run: none`.
- `$S build` has run since the last source change (doctor flags `STALE`).
- Device-holding journeys start with `$S launch` and end with `$S cleanup`. Launch stops the user's `eoscam.service`; cleanup restarts it.
- CLI-only journeys use `$S run-cli` and need no launch.
- Camera journeys need a physical Canon EOS (tested model: 550D) on USB with liveview-capable mode. Doctor's `camera:` line shows it as `<usb-port> Canon Digital Camera`.
- Never drive an eoscam this run did not start, and never stop the user service by hand.

## Driving conventions

- Start every recipe from the baseline unless its preconditions say otherwise.
- Wait on log lines with `$S wait-log`, not fixed sleeps. The stable log strings are listed in each feature.
- Prove device output with `$S grab LABEL`; assert on `LABEL.json` (`size`, `frames_captured`, `all_black`, `mean_y`) and the `Width/Height` line in `LABEL.v4l2.txt`.
- Use a fresh, descriptive LABEL per step so artifacts do not overwrite each other.
- Physical camera actions (plug in, switch on/off) are user actions. Ask the user to do them, then wait on the log.

## Proof and skip reporting

- Device proof: the launch log line, a `grab` JSON + PNG taken after it, and `run.txt` identifying commit and binary.
- CLI proof: `.cmd`, `.stdout`, `.stderr`, `.exit` from `run-cli`.
- Shutdown proof: `exit_code`, `stop_signal`, and the final `stopped` log line.
- Report every journey that needs a camera as **unverified (no camera attached)** when doctor shows none. Do not substitute a black-frame grab for liveview proof.
- Report the evidence directory (`$S evidence`) with the result.

## Feature entry contract

Each feature file starts with an H1 title and one paragraph describing the user-visible behavior, then exactly four H2 sections in this order: `Sub-features`, `How to get to it (user POV)`, `Driving it with eoscam-verify` (starts with `Preconditions:`, then labeled bullets pairing an action, an exact command, and the observable result), and `Gotchas`.

## Features

- [Idle black frames](./idle-black-frames.md) covers device lookup by name and the black stream apps see when no camera is connected. **Proven 2026-12-16.**
- [Command-line options](./cli-options.md) covers `--help`, `--name`, `--device`, `--size`, and argument errors.
- [Waiting for the loopback device](./device-wait.md) covers the retry loop and deduplicated logging when the device is missing or unusable.
- [Camera liveview and hotplug](./camera-liveview.md) covers claiming the camera from gvfs, streaming liveview, size-mismatch advice, and falling back to black on disconnect. Needs a physical camera.
- [Shutdown](./shutdown.md) covers clean exit on SIGTERM and SIGINT.

Not mapped: the NixOS module (`services.eoscam`) and `install.sh`. Both need root and change system config; verify them only on a disposable machine/VM.

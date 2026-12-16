# Shutdown

eoscam stops cleanly on SIGTERM (systemd stop) and SIGINT (Ctrl-C): it finishes the current frame, logs `stopped`, and exits 0, releasing the device and camera.

## Sub-features

- `stop-term` exits 0 with `stopped` after SIGTERM.
- `stop-int` exits 0 with `stopped` after SIGINT.
- `stop-release` frees the loopback device (no holder left; capture caps disappear).

## How to get to it (user POV)

- `systemctl --user stop eoscam`, or Ctrl-C in the terminal running `eoscam`.

## Driving it with eoscam-verify

Preconditions:

- Baseline from the README, then `$S launch`.

- **SIGTERM.** Run `$S stop TERM`. Output `eoscam exited with 0 after SIGTERM; last log line: stopped`; `exit_code` contains `0`.
- **Released.** Run `$S doctor`. `holders: none`, and `run: ACTIVE ... our eoscam is gone` (expected until cleanup).
- **SIGINT.** Run `$S cleanup`, `$S launch`, `$S stop INT`. Same result with `SIGINT`.
- **Proof.** `exit_code`, `stop_signal`, and the last line of `eoscam.log` in each run dir; then `$S cleanup`.

## Gotchas

- With a camera streaming, a capture call can block for a moment; `stop` waits 5 s before reporting failure.
- `stop` refuses if our pid is already gone; check `$S log` for a crash instead.

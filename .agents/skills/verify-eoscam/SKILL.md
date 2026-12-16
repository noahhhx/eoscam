---
name: verify-eoscam
description: Drive a locally built eoscam daemon (Canon EOS → v4l2loopback "EOS Webcam") on this machine's real loopback device and capture proof by reading frames the way a video app would. Use when you must prove eoscam behavior end to end (black idle frames, --size/--name/--device, device-wait retries, shutdown, camera liveview and hotplug) instead of relying only on `cargo test`.
---

# Verify eoscam

eoscam has no UI. Its user surface is (1) the **video device** apps open
(`/dev/videoN` with card label `EOS Webcam`), (2) its **CLI flags**, and
(3) its **log lines** (stderr; `journalctl --user -u eoscam` when it runs as
the service). Secondary surfaces — the NixOS module (`nix/module.nix`) and
`install.sh` — change the system (root, modprobe, systemd) and are not driven
by this skill.

Everything goes through one helper, run from the repo root:

```sh
S=.agents/skills/verify-eoscam/scripts/eoscam-verify
$S help
```

The feature map in [`features/README.md`](features/README.md) is the recipe
book. Read it, then the feature file you are proving.

## Isolation: one device, shared with the user

- The machine has **one** v4l2loopback device (`EOS Webcam`, usually
  `/dev/video0`), and the user's systemd **user** service `eoscam.service`
  (NixOS build, not this checkout) is normally writing to it.
- A second writer cannot share it: a different `--size` fails with
  `cannot open /dev/video0: Invalid argument (os error 22)`; the same size
  would interleave frames into the user's webcam. Creating another loopback
  device needs root (`/dev/v4l2loopback` is root-only, sudo needs a password).
- So `launch` **stops the user service** and `cleanup` **restarts it**. Launch
  refuses if any other process (a browser, a call) has the device open. Never
  work around that refusal; tell the user instead.
- Only one run can be active at a time (state in
  `$XDG_RUNTIME_DIR/verify-eoscam/`).

## Launch

```sh
$S build                     # cargo build --locked → target/debug/eoscam (devenv shell if cargo/libgphoto2 missing)
$S launch                    # default args: --name "EOS Webcam"
$S launch -- --name "EOS Webcam" --size 640x480   # any eoscam args after --
```

- Ready = the log line `writing to /dev/videoN` (launch waits up to 20 s and
  prints `ready: ...`, the run id, and the evidence dir). Without a camera
  eoscam is then writing black frames, so the device is usable by consumers.
- If launch exits non-zero it prints the eoscam log; run `$S cleanup` before
  retrying.
- To verify a Nix build instead: `nix build .#eoscam` then
  `EOSCAM_BIN=$PWD/result/bin/eoscam $S launch` (set `EOSCAM_BIN` for every
  later command in that run too).
- CLI-only checks that never need the device held use `run-cli` and do not
  require launch.

## Doctor

```sh
$S doctor     # read-only; exit 0 = verdict OK
```

Reports: v4l2loopback loaded, device for the card label and rw access, every
process holding the device (flags **CONSUMERS** = foreign apps), user service
state, whether a Canon USB device (vendor `04a9`) is attached, whether the
binary is stale vs `src/`, and any active run (including "our eoscam is gone"
and "user service is stopped by this run"). Run it first, and whenever anything
looks off.

## Drive

| Command | What it does |
| --- | --- |
| `$S grab LABEL [FRAMES]` | Opens the device as a capture app (`v4l2-ctl --stream-mmap`), saves raw frames, a PNG of frame 1, the negotiated format, and a JSON summary (`size`, `frames_captured`, `seconds`, `all_black`, per-frame `mean_y/min_y/max_y/black_macropixel_ratio`). |
| `$S wait-log REGEX [SECS]` | Blocks until our eoscam's log matches (e.g. `'camera connected, streaming'`). |
| `$S log` | Prints our eoscam's log so far. |
| `$S stop [TERM\|INT]` | Signals our eoscam, waits, records `exit_code` and `stop_signal`. |
| `$S run-cli LABEL [SECS] -- ARGS` | Runs the binary in the foreground, SIGTERMs it after SECS (default 3), records `.cmd/.stdout/.stderr/.exit`. |

`v4l2-ctl` and `ffmpeg` come from `PATH` or, if missing, `nix shell
nixpkgs#v4l-utils nixpkgs#ffmpeg-headless` (first use downloads ~40 s).
Black in YUYV is the macropixel `10 80 10 80`; `all_black: true` means every
macropixel of every frame is exactly that.

## Evidence

- Location: `~/.local/state/verify-eoscam/runs/<run-id>/` (override with
  `EOSCAM_VERIFY_EVIDENCE`). `$S evidence` prints the active or last run's dir.
  It is outside the repo and survives cleanup.
- Per launch: `run.txt` (commit, dirty flag, binary + mtime, args, device,
  camera, whether the service was active), `eoscam.log`, `exit_code`,
  `stop_signal`, plus each `grab`/`run-cli` artifact set.
- Proof standards:
  - Exercise the real path: the built binary writing the real loopback device,
    read back by a real V4L2 consumer. Do not call `Converter` from a test and
    call that proof of the daemon.
  - Capture the action and the result: the log line that announces a state
    change *and* a `grab` taken after it (e.g. `camera connected, streaming` +
    a grab with `all_black: false`).
  - Check side effects: device format (`LABEL.v4l2.txt` Width/Height), the
    gvfs process actually gone, the user service restored after cleanup.
  - Open the PNG (read tool) when the claim is about picture content.
  - No camera means camera features are **unverified**, not passed. Say so.

## Cleanup

```sh
$S cleanup
$S doctor      # expect: run none, service active, verdict OK
```

Cleanup SIGTERMs (then SIGKILLs) only the PID launch recorded, after checking
`/proc/PID/exe` is still our binary; never kill by process name. It restarts
`eoscam.service` if launch stopped it, deletes runtime state, and lists the
kept evidence. Run it after every launch, including failed ones. If a session
died mid-run, `doctor` shows the stale run; `cleanup` recovers it.

## Helpers

- `scripts/eoscam-verify` — the only helper; executable; `$S help` for usage.
  Env: `EOSCAM_BIN`, `EOSCAM_VERIFY_NAME` (card label, default `EOS Webcam`),
  `EOSCAM_VERIFY_EVIDENCE`.

Unit tests (`cargo test`) and lint (`cargo clippy --all-targets -- -D warnings`,
`cargo fmt --check`) remain the repo's CI checks; run them alongside.

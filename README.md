# ScreamALSA fork (GPL-2)

Based on [ScreamALSA](https://github.com/igor63r/screamalsa) by I. Antonov
(igor63r@gmail.com), licensed under GPL-2 (see `LICENSE`). Upstream scripts, `Kconfig`, `.gitignore`, `LICENSE`, `scream.conf`, and `README.txt`
are kept unchanged from the original repository.

## Base source

`snd-screamalsa.c` is the v2.0.1 source tree shipped with AudioLinux, which
already includes two changes on top of upstream v2.0.0:

- `dac_name` module parameter (display name of the DAC at the Diretta target)
- `silence_timeout_ms` module parameter (suspend TX during byte-identical PCM silence)
- `Makefile` toolchain detection so clang/LLD kernels (AudioLinux) build with `LLVM=1`

## Local modification: hybrid sleep+spin pacing

Added in `snd-screamalsa.c` (full diff in `patches/spin-window.patch`):

- New module parameter `spin_window_us` (default `0`, max clamped to `1000` us).
- `0` keeps the original pure `schedule_hrtimeout()` behaviour.
- When set, the driver sleeps until `deadline - spin_window_us` and then
  busy-waits with `cpu_relax()` up to the absolute packet deadline, reducing
  hrtimer wakeup jitter on the transmit grid.
- Runtime tunable via `/sys/module/snd_screamalsa/parameters/spin_window_us`.

## Build

Use the upstream scripts (`build_scream.sh`, `install_full.sh`) or DKMS:

```sh
dkms add .
dkms build -m snd-screamalsa -v 2.0.1
dkms install -m snd-screamalsa -v 2.0.1
```

`dkms.conf` is set to version `2.0.1`; AudioLinux's deployed DKMS tree used
the directory version `2.0.0`.

License: GPL-2. See `LICENSE`.

## Complete signal chain

ScreamALSA is the sender/core half of the chain:

```text
ScreamALSA virtual ALSA card (sender) -> Scream UDP :4011 -> receiver/target
```

Receiver options:

- **scream2diretta** (open source, MPL-2.0) — Scream UDP to Diretta relay:
  https://github.com/hossamyazeed/scream2diretta
  (fork of https://github.com/ayanamilee/scream2diretta). Building its Diretta
  output requires the proprietary Diretta Host SDK, which is not included.
- **apscream** (closed-source binary from Album Player) — official distribution
  archive: https://albumplayer.ru/asioscream4.zip (`LinuxReceiver/x64/apscream64.tar.gz`).
  Source is not available, so it is not redistributed here.

The Diretta target stack (`diretta_alsa_target` / AudioLinux packages) is also
proprietary and not included.

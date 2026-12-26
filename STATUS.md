# Status (2026-12-26)

Everything here was measured on the Mi 9 unless it says otherwise. The details and numbers are in `docs/progress-2026-12-26.md`,
the patch list in `docs/kernel-patches.md` and the open faults in `docs/known-issues.md`.

## Working on the phone

| Area | State |
| --- | --- |
| Boot | iOS 16.7.16 reaches the home screen; Settings and other apps open. Every boot is temporary (`fastboot boot`) and needs the PC |
| CPU | 8 cores running. Clocks can be read and raised (`cepheuscpumhz`), with a temperature guard |
| Memory | 3 GB for iOS. Until 2026-12-26 it had 512 MB of the 6 GB, and that was the main cause of the lag |
| Screen | The panel is refreshed at 60 Hz. iOS produces fewer new images than that while it animates |
| Input | Touch and the three buttons. Touch starts 20 s after boot with `cepheustsdelay=20` (the kernel default is 120 s) |
| USB | Live log, touches from the PC and debug consoles over the cable |
| GPU | Powers up by itself, runs jobs from iOS processes, each with its own GPU memory, and recovers after a hang |
| Metal | CoreAnimation draws with our Metal inside SpringBoard, in memory, as a test |

## Not working yet

- **The screen is still drawn by the CPU.** `backboardd`, the process that composes it, does not use the GPU yet. The change is written and off by
  default; there is no result from the phone at the time of writing. How smooth iOS will be with it is unknown.
- No Wi-Fi, Bluetooth, sound, battery, sensors, modem or camera. No real-time clock.
- Photos stays blank, `vmd` uses a whole core, and some apps and the wallpapers are missing (`docs/known-issues.md`).

## Next, in this order

1. Finish Metal: `backboardd` drawing the screen with the GPU.
2. Wi-Fi.
3. Sound.
4. Battery.

## Kernel builds

The CI (`build-kernel-8796.yml`) builds on `macos-15`; `macos-15-intel` can be chosen in a manual run. GitHub retired `macos-14` on 2026-11-02.
A push only starts a build if it touches `xnu-8796/patches/` or that workflow, so documentation changes do not.

## Earlier

The port started on 2026-10-23 from the nabu (Pad 5) skeleton and moved to the UniXNU-cepheus base on 2026-10-25 (`MIGRATION.md`).
Logs by stretches: `docs/progreso-2026-10-27.md`, `docs/progreso-2026-11-02.md` (in Spanish) and `docs/progress-2026-12-26.md`.
The nabu status log is in `docs/nabu-reference/STATUS.md`.
